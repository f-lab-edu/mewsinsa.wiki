API는 현재 계속 구현 중이며, 해당 문서에는 구현이 완료된 API만을 작성하였습니다.

## 개요

### Request
body: `application/json`, `multipart/form-data`

```
{
    key: value
}
```

### Response
- status code
- body: `application/json`

- 성공
```
{
    status: "",
    message: "",
    data: {}
}
```

- 실패
  - status: http 상태 코드
  - code: 에러 코드
  - message: 에러 부연 설명

```
{
    status: "",
    code: "",
    data: {}
}
```

---
## 회원 전용 API

### 전시

#### 상품 목록 조회
- Http Method: `GET`
- URI: `display/products`
- Query Parameter:

|이름|타입|설명|
|------|---|---|
|subcategory|string|조회할 상품의 하위 분류|
|page|integer|페이지 번호(입력하지 않을 시 1)|
|count|integer|한 페이지에 보여질 상품 개수|



#### 상품 디테일 정보 보기
- Http Method: `GET`
- URI: `display/products/detail/{productId}`
- Query Parameter:

|이름|타입|설명|
|------|---|---|
|productId|integer|조회할 상품의 아이디|

---
### 주문

#### 주문하기 폼 불러오기
- Http Method: `POST`
- URI: `/orders/form`
- Header: `Authrization` - Access Token

```json
{
  "ordered_product_list": [
    {
      "product_option_id": 1,
      "quantity": 2
    },
    {
      "product_option_id": 13,
      "quantity": 1
    },
    {
      "product_option_id": 20,
      "quantity": 1
    }
  ]
}
```

#### 주문 하기
- Http Method: `POST`
- URI: `/orders`
- Header: `Authrization` - Access Token
```json
{
  "receiver_address": "서울시 송파구 ~~~",
  "receiver_name": "김00",
  "receiver_phone": "010-1234-1234",
  "ordered_product_list": [
    {
      "product_id": 1,
      "product_option_id": 1,
      "quantity": 2,
      "coupon_id": 22,
      "points": 100,
      "coupon_discount_amount": 10,
      "piece_original_price": 10000,
      "piece_promotion_price": 8000,
      "piece_tier_discount_amount": 200
    }
  ],
  "used_points": 1000,
  "use_points_in_advance": false
}
```

#### 주문 취소 하기
- Http Method: `POST`
- URI: `/orders/cancel-order/{orderedProductId}`
- Header: `Authrization` - Access Token

#### 주문에서 배송지 정보 변경하기
- Http Method: `PATCH`
- URI: `/orders/update-address/{orderedProductId}`
- Header: `Authrization` - Access Token

```json
{
  "receiverName": "김00",
  "receiverPhone": "010-1234-5678",
  "receiverAddress": "서울시 강동구 ~~~"
}
```

#### 주문 정보 조회하기
- Http Method: `GET`
- URI: `/orders/{orderId}`
- Header: `Authrization` - Access Token

#### 주문 이력 정보(출고, 배송 현황 등) 조회하기
- Http Method: `GET`
- URI: `/orders/ordered-products/{orderedProductId}/history`
- Header: `Authrization` - Access Token

#### 특정 회원의 주문 내역 조회하기
- Http Method: `GET`
- URI: `/orders/members/{memberId}`
- Header: `Authrization` - Access Token

### 쿠폰

#### 배포 중인 쿠폰 목록 조회하기
- Http Method: `GET`
- URI: `/coupons`
- Query Parameters:
|이름|타입|설명|
|------|---|---|
|page|integer|페이지 번호(입력하지 않을 시 1)|


#### 쿠폰 발급 받기
- Http Method: `POST`
- URI: `/coupons/{couponId}/issue`
- Header: `Authorization` - Access Token

#### 상품에 적용 가능한 모든 쿠폰 목록 조회
- Http Method: `GET`
- URI: `/coupons/products/{productId}`

---
##

## 관리자 전용 API

### 상품

#### 상품 등록
- Http Method: `POST`
- URI: `/products`
```json
{
  "product_name": "검정색 셔츠",
  "brand_id": 1,
  "category": "상의",
  "subcategory": "셔츠",
  "original_price": 30000,
  "product_option_list": [
    {
      "product_option_name": "90",
      "stock": 100
    },
    {
      "product_option_name": "95",
      "stock": 150
    },
    {
      "product_option_name": "100",
      "stock": 150
    }
  ]
}
```

#### 상품 삭제
- Http Method: `DELETE`
- URI: `/products/{productId}`

#### 상품 정보 수정
- Http Method: `PUT`
- URI: `/products/{productId}`

```json
{
  "product_id": 1,
  "product_name": "검은색 반팔티",
  "brand_id": 1,
  "category": "상의",
  "subcategory": "반소매 티셔츠",
  "original_price": 20000
}
```

#### 상품 옵션 삭제
- Http Method: `DELETE`
- URI: `/products/product-options/{productOptionId}`


#### 상품 옵션 수정
- Http Method: `PUT`
- URI: `/products/product-options/{productOptionId}`

```json
{
  "product_option_id": 1,
  "product_option_name": "S",
  "stock": 200
}
```

---
## 
