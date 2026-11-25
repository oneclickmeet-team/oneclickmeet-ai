# 장소 인식 응답에 `price` 필드 추가 (AI → 서버)

> 2026-11-25 · 연동 상세는 [BACKEND_INTEGRATION.md](BACKEND_INTEGRATION.md)를 봐 주세요.

## 요약

장소 인식 응답의 후보마다 **`price` 필드를 추가했습니다. 값은 항상 `null`입니다.**

AI 서버는 링크·캡쳐에서 가격을 뽑지 않습니다. 가격은 사용자가 앱에서 직접 입력하기 때문에, 자리만 맞춰 두고 비워서 보냅니다.

## 대상 API

| API | 위치 |
|---|---|
| `POST /place-recognitions` (P03 링크·텍스트 인식) | `candidates[]`, `groups[].best`, `groups[].others[]` |
| `POST /place-image-recognitions` (P04 스크린샷 인식) | 위와 같음 |

장소 후보 검색(P02 `GET /place-candidates`)과 교체 후보(`POST /place-candidates/replacements`)에는 **넣지 않았습니다.** 필요하면 말씀해 주세요.

## 필드

| 필드 | 타입 | 값 | 설명 |
|---|---|---|---|
| `price` | `integer \| null` | 항상 `null` | 가격(원). AI는 채우지 않음. 사용자가 앱에서 입력 |

## 응답 예시

```json
{
  "status": "CANDIDATES_FOUND",
  "candidates": [
    {
      "name": "리사르커피",
      "address": "서울 성북구 ...",
      "latitude": 37.59,
      "longitude": 127.01,
      "matchType": "EXACT",
      "matchReasons": ["이름 일치"],
      "tags": [],
      "tagPostCount": null,
      "price": null
    }
  ]
}
```

## 서버 파트 확인 요청

| 항목 | 확인 |
|---|---|
| 응답 DTO에 `price`(nullable 정수)를 받을 자리를 두거나, 모르는 필드를 무시하도록 되어 있는지 | [ ] |
| AI가 보내는 `price`는 항상 `null`이므로, 저장할 때는 사용자가 입력한 값을 쓰기 | [ ] |
| 필드 이름을 `price`로 맞출지 (다른 이름을 쓰면 알려 주세요. AI 쪽은 한 줄만 바꾸면 됩니다) | [ ] |
