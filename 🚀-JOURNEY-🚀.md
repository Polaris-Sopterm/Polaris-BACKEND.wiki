# 목차

- [여정 생성 API `createJourney`](#1️⃣-여정-생성-api)
- [여정 수정 API `updateJourney`](#2️⃣-여정-수정-api)
- [여정 수정 API `getJourneyTitleList`](#3️⃣-여정-제목-목록-api)

<br/><br/><br/>

# 1️⃣ 여정 생성 API

## Decription

여정을 생성합니다. <br/>
USER 권한이 필요합니다. (로그인한 상태가 아니라면 에러가 발생합니다.)
## Request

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
```json
{
  "idx": {integer},
  "title": {string},
  "value1": {string(enum)},
  "value2": {string(enum)},
}
```

<br/><br/><br/>

# 2️⃣ 여정 수정 API

## Decription

여정의 제목과 가치를 수정할 수 있습니다.
USER 권한이 필요합니다. (로그인한 상태가 아니라면 에러가 발생합니다.)

`default` 여정일 경우 제목만 수정 불가합니다. -> 해당 부분 구현 예정입니다.
## Request

### EndPoint
`PATCH` `/journey/v0/:journeyIdx`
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

```json
{
  "idx": {integer},
  "title": {string},
  "value1": {string(enum)},
  "value2": {string(enum)},
}
```

<br/><br/><br/>

# 3️⃣ 여정 제목 목록 API

## Decription

여정 제목 목록을 반환합니다. (날짜별 할 일 생성에서 필요합니다.) <br/>
USER 권한이 필요합니다. (로그인한 상태가 아니라면 에러가 발생합니다.)
## Request

### EndPoint
`GET` `/journey/v0/title?date`
- query param인 `date`가 없으면 에러가 발생합니다.

### Header

## Response
```json
[ 
  {
    "idx": {integer},
    "title": {string},
    "year": {integer},
    "month": {integer},
    "weekNo": {integer},
    "userIdx": {integer},
  },
]
```
