# 토스페이먼츠 결제 연동 가이드

## 목차

1. [전체 흐름 개요](#1-전체-흐름-개요)
2. [API 명세](#2-api-명세)
3. [상세 플로우](#3-상세-플로우)
4. [프론트엔드 구현](#4-프론트엔드-구현)
5. [백엔드 구현](#5-백엔드-구현)
6. [에러 처리](#6-에러-처리)
7. [테이블 구조](#7-테이블-구조)

---

## 1. 전체 흐름 개요

```
[장바구니] → [주문 생성] → [결제 페이지] → [토스 결제창] → [결제 승인] → [완료]
```

### 흐름도

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│   장바구니    │     │   주문 생성   │     │   결제 페이지 │     │  토스 결제창  │     │   결제 완료   │
│              │     │              │     │              │     │              │     │              │
│  GET /carts  │ ──▶ │ POST /orders │ ──▶ │ PATCH /orders│ ──▶ │  토스 SDK    │ ──▶ │ POST /confirm│
│              │     │  /checkout   │     │ /:id         │     │  (프론트)    │     │ (결제승인만) │
│              │     │  (cartIds만) │     │ 배송지/쿠폰/ │     │              │     │              │
│              │     │              │     │ 마일리지 저장 │     │              │     │              │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

### 주문 상태 흐름

```
PENDING ──────▶ PAID ──────▶ PREPARING ──────▶ SHIPPED ──────▶ DELIVERED
   │
   └──────────────────────▶ CANCELLED (취소)
```

| 상태 | 설명 |
|------|------|
| `PENDING` | 주문 생성됨 (결제 대기) |
| `PAID` | 결제 완료 |
| `PREPARING` | 상품 준비중 |
| `SHIPPED` | 배송중 |
| `DELIVERED` | 배송 완료 |
| `CANCELLED` | 취소됨 |

---

## 2. API 명세

### 장바구니 API

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/carts` | 장바구니 목록 조회 |
| POST | `/carts` | 장바구니에 상품 추가 |
| PATCH | `/carts/:id` | 수량 변경 |
| DELETE | `/carts/:id` | 장바구니에서 삭제 |

### 주문 API

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/orders/checkout` | 선택한 장바구니 항목으로 주문 생성 (cartIds만 전달) |
| GET | `/orders/:id` | 주문 상세 조회 (결제 페이지용) |
| PATCH | `/orders/:id` | 주문 정보 업데이트 (배송지, 쿠폰, 마일리지, 상품 옵션 등) |
| GET | `/orders` | 주문 내역 목록 |

### 결제 API

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/payments/confirm` | 결제 승인 (토스 결제 완료 후, 결제 승인만 처리) |
| POST | `/payments/cancel` | 결제 취소 |
| GET | `/payments/:orderId` | 결제 정보 조회 |

---

## 3. 상세 플로우

### 3.1 장바구니 페이지

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              장바구니 페이지                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [프론트엔드]                              [백엔드]                         │
│                                                                             │
│   ┌─────────────┐      GET /carts          ┌─────────────┐                 │
│   │ 장바구니    │ ──────────────────────▶  │   Cart API  │                 │
│   │ 목록 조회   │ ◀──────────────────────  │             │                 │
│   └─────────────┘      [{id, product, qty}] └─────────────┘                 │
│                                                                             │
│   ☑ 상품A (2개)  30,000원                                                   │
│   ☑ 상품B (1개)  20,000원                                                   │
│   ☐ 상품C (3개)  ← 선택 안함                                                │
│                                                                             │
│   총 50,000원  [구매하기]                                                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 주문 생성 (장바구니에서 "주문하기" 클릭)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              주문 생성                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [프론트엔드]                              [백엔드]                         │
│                                                                             │
│   ┌─────────────┐   POST /orders/checkout  ┌─────────────┐                 │
│   │             │ ──────────────────────▶  │             │                 │
│   │  Request:   │   {                      │  Order API  │                 │
│   │  cartIds만  │     cartIds: [1, 2, 3, 4]│             │                 │
│   │  전달       │   }                      │  처리:       │                 │
│   │             │                          │  - 주문 생성 │                 │
│   │             │                          │  - orderId  │                 │
│   │             │ ◀──────────────────────  │    발급     │                 │
│   └─────────────┘   {                      │  - status:  │                 │
│                       orderId: 100,        │    PENDING  │                 │
│                       orderNumber:         └─────────────┘                 │
│                         "ORD-20260122-001",                                 │
│                       totalAmount: 80600                                    │
│                     }                                                       │
│                                                                             │
│   * 장바구니 페이지에서는 배송지/메모 입력 UI 없음                             │
│   * cartIds만 전달하여 주문 생성                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Request**
```json
{
  "cartIds": [1, 2, 3, 4]
}
```

**Response**
```json
{
  "status": 201,
  "message": "create order success",
  "data": {
    "orderId": 100,
    "orderNumber": "ORD-20260122-001",
    "totalAmount": 80600
  }
}
```

### 3.3 결제 페이지 (배송지/쿠폰/마일리지 선택)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              결제 페이지                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [프론트엔드]                              [백엔드]                         │
│                                                                             │
│   ┌─────────────┐    GET /orders/100       ┌─────────────┐                 │
│   │ 주문 정보   │ ──────────────────────▶  │  Order API  │                 │
│   │ 조회        │ ◀──────────────────────  │             │                 │
│   └─────────────┘                          └─────────────┘                 │
│                                                                             │
│   ┌─────────────────────────────────────┐                                  │
│   │  주문 상품                           │                                  │
│   │  ├ 산세베리아 기본 화분 x 1 . 14,900원│                                  │
│   │  ├ 산세베리아 기본 화분 x 1 . 18,900원│                                  │
│   │  ├ 스투키 기본 화분 x 1 .... 14,900원│                                  │
│   │  └ 스투키 기본 화분 x 1 .... 18,900원│                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  📍 배송지 선택         [변경하기]   │  ← 배송지 선택                   │
│   │  서울시 강남구 테헤란로 123          │                                  │
│   │  홍길동 / 010-1234-5678             │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  📝 배송 메모                        │  ← 메모 입력                     │
│   │  ┌─────────────────────────────┐   │                                  │
│   │  │ 부재시 문 앞에 놓아주세요    │   │                                  │
│   │  └─────────────────────────────┘   │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  🎫 쿠폰 선택          [쿠폰 조회]   │  ← 쿠폰 선택                     │
│   │  10% 할인 쿠폰 적용 (-4,000원)      │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  💰 마일리지 사용                    │  ← 마일리지 입력                  │
│   │  사용가능: 15,000M  [전액 사용]      │                                  │
│   │  ┌─────────────────────────────┐   │                                  │
│   │  │ 15,000                      │   │                                  │
│   │  └─────────────────────────────┘   │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  상품금액              67,600원     │                                  │
│   │  배송비               +13,000원     │                                  │
│   │  쿠폰 할인             -4,000원     │                                  │
│   │  마일리지 사용        -15,000원     │                                  │
│   │  총 결제금액           61,600원     │                                  │
│   │                                     │                                  │
│   │  [토스페이먼츠로 결제하기]           │                                  │
│   └─────────────────────────────────────┘                                  │
│                                                                             │
│   * "결제하기" 클릭 시:                                                      │
│     1. PATCH /orders/:id 호출하여 배송지/쿠폰/마일리지 저장                  │
│     2. 서버 응답으로 최종 결제 금액 확인                                      │
│     3. 토스페이먼츠 SDK 호출                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.4 주문 정보 업데이트 (결제 전 저장)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      주문 정보 업데이트 (PATCH /orders/:id)                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [프론트엔드]                              [백엔드]                         │
│                                                                             │
│   ┌─────────────┐  PATCH /orders/100      ┌─────────────┐                 │
│   │             │ ──────────────────────▶  │             │                 │
│   │  Request:   │  {                       │  Order API  │                 │
│   │             │    addressId: 10,        │             │                 │
│   │             │    memo: "...",          │  처리:       │                 │
│   │             │    couponId: 5,          │  - 배송지 검증│                 │
│   │             │    usedMileage: 15000,   │  - 쿠폰 검증  │                 │
│   │             │    orderProducts: [...]  │  - 마일리지   │                 │
│   │             │  }                       │    검증      │                 │
│   │             │                          │  - 금액 재계산│                 │
│   │             │ ◀──────────────────────  │             │                 │
│   └─────────────┘  {                       └─────────────┘                 │
│                      orderId: 100,                                          │
│                      totalAmount: 61600,   ← 최종 결제 금액                 │
│                      discountAmount: 19000                                  │
│                    }                                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Request**
```json
{
  "addressId": 10,
  "memo": "부재시 문 앞에 놓아주세요",
  "couponId": 5,
  "usedMileage": 15000,
  "orderProducts": [
    {
      "id": 1,
      "quantity": 2,
      "optionId": 10
    }
  ]
}
```

**Response**
```json
{
  "status": 200,
  "message": "update order success",
  "data": {
    "orderId": 100,
    "orderNumber": "ORD-20260122-001",
    "totalAmount": 61600,
    "orderPrice": 67600,
    "deliveryFee": 13000,
    "discountPrice": 19000,
    "usedMileage": 15000,
    "couponDiscount": 4000
  }
}
```

### 3.5 토스페이먼츠 결제창 호출

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      토스페이먼츠 결제창 호출 (프론트)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [프론트엔드 - 토스페이먼츠 SDK]                                            │
│                                                                             │
│   tossPayments.requestPayment("카드", {                                     │
│     amount: 50000,                                                          │
│     orderId: "ORD-20260122-001",      ← 백엔드에서 받은 orderNumber         │
│     orderName: "상품A 외 1건",                                              │
│     customerName: "홍길동",                                                 │
│     successUrl: "https://myshop.com/payments/success",                     │
│     failUrl: "https://myshop.com/payments/fail"                            │
│   })                                                                        │
│                                                                             │
│   ┌─────────────────────────────────────┐                                  │
│   │      토스페이먼츠 결제창 팝업         │                                  │
│   │  ┌─────────────────────────────┐   │                                  │
│   │  │  💳 카드 결제               │   │                                  │
│   │  │                             │   │                                  │
│   │  │  카드번호: ____-____-____   │   │                                  │
│   │  │  유효기간: __/__            │   │                                  │
│   │  │                             │   │                                  │
│   │  │  결제금액: 50,000원         │   │                                  │
│   │  │                             │   │                                  │
│   │  │      [결제하기]             │   │                                  │
│   │  └─────────────────────────────┘   │                                  │
│   └─────────────────────────────────────┘                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.6 결제 성공 리다이렉트

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      결제 성공 리다이렉트                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   토스페이먼츠 → 프론트엔드 리다이렉트                                       │
│                                                                             │
│   https://myshop.com/payments/success                                      │
│     ?paymentKey=tgen_20260122xxxxxxxxxxxx    ← 토스 결제 고유키             │
│     &orderId=ORD-20260122-001                ← 주문번호                     │
│     &amount=50000                            ← 결제금액                     │
│                                                                             │
│   프론트엔드: URL에서 파라미터 추출 후 백엔드로 승인 요청                     │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.7 결제 승인 (핵심)

#### 금액 검증 3단계 (보안)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         금액 검증 3단계                                      │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [프론트 요청]              [백엔드]                    [토스페이먼츠]       │
│                                                                             │
│   amount: 100원    ──▶   1️⃣ DB 금액 조회                                    │
│   (조작된 값)              order.totalAmount = 80,600원                     │
│                                                                             │
│                          2️⃣ 비교 검증                                       │
│                          dto.amount !== serverAmount                       │
│                          → 불일치 시 즉시 거부 + 로깅                        │
│                                                                             │
│                          3️⃣ 토스 승인 요청                                   │
│                          amount: 80,600원 (DB값)  ──────────────────▶       │
│                                                                             │
│                          4️⃣ 토스 응답 검증          ◀──────────────────     │
│                          tossResponse.totalAmount                          │
│                          !== serverAmount                                  │
│                          → 불일치 시 결제 취소                               │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

#### 결제 승인 흐름

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      결제 승인 요청                                          │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [프론트엔드]           [백엔드]                    [토스페이먼츠]          │
│                                                                             │
│   ┌─────────────┐  POST /payments/confirm                                  │
│   │             │ ──────────────────────▶  ┌─────────────┐                 │
│   │  Request:   │  {                       │ Payment API │                 │
│   │             │    paymentKey,           │             │                 │
│   │             │    orderId,              │ 1. 금액검증   │                 │
│   │             │    amount                │ (db, 요청값)  │                 │
│   │             │  }                       │             │                 │
│   │             │                          │             │                 │
│   │             │  * 배송지/쿠폰/마일리지       │ 2. 토스API   │                 │
│   │             │    는 이미 PATCH에서        │    승인요청   │ ──────────────▶ │
│   │             │    저장됨                  │             │                 │
│   │             │                          │             │ ◀────────────── │
│   │             │                          │             │  승인 결과      │
│   │             │                          │ 3. 후처리     │                 │
│   │             │                          │  - 재고차감   │                 │
│   │             │                          │  - 장바구니   │                 │
│   │             │                          │    삭제      │                  │
│   │             │                          │  - 쿠폰 사용  │                 │
│   │             │                          │    처리      │                  │
│   │             │                          │  - 마일리지   │                 │
│   │             │                          │    차감      │                  │
│   │             │                          │  - 주문상태   │                 │
│   │             │ ◀──────────────────────  │    → PAID   │                 │
│   └─────────────┘  { success: true }       └─────────────┘                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Request**
```json
{
  "paymentKey": "tgen_20260122xxxxxxxxxxxx",
  "orderId": "ORD-20260122-001",
  "amount": 61600
}
```

**Response**
```json
{
  "status": 200,
  "message": "payment confirm success",
  "data": {
    "success": true,
    "orderId": 100
  }
}
```

### 3.8 결제 완료

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      결제 완료 페이지                                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌───────────────────────────────────────┐                                │
│   │                                       │                                │
│   │        ✓ 결제가 완료되었습니다         │                                │
│   │                                       │                                │
│   │   주문번호: ORD-20260122-001          │                                │
│   │   결제금액: 50,000원                  │                                │
│   │   결제수단: 신한카드                   │                                │
│   │                                       │                                │
│   │   [주문 상세보기]  [쇼핑 계속하기]      │                                │
│   │                                       │                                │
│   └───────────────────────────────────────┘                                │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 4. 프론트엔드 구현

### 4.1 토스페이먼츠 SDK 설치

```html
<script src="https://js.tosspayments.com/v1/payment"></script>
```

### 4.2 장바구니에서 주문 생성

```typescript
// 장바구니 페이지 - "주문하기" 버튼 클릭
async function handleCheckout() {
  // 선택된 장바구니 아이템 ID만 수집
  const selectedCartIds = cartItems
    .filter(item => item.isSelected)
    .map(item => item.id);

  // 주문 생성 API 호출 (cartIds만 전달)
  const response = await fetch('/api/v1/orders/checkout', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${accessToken}`,
    },
    body: JSON.stringify({
      cartIds: selectedCartIds,  // [1, 2, 3, 4]
    }),
  });

  const result = await response.json();

  // 결제 페이지로 이동
  router.push(`/orders/${result.data.orderId}/payment`);
}
```

### 4.3 결제 페이지에서 주문 정보 업데이트 및 결제 요청

```typescript
// 토스페이먼츠 클라이언트 초기화
const tossPayments = TossPayments('클라이언트_키');

// 결제 페이지 state
const [selectedAddressId, setSelectedAddressId] = useState<number | null>(null);
const [deliveryMemo, setDeliveryMemo] = useState('');
const [selectedCouponId, setSelectedCouponId] = useState<number | null>(null);
const [usedMileage, setUsedMileage] = useState(0);
const [finalAmount, setFinalAmount] = useState(order.totalAmount);

// 결제 페이지 - "결제하기" 버튼 클릭
async function handlePayment() {
  // 배송지 선택 검증
  if (!selectedAddressId) {
    alert('배송지를 선택해주세요.');
    return;
  }

  try {
    // 1. 주문 정보 업데이트 (배송지/쿠폰/마일리지 저장)
    const updateResponse = await fetch(`/api/v1/orders/${order.id}`, {
      method: 'PATCH',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${accessToken}`,
      },
      body: JSON.stringify({
        addressId: selectedAddressId,
        memo: deliveryMemo,
        couponId: selectedCouponId,
        usedMileage: usedMileage,
      }),
    });

    const updateResult = await updateResponse.json();

    if (!updateResponse.ok) {
      alert(updateResult.message || '주문 정보 저장에 실패했습니다.');
      return;
    }

    // 2. 서버에서 계산된 최종 금액으로 결제 요청
    const serverAmount = updateResult.data.totalAmount;

    // 3. 토스페이먼츠 결제창 호출
    await tossPayments.requestPayment('카드', {
      amount: serverAmount,  // ← 서버에서 계산된 금액 사용
      orderId: order.orderNumber,
      orderName: getOrderName(order.items),
      customerName: order.customerName,
      successUrl: `${window.location.origin}/payments/success`,
      failUrl: `${window.location.origin}/payments/fail`,
    });
  } catch (error) {
    console.error('결제 요청 실패:', error);
  }
}

// 주문명 생성 헬퍼
function getOrderName(items: OrderItem[]): string {
  if (items.length === 1) {
    return items[0].productName;
  }
  return `${items[0].productName} 외 ${items.length - 1}건`;
}
```

### 4.4 결제 성공 페이지

```typescript
// /payments/success 페이지
async function handlePaymentSuccess() {
  const urlParams = new URLSearchParams(window.location.search);

  const paymentKey = urlParams.get('paymentKey');
  const orderId = urlParams.get('orderId');
  const amount = Number(urlParams.get('amount'));

  try {
    // 백엔드로 결제 승인 요청 (결제 승인만 처리)
    const response = await fetch('/api/v1/payments/confirm', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${accessToken}`,
      },
      body: JSON.stringify({
        paymentKey,
        orderId,
        amount,
        // 배송지/쿠폰/마일리지는 이미 PATCH /orders/:id에서 저장됨
      }),
    });

    const result = await response.json();

    if (result.data.success) {
      // 결제 완료 페이지로 이동
      router.push(`/orders/${result.data.orderId}/complete`);
    }
  } catch (error) {
    // 에러 처리
    router.push('/payments/fail');
  }
}
```

### 4.5 결제 실패 페이지

```typescript
// /payments/fail 페이지
function handlePaymentFail() {
  const urlParams = new URLSearchParams(window.location.search);

  const code = urlParams.get('code');
  const message = urlParams.get('message');
  const orderId = urlParams.get('orderId');

  // 에러 메시지 표시
  return (
    <div>
      <h1>결제가 실패했습니다</h1>
      <p>사유: {message}</p>
      <button onClick={() => router.push(`/orders/${orderId}/payment`)}>
        다시 결제하기
      </button>
      <button onClick={() => router.push('/cart')}>
        장바구니로 돌아가기
      </button>
    </div>
  );
}
```

---

## 5. 백엔드 구현

### 5.1 결제 승인 로직

```typescript
@Injectable()
export class PaymentService {
  constructor(
    private readonly httpService: HttpService,
    private readonly orderRepository: OrderRepository,
    private readonly paymentRepository: PaymentRepository,
    private readonly productService: ProductService,
    private readonly cartService: CartService,
    private readonly dataSource: DataSource,
  ) {}

  async confirmPayment(dto: ConfirmPaymentDto, userId: number) {
    return await this.dataSource.transaction(async (manager) => {
      // 1. 주문 조회 & 금액 검증
      const order = await this.orderRepository.findOne({
        where: {
          orderNumber: dto.orderId,
          userId,
          deletedAt: null,
        },
      });

      if (!order) {
        throw new BadRequestException(ORDER_NOT_FOUND_ERROR);
      }

      if (order.status !== 'PENDING') {
        throw new BadRequestException(ORDER_ALREADY_PROCESSED_ERROR);
      }

      if (order.totalAmount !== dto.amount) {
        throw new BadRequestException(PAYMENT_AMOUNT_MISMATCH_ERROR);
      }

      // 2. 토스페이먼츠 승인 API 호출
      const tossResponse = await this.requestTossConfirm(dto);

      // 3. 결제 정보 저장
      await manager.save(PaymentEntity, {
        orderId: order.id,
        paymentKey: dto.paymentKey,
        method: tossResponse.method,
        amount: dto.amount,
        status: 'DONE',
        approvedAt: tossResponse.approvedAt,
        receiptUrl: tossResponse.receipt?.url,
        cardNumber: tossResponse.card?.number,
        cardCompany: tossResponse.card?.company,
      });

      // 4. 주문 상태 변경 (배송지/쿠폰/마일리지는 이미 PATCH에서 저장됨)
      await manager.update(OrderEntity, order.id, {
        status: 'PAID',
        paidAt: new Date(),
      });

      // 5. 쿠폰 사용 처리
      if (order.couponId) {
        await this.couponService.useCoupon(order.couponId, order.userId, manager);
      }

      // 6. 마일리지 차감
      if (order.usedMileage > 0) {
        await this.mileageService.deduct(order.userId, order.usedMileage, manager);
      }

      // 5. 재고 차감
      await this.productService.decreaseStockByOrderId(order.id, manager);

      // 6. 장바구니 삭제
      await this.cartService.deleteByOrderId(order.id, manager);

      return {
        success: true,
        orderId: order.id,
      };
    });
  }

  private async requestTossConfirm(dto: ConfirmPaymentDto) {
    const secretKey = process.env.TOSS_SECRET_KEY;
    const encodedKey = Buffer.from(`${secretKey}:`).toString('base64');

    try {
      const response = await this.httpService.axiosRef.post(
        'https://api.tosspayments.com/v1/payments/confirm',
        {
          paymentKey: dto.paymentKey,
          orderId: dto.orderId,
          amount: dto.amount,
        },
        {
          headers: {
            Authorization: `Basic ${encodedKey}`,
            'Content-Type': 'application/json',
          },
        },
      );

      return response.data;
    } catch (error) {
      const tossError = error.response?.data;
      throw new BadRequestException({
        ...TOSS_PAYMENT_CONFIRM_ERROR,
        detail: tossError?.message || error.message,
        code: tossError?.code,
      });
    }
  }
}
```

### 5.2 결제 취소 로직

```typescript
async cancelPayment(orderId: number, reason: string, userId: number) {
  // 1. 결제 정보 조회
  const payment = await this.paymentRepository.findOne({
    where: { orderId, deletedAt: null },
  });

  if (!payment) {
    throw new BadRequestException(PAYMENT_NOT_FOUND_ERROR);
  }

  // 2. 토스페이먼츠 취소 API 호출
  const secretKey = process.env.TOSS_SECRET_KEY;
  const encodedKey = Buffer.from(`${secretKey}:`).toString('base64');

  try {
    await this.httpService.axiosRef.post(
      `https://api.tosspayments.com/v1/payments/${payment.paymentKey}/cancel`,
      { cancelReason: reason },
      {
        headers: {
          Authorization: `Basic ${encodedKey}`,
          'Content-Type': 'application/json',
        },
      },
    );

    // 3. 결제 상태 변경
    await this.paymentRepository.update(payment.id, {
      status: 'CANCELLED',
      cancelledAt: new Date(),
      cancelReason: reason,
    });

    // 4. 주문 상태 변경
    await this.orderRepository.update(orderId, { status: 'CANCELLED' });

    // 5. 재고 복구
    await this.productService.restoreStockByOrderId(orderId);

    return { success: true };
  } catch (error) {
    throw new BadRequestException({
      ...TOSS_PAYMENT_CANCEL_ERROR,
      detail: error.response?.data?.message || error.message,
    });
  }
}
```

---

## 6. 에러 처리

### 6.1 결제 실패 케이스

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                      결제 실패 시 흐름                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [토스 결제창에서 취소/실패]                                                │
│         │                                                                   │
│         ▼                                                                   │
│   failUrl로 리다이렉트                                                      │
│   https://myshop.com/payments/fail                                         │
│     ?code=PAY_PROCESS_CANCELED                                             │
│     &message=사용자가 결제를 취소했습니다                                    │
│     &orderId=ORD-20260122-001                                              │
│         │                                                                   │
│         ▼                                                                   │
│   * 주문 상태: PENDING 유지 (재결제 가능)                                    │
│   * 일정 시간(예: 30분) 후 미결제 주문 자동 취소 (배치)                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 6.2 에러 코드

| 에러 코드 | 설명 |
|----------|------|
| `ORDER_NOT_FOUND_ERROR` | 주문을 찾을 수 없음 |
| `ORDER_ALREADY_PROCESSED_ERROR` | 이미 처리된 주문 |
| `PAYMENT_AMOUNT_MISMATCH_ERROR` | 결제 금액 불일치 |
| `PAYMENT_NOT_FOUND_ERROR` | 결제 정보를 찾을 수 없음 |
| `TOSS_PAYMENT_CONFIRM_ERROR` | 토스 결제 승인 실패 |
| `TOSS_PAYMENT_CANCEL_ERROR` | 토스 결제 취소 실패 |

### 6.3 토스페이먼츠 에러 코드 (주요)

| 코드 | 설명 |
|------|------|
| `PAY_PROCESS_CANCELED` | 사용자가 결제를 취소함 |
| `PAY_PROCESS_ABORTED` | 결제 진행 중 승인 실패 |
| `INVALID_CARD_COMPANY` | 유효하지 않은 카드사 |
| `INVALID_CARD_NUMBER` | 유효하지 않은 카드번호 |
| `EXCEED_MAX_DAILY_PAYMENT_COUNT` | 일일 결제 한도 초과 |
| `NOT_FOUND_PAYMENT` | 결제 정보를 찾을 수 없음 |
| `ALREADY_PROCESSED_PAYMENT` | 이미 처리된 결제 |

---

## 7. 테이블 구조

### 7.1 ERD

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│     carts       │     │     orders      │     │    payments     │
├─────────────────┤     ├─────────────────┤     ├─────────────────┤
│ id              │     │ id              │     │ id              │
│ userId          │     │ userId          │◀────│ orderId         │
│ productId       │     │ orderNumber     │     │ paymentKey      │
│ optionId        │     │ addressId       │     │ method          │
│ quantity        │     │ status          │     │ amount          │
│ createdAt       │     │ totalAmount     │     │ status          │
│ updatedAt       │     │ memo            │     │ approvedAt      │
│ deletedAt       │     │ paidAt          │     │ cancelledAt     │
└─────────────────┘     │ createdAt       │     │ cancelReason    │
                        │ updatedAt       │     │ receiptUrl      │
                        │ deletedAt       │     │ cardNumber      │
                        └─────────────────┘     │ cardCompany     │
                                │               │ createdAt       │
                                │               │ updatedAt       │
                                ▼               │ deletedAt       │
                        ┌─────────────────┐     └─────────────────┘
                        │ orderProducts   │
                        ├─────────────────┤
                        │ id              │
                        │ orderId         │
                        │ productId       │
                        │ optionId        │
                        │ quantity        │
                        │ price           │
                        │ createdAt       │
                        │ updatedAt       │
                        │ deletedAt       │
                        └─────────────────┘
```

### 7.2 orders 테이블

```sql
CREATE TABLE orders (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  userId BIGINT NOT NULL,
  orderNumber VARCHAR(50) NOT NULL UNIQUE,
  addressId BIGINT NOT NULL,
  status ENUM('PENDING', 'PAID', 'PREPARING', 'SHIPPED', 'DELIVERED', 'CANCELLED') DEFAULT 'PENDING',
  totalAmount INT NOT NULL,
  memo VARCHAR(500),
  paidAt DATETIME,
  createdAt DATETIME DEFAULT CURRENT_TIMESTAMP,
  updatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deletedAt DATETIME,

  INDEX idx_userId (userId),
  INDEX idx_orderNumber (orderNumber),
  INDEX idx_status (status)
);
```

### 7.3 payments 테이블

```sql
CREATE TABLE payments (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  orderId BIGINT NOT NULL,
  paymentKey VARCHAR(200) NOT NULL UNIQUE,
  method VARCHAR(50),
  amount INT NOT NULL,
  status ENUM('READY', 'DONE', 'CANCELLED', 'FAILED') DEFAULT 'READY',
  approvedAt DATETIME,
  cancelledAt DATETIME,
  cancelReason VARCHAR(500),
  receiptUrl VARCHAR(500),
  cardNumber VARCHAR(20),
  cardCompany VARCHAR(50),
  createdAt DATETIME DEFAULT CURRENT_TIMESTAMP,
  updatedAt DATETIME DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  deletedAt DATETIME,

  INDEX idx_orderId (orderId),
  INDEX idx_paymentKey (paymentKey),

  FOREIGN KEY (orderId) REFERENCES orders(id)
);
```

---

## 참고 자료

- [토스페이먼츠 개발자 문서](https://docs.tosspayments.com/)
- [토스페이먼츠 결제 연동 가이드](https://docs.tosspayments.com/guides/payment-widget/integration)
- [토스페이먼츠 API 레퍼런스](https://docs.tosspayments.com/reference)