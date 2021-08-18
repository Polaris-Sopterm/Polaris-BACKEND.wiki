# 목차
- [홈 배너 조회 API `getHomeBanner`](#홈-배너-조회-api)

<br/><br/><br/>

# 홈 배너 조회 API
## Decription
홈 화면의 상단 부분(배너) 관련 API입니다.
## Request

### EndPoint
`GET` `/home/v0/banner/:isSkipped`
### Header
`application/json`
### Path Variable
- `isSkipped`: Boolean(true/false) (사용자의 회고 건너뛰기 여부)
## Response
> Case1: 여정 작성 완료
```json
{
    "case": "journey_complete",
    "starList": [],
    "mainText": "오늘 별을 찾으러\n떠나볼까요?",
    "boldText": "별을 찾으러",
    "bannerTitle": null,
    "bannerText": null,
    "buttonText": null
}
```
---
> Case2: 여정 작성 미완료
```json
{
    "case": "journey_incomplete",
    "starList": [],
    "mainText": "새로운 여정의 시작은\n언제나 설레지 않나요?",
    "boldText": "새로운 여정의 시작",
    "bannerTitle": "폴라리스와 함께하는 일주일",
    "bannerText": "다음주의 여정을 세워보고\n이번엔 어떤 별을 찾을지 생각해보세요.",
    "buttonText": "여정 세우기"
}
```
---
> Case3: 회고 유도
```json
{
    "case": "retrospect",
    "starList": [],
    "mainText": "8월 2째주\n어떤 별을 찾았는지 확인해보세요!",
    "boldText": "8월 2째주",
    "bannerTitle": "여정을 돌아볼 시간이에요.",
    "bannerText": "이번주의 여정을 돌아보면서\n어떤 일주일을 보냈는지 되돌아보세요.",
    "buttonText": "여정 돌아보기"
}

```

<br/><br/><br/>