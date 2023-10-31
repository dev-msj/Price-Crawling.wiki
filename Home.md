주기적으로 옥수수, 콩 등의 선물 가격 정보를 주기적으로 수집하여 일단위 시계열 데이터 DB를 구축합니다.<br>
또한 원하는 종목과 가격 정보를 기간 단위로 조회할 수 있는 Restful API 구축합니다.

### Futures Info

| property | Type | 비고 |
| :---: | :---: | :---: |
| stock_idx | number | timestamp(뒤 4자리 스킵) |
| stock_name | string | - |
| date | string | yyyy-mm-dd |
| open | number | - |
| high | number | - |
| low | number | - |
| close | number | - |
| volume | number | - |

## API Spec

### `GET /futures/{stock}`

- Desc: stock의 요청된 기간의 가격 정보를 반환
- Param: start_date, end_date
- Return Type: **Stock Info** Array

> Param을 전달하지 않을 경우 한 달 가격 정보를 반환