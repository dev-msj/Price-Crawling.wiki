>**주기적으로 옥수수, 콩 등의 선물 가격 정보를 주기적으로 수집하여 일단위 시계열 데이터 DB를 구축합니다.**<br>
>**또한 원하는 종목과 가격 정보를 기간 단위로 조회할 수 있는 Restful API 구축합니다.**

## API Spec

### `GET /futures/{futures_name}`

- Desc: futures_name의 한 달 가격 정보를 반환
- Return: **Futures** Array

### `GET /futures/{futures_name}/{start_date}/{end_date}`

- Desc: futures_name의 요청된 기간의 가격 정보를 반환
- Return: **Futures** Array

### `POST /futures`

- Desc: 선물 주식 데이터 업데이트 작업 요청
- Return: "success" || Error Message

---

***Futures***

| property | Type | 비고 |
| :---: | :---: | :---: |
| futures_id | number | timestamp(뒤 3자리 스킵) |
| futures_name | string | - |
| futures_date | string | yyyy-mm-dd |
| open_price | number | - |
| high_price | number | - |
| low_price | number | - |
| close_price | number | - |
| volume | number | - |