# 목차
---
- [주차 정보 API `getWeekNo`](#주차-정보-api)
- [딜의 마지막 주차 정보 API `getWeekNo`](#달-마지막-주차-정보-api)

# 주차 정보 api
------
## Decription
---
`date`로 해당 날짜의 weekNo를 가져옵니다.
따로 사용자 인증 필요 없습니다.
## Request
----
### EndPoint
`GET` `/weekNo/v0/:date`
### Header
`application/json`
### Path Parameter
|parameter|Type|Description|
|---|---|---|
|`date`|string|날짜(2020-02-12)|

## Response
----------
```json
{
  "weekNo": {integer},
}
```

# 달 마지막 주차 정보 api
------
## Decription
---
`year`,`month`로 해당 달의 마지막 weekNo를 가져옵니다.
따로 사용자 인증 필요 없습니다.
## Request
----
### EndPoint
`POST` `/weekNo/v0/lastWeekOfMonth`
### Header
`application/json`
### Path Parameter
|parameter|Type|Description|
|---|---|---|
|`year`|number|년도|
|`month`|number|달|

## Response
----------
```json
{
  "weekNo": {integer},
}
```