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
