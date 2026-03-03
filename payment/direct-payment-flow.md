# 바로 결제 플로우 가이드

## 목차

1. [전체 흐름 개요](#1-전체-흐름-개요)
2. [API 명세](#2-api-명세)
3. [상세 플로우](#3-상세-플로우)
4. [프론트엔드 구현](#4-프론트엔드-구현)
5. [장바구니 결제 vs 바로 결제 비교](#5-장바구니-결제-vs-바로-결제-비교)

---

## 1. 전체 흐름 개요

```
[상품 상세] → [주문 생성] → [결제 페이지] → [토스 결제창] → [결제 승인] → [완료]
```

### 흐름도

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  상품 상세    │     │   주문 생성   │     │   결제 페이지 │     │  토스 결제창  │     │   결제 완료   │
│              │     │              │     │              │     │              │     │              │
│ [바로구매]    │ ──▶ │ POST /orders │ ──▶ │ PATCH /orders│ ──▶ │  토스 SDK    │ ──▶ │ POST /confirm│
│  버튼 클릭   │     │  /direct     │     │ /:id         │     │  (프론트)    │     │ (결제승인만) │
│              │     │ (상품정보)   │     │ 배송지/쿠폰/ │     │              │     │              │
│              │     │              │     │ 마일리지 저장 │     │              │     │              │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
```

### 주문 상태 흐름

```
PENDING ──────▶ PAID ──────▶ PREPARING ──────▶ SHIPPED ──────▶ DELIVERED
   │
   └──────────────────────▶ CANCELLED (취소)
```

---

## 2. API 명세

### 바로 결제 API

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/orders/direct` | 상품 정보로 바로 주문 생성 (장바구니 미경유) |
| GET | `/orders/:id` | 주문 상세 조회 (결제 페이지용) |
| PATCH | `/orders/:id` | 주문 정보 업데이트 (배송지, 쿠폰, 마일리지 등) |

### 결제 API (공통)

| Method | Endpoint | 설명 |
|--------|----------|------|
| POST | `/payments/confirm` | 결제 승인 (토스 결제 완료 후) |
| POST | `/payments/cancel` | 결제 취소 |
| GET | `/payments/:orderId` | 결제 정보 조회 |

---

## 3. 상세 플로우

### 3.1 상품 상세 페이지

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              상품 상세 페이지                                 │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌─────────────────────────────────────┐                                  │
│   │  [상품 이미지]                       │                                  │
│   │                                     │                                  │
│   │  산세베리아 기본 화분                │                                  │
│   │  ⭐ 4.8 (120개 리뷰)                │                                  │
│   │                                     │                                  │
│   │  14,900원                           │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  옵션 선택 (여러 개 가능)              │                                  │
│   │  ┌─────────────────────────────┐   │                                  │
│   │  │ 화분 색상: 화이트      ▼    │   │  ← DROP_DOWN 옵션               │
│   │  └─────────────────────────────┘   │                                  │
│   │  ┌─────────────────────────────┐   │                                  │
│   │  │ 화분 사이즈: 중형      ▼    │   │  ← DROP_DOWN 옵션               │
│   │  └─────────────────────────────┘   │                                  │
│   │  ┌─────────────────────────────┐   │                                  │
│   │  │ 카드 메시지: 생일축하해!    │   │  ← INPUT 옵션 (사용자 입력)      │
│   │  └─────────────────────────────┘   │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  수량                               │                                  │
│   │  [ - ]  2  [ + ]                   │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  총 상품금액: 29,800원              │                                  │
│   │                                     │                                  │
│   │  [장바구니 담기]  [바로 구매하기]    │  ← 바로 구매 버튼               │
│   │                                     │                                  │
│   └─────────────────────────────────────┘                                  │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 3.2 바로 주문 생성 (POST /orders/direct)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              바로 주문 생성                                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   [프론트엔드]                              [백엔드]                         │
│                                                                             │
│   ┌─────────────┐   POST /orders/direct   ┌─────────────┐                 │
│   │             │ ──────────────────────▶  │             │                 │
│   │  Request:   │   {                      │  Order API  │                 │
│   │  상품 정보  │     productId: 10,       │             │                 │
│   │  직접 전달  │     quantity: 2,         │  처리:       │                 │
│   │  (옵션배열) │     options: [...]       │  - 상품 검증 │                 │
│   │             │   }                      │  - 재고 확인 │                 │
│   │             │                          │  - 주문 생성 │                 │
│   │             │                          │  - orderId  │                 │
│   │             │ ◀──────────────────────  │    발급     │                 │
│   └─────────────┘   {                      │  - status:  │                 │
│                       orderId: 100,        │    PENDING  │                 │
│                       orderNumber:         └─────────────┘                 │
│                         "ORD-20260122-001",                                 │
│                       totalAmount: 29800                                    │
│                     }                                                       │
│                                                                             │
│   * 장바구니를 거치지 않고 바로 주문 생성                                     │
│   * 상품/옵션/수량 정보를 직접 전달                                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

**Request**
```json
{
  "productId": 10,
  "quantity": 2,
  "options": [
    {
      "productOptionBasicInfoId": 18,
      "productOptionId": 24,
      "optionName": "빨강색",
      "optionQuantity": 1
    },
    {
      "productOptionBasicInfoId": 19,
      "productOptionId": 28,
      "optionName": "중형",
      "optionQuantity": 1
    },
    {
      "productOptionBasicInfoId": 20,
      "optionInputText": "생일 축하합니다!",
      "optionQuantity": 1
    }
  ]
}
```

**옵션 필드 설명**
| 필드 | 타입 | 필수 | 설명 |
|------|------|------|------|
| productOptionBasicInfoId | number | O | 옵션 기본정보 ID |
| productOptionId | number | △ | DROP_DOWN 타입일 때 선택된 옵션 ID |
| optionName | string | △ | 옵션명 (DROP_DOWN 타입) |
| optionInputText | string | △ | 사용자 입력 텍스트 (INPUT 타입) |
| optionQuantity | number | X | 옵션 수량 (기본값: 1) |

**Response**
```json
{
  "status": 201,
  "message": "create direct order success",
  "data": {
    "orderId": 100,
    "orderNumber": "ORD-20260122-001",
    "totalAmount": 29800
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
│   │  ├ 산세베리아 기본 화분              │                                  │
│   │  │ 옵션: 화이트 / 중형              │                                  │
│   │  └ 수량: 2개 .............. 29,800원│                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  📍 배송지 선택         [변경하기]   │                                  │
│   │  서울시 강남구 테헤란로 123          │                                  │
│   │  홍길동 / 010-1234-5678             │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  📝 배송 메모                        │                                  │
│   │  ┌─────────────────────────────┐   │                                  │
│   │  │ 부재시 문 앞에 놓아주세요    │   │                                  │
│   │  └─────────────────────────────┘   │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  🎫 쿠폰 선택          [쿠폰 조회]   │                                  │
│   │  10% 할인 쿠폰 적용 (-2,980원)      │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  💰 마일리지 사용                    │                                  │
│   │  사용가능: 5,000M  [전액 사용]       │                                  │
│   │  ┌─────────────────────────────┐   │                                  │
│   │  │ 5,000                       │   │                                  │
│   │  └─────────────────────────────┘   │                                  │
│   │                                     │                                  │
│   │  ─────────────────────────────────  │                                  │
│   │  상품금액              29,800원     │                                  │
│   │  배송비                +3,000원     │                                  │
│   │  쿠폰 할인             -2,980원     │                                  │
│   │  마일리지 사용         -5,000원     │                                  │
│   │  총 결제금액           24,820원     │                                  │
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

### 3.4 주문 정보 업데이트 (PATCH /orders/:id)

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
│   │             │    usedMileage: 5000     │  - 쿠폰 검증  │                 │
│   │             │  }                       │  - 마일리지   │                 │
│   │             │                          │    검증      │                 │
│   │             │                          │  - 금액 재계산│                 │
│   │             │ ◀──────────────────────  │             │                 │
│   └─────────────┘  {                       └─────────────┘                 │
│                      orderId: 100,                                          │
│                      totalAmount: 24820,   ← 최종 결제 금액                 │
│                      discountAmount: 7980                                   │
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
  "usedMileage": 5000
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
    "totalAmount": 24820,
    "orderPrice": 29800,
    "deliveryFee": 3000,
    "discountPrice": 7980,
    "usedMileage": 5000,
    "couponDiscount": 2980
  }
}
```

### 3.5 토스페이먼츠 결제 → 결제 승인

이후 플로우는 장바구니 결제와 동일합니다.
- 토스페이먼츠 SDK 호출
- 결제 성공 리다이렉트
- POST /payments/confirm 호출
- 결제 완료

---

## 4. 프론트엔드 구현

### 4.1 상품 상세 페이지 - 바로 구매

```typescript
// 옵션 타입 정의
interface SelectedOption {
  productOptionBasicInfoId: number;
  productOptionId?: number;      // DROP_DOWN 타입
  optionName?: string;           // DROP_DOWN 타입
  optionInputText?: string;      // INPUT 타입
  optionQuantity?: number;
}

// 상품 상세 페이지 state
const [selectedOptions, setSelectedOptions] = useState<SelectedOption[]>([]);
const [quantity, setQuantity] = useState(1);

// 옵션 선택 핸들러 (DROP_DOWN)
function handleDropdownOptionSelect(basicInfoId: number, optionId: number, optionName: string) {
  setSelectedOptions(prev => {
    const filtered = prev.filter(opt => opt.productOptionBasicInfoId !== basicInfoId);
    return [...filtered, {
      productOptionBasicInfoId: basicInfoId,
      productOptionId: optionId,
      optionName: optionName,
      optionQuantity: 1,
    }];
  });
}

// 옵션 입력 핸들러 (INPUT)
function handleInputOption(basicInfoId: number, inputText: string) {
  setSelectedOptions(prev => {
    const filtered = prev.filter(opt => opt.productOptionBasicInfoId !== basicInfoId);
    return [...filtered, {
      productOptionBasicInfoId: basicInfoId,
      optionInputText: inputText,
      optionQuantity: 1,
    }];
  });
}

// "바로 구매하기" 버튼 클릭
async function handleDirectPurchase() {
  // 필수 옵션 선택 검증 (상품의 필수 옵션 수와 비교)
  if (requiredOptionCount > 0 && selectedOptions.length < requiredOptionCount) {
    alert('필수 옵션을 선택해주세요.');
    return;
  }

  try {
    // 바로 주문 생성 API 호출
    const response = await fetch('/api/v1/orders/direct', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${accessToken}`,
      },
      body: JSON.stringify({
        productId: product.id,
        quantity: quantity,
        options: selectedOptions,
      }),
    });

    const result = await response.json();

    if (!response.ok) {
      alert(result.message || '주문 생성에 실패했습니다.');
      return;
    }

    // 결제 페이지로 이동
    router.push(`/orders/${result.data.orderId}/payment`);
  } catch (error) {
    console.error('주문 생성 실패:', error);
  }
}
```

### 4.2 결제 페이지 - 주문 정보 업데이트 및 결제

```typescript
// 토스페이먼츠 클라이언트 초기화
const tossPayments = TossPayments('클라이언트_키');

// 결제 페이지 state
const [selectedAddressId, setSelectedAddressId] = useState<number | null>(null);
const [deliveryMemo, setDeliveryMemo] = useState('');
const [selectedCouponId, setSelectedCouponId] = useState<number | null>(null);
const [usedMileage, setUsedMileage] = useState(0);

// "결제하기" 버튼 클릭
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
      amount: serverAmount,
      orderId: order.orderNumber,
      orderName: order.items[0].productName,
      customerName: order.customerName,
      successUrl: `${window.location.origin}/payments/success`,
      failUrl: `${window.location.origin}/payments/fail`,
    });
  } catch (error) {
    console.error('결제 요청 실패:', error);
  }
}
```

### 4.3 결제 성공 페이지

```typescript
// /payments/success 페이지
async function handlePaymentSuccess() {
  const urlParams = new URLSearchParams(window.location.search);

  const paymentKey = urlParams.get('paymentKey');
  const orderId = urlParams.get('orderId');
  const amount = Number(urlParams.get('amount'));

  try {
    // 백엔드로 결제 승인 요청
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
      }),
    });

    const result = await response.json();

    if (result.data.success) {
      // 결제 완료 페이지로 이동
      router.push(`/orders/${result.data.orderId}/complete`);
    }
  } catch (error) {
    router.push('/payments/fail');
  }
}
```

---

## 5. 장바구니 결제 vs 바로 결제 비교

| 구분 | 장바구니 결제 | 바로 결제 |
|------|-------------|----------|
| 주문 생성 API | `POST /orders/checkout` | `POST /orders/direct` |
| Request | `{ cartIds: [1, 2, 3] }` | `{ productId, quantity, options: [...] }` |
| 장바구니 경유 | O | X |
| 여러 상품 주문 | O (여러 장바구니 항목) | X (단일 상품만) |
| 여러 옵션 선택 | O | O (options 배열로 전달) |
| 결제 페이지 | 동일 | 동일 |
| 주문 업데이트 | `PATCH /orders/:id` | `PATCH /orders/:id` |
| 결제 승인 | `POST /payments/confirm` | `POST /payments/confirm` |

### 공통 플로우

```
                    ┌─────────────────────────────────────────────────────┐
                    │                    공통 플로우                        │
                    └─────────────────────────────────────────────────────┘
                                              │
         ┌────────────────────────────────────┼────────────────────────────────────┐
         │                                    │                                    │
         ▼                                    │                                    │
┌─────────────────┐                           │                           ┌─────────────────┐
│   장바구니 결제   │                           │                           │   바로 결제      │
├─────────────────┤                           │                           ├─────────────────┤
│ POST /orders/   │                           │                           │ POST /orders/   │
│   checkout      │                           │                           │   direct        │
│ {cartIds:[...]} │                           │                           │ {productId,...} │
└────────┬────────┘                           │                           └────────┬────────┘
         │                                    │                                    │
         └────────────────────────────────────┼────────────────────────────────────┘
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │   결제 페이지    │
                                    │ GET /orders/:id │
                                    └────────┬────────┘
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │  주문 정보 저장  │
                                    │PATCH /orders/:id│
                                    │ 배송지/쿠폰/    │
                                    │ 마일리지        │
                                    └────────┬────────┘
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │ 토스페이먼츠    │
                                    │   결제창       │
                                    └────────┬────────┘
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │   결제 승인     │
                                    │POST /payments/  │
                                    │   confirm      │
                                    └────────┬────────┘
                                              │
                                              ▼
                                    ┌─────────────────┐
                                    │   결제 완료     │
                                    └─────────────────┘
```

---

## 참고 사항

### 바로 결제 시 주의점

1. **재고 검증**: 주문 생성 시점에 재고 확인 필요
2. **가격 검증**: 상품 가격이 변경되었을 수 있으므로 서버에서 최신 가격으로 계산
3. **옵션 검증**: 선택한 옵션이 유효한지 확인
4. **미결제 주문 처리**: 일정 시간 후 미결제 주문 자동 취소 (배치 작업)

### 백엔드 구현 시 고려사항

```typescript
// POST /orders/direct 컨트롤러
@Post('direct')
@ApiOperation({ summary: '바로 주문 생성' })
async createDirectOrder(
  @Body() dto: DirectOrderCreateDto,
  @GetUser() user: UserEntity,
): Promise<IResponse<OrderCreateResponseDto>> {
  // 1. 상품 존재 여부 확인
  // 2. 옵션 유효성 확인
  // 3. 재고 확인
  // 4. 가격 계산 (최신 가격 기준)
  // 5. 주문 생성 (status: PENDING)
  // 6. orderProducts 생성

  const order = await this.orderService.createDirectOrder(dto, user.id);

  return {
    status: 201,
    message: 'create direct order success',
    data: order,
  };
}
```

### DTO 예시

```typescript
// direct-order-option.dto.ts
export class DirectOrderOptionDto {
  @IsNumber()
  @ApiProperty({ description: '옵션 기본정보 ID', example: 18 })
  productOptionBasicInfoId: number;

  @IsOptional()
  @IsNumber()
  @ApiProperty({ description: '선택된 옵션 ID (DROP_DOWN)', example: 24, required: false })
  productOptionId?: number;

  @IsOptional()
  @IsString()
  @ApiProperty({ description: '옵션명 (DROP_DOWN)', example: '빨강색', required: false })
  optionName?: string;

  @IsOptional()
  @IsString()
  @ApiProperty({ description: '사용자 입력 텍스트 (INPUT)', example: '생일 축하합니다!', required: false })
  optionInputText?: string;

  @IsOptional()
  @IsNumber()
  @ApiProperty({ description: '옵션 수량', example: 1, required: false, default: 1 })
  optionQuantity?: number;
}

// direct-order.create.request.dto.ts
export class DirectOrderCreateDto {
  @IsNumber()
  @ApiProperty({ description: '상품 ID', example: 10 })
  productId: number;

  @IsOptional()
  @IsNumber()
  @Min(1)
  @ApiProperty({ description: '상품 수량', example: 2, required: false, default: 1 })
  quantity?: number;

  @IsOptional()
  @IsArray()
  @ValidateNested({ each: true })
  @Type(() => DirectOrderOptionDto)
  @ApiProperty({
    description: '옵션 정보 배열 (장바구니 옵션과 동일한 구조)',
    type: [DirectOrderOptionDto],
    required: false
  })
  options?: DirectOrderOptionDto[];
}
```

### 옵션 타입별 예시

**DROP_DOWN 옵션** (선택형)
```json
{
  "productOptionBasicInfoId": 18,
  "productOptionId": 24,
  "optionName": "빨강색",
  "optionQuantity": 1
}
```

**INPUT 옵션** (입력형)
```json
{
  "productOptionBasicInfoId": 20,
  "optionInputText": "생일 축하합니다!",
  "optionQuantity": 1
}
```
