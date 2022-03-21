# 목차
---
- [회고 주차 가치 목록 API `listValues`](#회고-주차-가치-목록-api)
- [회고 생성 API `createRetrospect`](#회고-생성-api)
- [특정 주차 회고 조회 API `getRetrospect`](#특정-주차-회고-조회-api)
- [회고 스킵 API `skipRetrospect`](#회고-스킵-api)


# 회고 주차 가치 목록 API
------
## Decription
---
회고 레포트의`내가 찾은 별들로 별자리를 만들었어요`와 `지난 주에 찾은 별` 를 조회할 수 있는 API입니다.
`내가 찾은 별들로 별자리를 만들었어요`는 `query string`을 사용하시지 않고 사용해주시면 됩니다.
`지난 주에 찾은 별`의 경우 `query string`을 원하는 년,월 주차에 맞게 사용하시면 됩니다.
## Request
----
### EndPoint
`GET` `/restrospect/v0/value?{쿼리스트링}`
### Header
`application/json`
### Query Parameter
쿼리 파라미터를 전달 주시면 해당 년,월 주차에 맞는 가치 목록을 조회할 수 있습니다.
|parameter|Type|Description|
|---|---|---|
|`year`|string|년도|
|`month`|string|달|
|`weekNo`|string|주차 정보|
## Response
----------
리스트 형태로 응답이 반환됩니다.
```json
{
  "건강": 2,
  "성취": 1,
  ...
}
```

# 회고 생성 API
----
## Decription
---
특정 주차의 회고 레포트를 만드는 API입니다.
## Request
----
### EndPoint
`POST` `/retrospect/v0`
### Header
`application/json`
### Body Parameter
|parameter|Type|Description|
|---|---|---|
|`year`|string|회고를 생성하려는 년도|
|`month`|string|회고를 생성하려는 달|
|`weekNo`|string|회고를 생성하려는 주차 정보|
|`value`|object|회고생성 정보 모두(아래애 `value` 형식 있습니다.)|
|`record1`|string|회고 5단계 감정 느낀 이유1(null가능)|
|`record2`|string|회고 5단계 감정 느낀 이유2(null가능)|
|`record3`|string|회고 5단계 감정 느낀 이유3(null가능)|

`value` 는 다음과 같은 형식으로 보내주셔야합니다.
```json
{
  "y": {array(enum)}, // 회고 2단계 가장 가까이 닿은 별
  "n": {array(enum)}, // 회고 2단계 와닿지 않은 별
  "health":{integer(1~5)}, // 3-1단계
  "happy": {integer(1~5)}, // 3-2단계
  "challenge": {integer(1~5)}, // 3-3단계
  "moderation": {interger(1~5)}, // 3-4단계
  "emoticon": {array(enum)}, //4단계
  "need": {array(enum)} // 6단계
}
```

##### 별 (가치)의 enum: 
  - HAPPINESS: '행복',
  - CONTROL: '절제',
  - GRATITUDE: '감사',
  - REST: '휴식',
  - GROWTH: '성장',
  - CHANGE: '변화',
  - HEALTH: '건강',
  - OVERCOME: '극복',
  - CHALLENGE: '도전',

##### emoticon의 enum:
  - COMFORTABLE: '편안',
  - INCONVENIENCE: '불편',
  - EXPECTATION: '기대',
  - FRUSTRATED: '답답',
  - EASY: '무난',
  - JOY: '기쁨',
  - ANGRY: '화남',
  - REGRETFUL: '아쉬운',
  - SATISFACTION: '만족',

## Response
----------
`200`
```json
{
  "id":
}
```

# 회고 조회 API
----
## Decription
---
특정 주차의 회고 정보를 조회하는 API 입니다.
## Request
----
### EndPoint
`GET` `/restrospect/v0?year=${year}&month=${month}&weekNo=${weekNo}`
### Header
`application/json`
### Path Parameter
|parameter|Type|Description|
|---|---|---|
|`year`|string|조회하려는 년도|
|`month`|string|조회하려는 달|
|`weekNo`|string|조회하려는 주차 정보|

## Response
----------
`200`
```json
{
    "value": {
        "y": [
            "행복"
        ],
        "n": [
            "건강"
        ],
        "health": 2,
        "happy": 1,
        "challenge": 2,
        "moderation": 3,
        "emoticon": [
            "편안"
        ],
        "need": [
            "건강"
        ]
    },
    "idx": 6,
    "record1": null,
    "record2": null,
    "record3": null,
    "year": 2022,
    "month": 1,
    "weekNo": 4,
    "createdAt": "2022-01-28T12:00:27.560Z",
    "updatedAt": "2022-01-28T12:00:27.560Z",
    "userIdx": 20
}
```

# 회고 스킵 API
----
## Decription
---
특정 주차의 회고를 스킵하는 API 입니다.
해당 API는 요청한 년, 월, 주차의 기본여정의 row에 회고 스킵여부를 저장합니다.
회고 스킵 여부를 결정할 시 그 주차의 기본 여정을 확인하면 됩니다.
## Request
----
### EndPoint
`PATCH` `/restrospect/v0/skip`
### Header
`application/json`
### BODY Parameter
|parameter|Type|Description|
|---|---|---|
|`year`|number|변경하려는 년도|
|`month`|number|변경하려는 달|
|`weekNo`|number|변경하려는 주차 정보|

## Response
----------
`201`
```json
{
    "isRetrospectSkipped": true
}
```
---------
| body에 year, month, weekNo 중 하나라도 없는 경우
```json
{
    "code": 24,
    "message": "주차 정보가 없습니다."
}
```
---------
| 해당 주차의 여정이 없는 경우
```json
{
    "code": 12,
    "message": "해당 여정이 존재하지 않습니다."
}
```