# 목차
- [홈 배너 조회 API `getHomeBanner`](#홈-배너-조회-api)

<br/><br/><br/>

# 홈 배너 조회 API
## Decription
홈 화면의 상단 부분(배너) 관련 API입니다.
## Request

### EndPoint
`GET` `/home/v0/banner`
### Header
`application/json`
### query param
query parameter이지만 필수로 인자를 전달해주셔야합니다. 
|parameter|Type|Description|
|---|---|---|
|`year`|string|년도|
|`month`|string|월|
|`weekNo`|string|주차 정보|

인자를 붙이지 않을 시 아래와 같은 에러를 반환합니다.
```json
{
    "code": 31,
    "message": "주차 정보가 없습니다."
}
```
## Response
#### 1. journey_complete
> Case1-1: 이번주 아닌 경우 & 여정 미존재
```json
{
    "case": "journey_complete",
    "starList": [
        {
            "name": "empty",
            "level": 0
        }
    ],
    "mainText": "이 주에는\n생성된 여정이 없어요.",
    "boldText": "이 주에는",
    "bannerTitle": null,
    "bannerText": null,
    "buttonText": null,
    "lastWeek": {}
}
```
> Case1-2: 이번주 아닌 경우 & 여정 존재
```json
{
    "case": "journey_complete",
    "starList": [
        {
            "name": "성장",
            "level": 1
        }
    ],
    "mainText": "3월 1째주에\n찾은 별들이에요!",
    "boldText": "3월 1째주",
    "bannerTitle": null,
    "bannerText": null,
    "buttonText": null,
    "lastWeek": {}
}
```
> Case1-3: 이번주
```json
{
    "case": "journey_complete",
    "starList": [
        {
            "name": "성장",
            "level": 0
        }
    ],
    "mainText": "오늘 별을 찾으러\n떠나볼까요?",
    "boldText": "별을 찾으러",
    "bannerTitle": null,
    "bannerText": null,
    "buttonText": null,
    "lastWeek": {}
}
```
---
#### 2. journey_incomplete
> Case2: 여정 유도
```json
{
    "case": "journey_incomplete",
    "starList": [],
    "mainText": "여정을 세우고\n더 보람찬 일주일을 보내보세요.",
    "boldText": "더 보람찬 일주일을 보내보세요.",
    "bannerTitle": "폴라리스와 함께하는 일주일",
    "bannerText": "다음주의 여정을 세워보고\n이번엔 어떤 별을 찾을지 생각해보세요.",
    "buttonText": "여정 세우기",
    "lastWeek": {}
}
```
---
#### 3. retrospect
> Case3: 회고 유도
```json
{
    "case": "retrospect",
    "starList": [],
    "mainText": "때로는\n휴식도 도움이 됩니다.",
    "boldText": "때로는",
    "bannerTitle": "쉬어간 여정을 돌아보는 의미",
    "bannerText": "쉬는 것은 써버린 시간이 아니라\n더 나은 다음주를 위한 도움닫기니까요.",
    "buttonText": "여정 돌아보기",
    "lastWeek": {
        "year": 2022,
        "month": 3,
        "weekNo": 2
    }
}

```

<br/><br/><br/>