# 목차
---
- [여정 생성 API `createJourney`](#여정-생성-api)
- [여정 수정 API `updateJourney`](#여정-수정-api)

# 여정 생성 API
-----
## Decription
---
여정을 생성합니다. 
USER 권한이 필요합니다. (로그인한 상태가 아니라면 에러가 발생합니다.)
## Request
----
### EndPoint
`POST` `/journey/v0`
### Header

### Body Parameter
|parameter|Type|Description|
|---|---|---|
|`title`|string|여정 제목|
|`value1`|string(enum)|여정 가치1|
|`value2`|string(enum)|여정 가치2(2는 필수가 아닙니다.)|
|`date`|string(date)|여정 목표 날짜(해당 여정에 대한 주차 정보를 얻기 위해 날짜를 입력받습니다.)|

## Response
----------
```json
{
  "idx": {integer},
  "title": {string},
  "value1": {string(enum)},
  "value2": {string(enum)},
  "year": {unsigned integer},
  "month": {unsigned integer},
  "weekNo": {integer},
  "date": {string(date)},
  "createdAt": {string(date)},
  "updatedAt": {string(date)},
  "userIdx": {integer}
}
```

# 여정 수정 API
-----
## Decription
---
여정의 제목과 가치를 수정할 수 있습니다.
USER 권한이 필요합니다. (로그인한 상태가 아니라면 에러가 발생합니다.)
## Request
----
### EndPoint
`POST` `/journey/v0/:journeyIdx`
### Header

### Body Parameter
|parameter|Type|Description|
|---|---|---|
|`title`|string|여정 제목|
|`value1`|string(enum)|여정 가치1|
|`value2`|string(enum)|여정 가치2|

- 여정 제목과 가치는 필수가 아닙니다.(ex: 제목만 변경하는 경우 제목만 body에 포함되면 됨)
- 그러나, 가치를 변경하면 value1과 value2 모두 body에 포함되어야 합니다.

## Response
----------
```json
{
  "idx": {integer},
  "title": {string},
  "value1": {string(enum)},
  "value2": {string(enum)},
  "year": {unsigned integer},
  "month": {unsigned integer},
  "weekNo": {unsigned integer},
  "date": {string(date)},
  "createdAt": {string(date)},
  "updatedAt": {string(date)},
  "userIdx": {integer},
}
```