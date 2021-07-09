# 목차
---
- [회고 주차 가치 목록 API `listValues`](#회고-주차-가치-목록-api)
- [회고 생성 API `createRetrospext`

# 회고 주차 가치 목록 API
------
## Decription
---
`지난 주에 찾은 별` 의 가치(별) 목록을 조회하는 API 입니다.
## Request
----
### EndPoint
`GET` `/restrospect/v0/value?{쿼리스트링}`
### Header
`application/json`
### Query Parameter
쿼리 파라미터 필수적으로 전달 주셔야합니다.
|parameter|Type|Description|
|---|---|---|
|`year`|string|년도|
|`month`|string|달|
|`weekNo`|string|주차 정보|
## Response
----------
리스트 형태로 응답이 반환됩니다.
```json
['건강' , .., ]
```
