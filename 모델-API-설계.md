책 커머스 “북적북적”의 AI 서버 API 명세다.

## **목차**

1. 엔드포인트 목록
2. 입력·출력 형식 명세
3. 서비스 구조에서의 역할과 연동
4. API 호출 예시와 예시 응답
5. 공통 규약

---

## **1. 엔드포인트 목록**

**BE → AI** — 백엔드가 호출한다.

| **#** | **메서드·경로**                          | **기능**                                                                    | **버전**        |
| ----- | ----------------------------------- | ------------------------------------------------------------------------- | ------------- |
| ①     | `POST /search`                      | AI 검색 — 하이브리드(키워드+벡터), 화면 지정 필터·정렬, 0건 fallback                           | V1            |
| ②     | `POST /embeddings`                  | 텍스트 임베딩 — 검색 쿼리·도서 문서 공용 (내부 전용)                                          | V1            |
| ③     | `POST /recommendations/chat`        | 대화형 추천 1턴 — 질의 해석, spec 갱신, 카드 최대 3장. **(V2)** 사진이 첨부되면 같은 턴에서 표지 인식(VLM) | V1 (이미지 턴 V2) |
| ④     | `POST /recommendations/feed`        | 개인화 추천 목록 — 홈 “이런 책 어때요?”                                                 | V1            |
| ⑤     | `POST /books/{bookId}/match-reason` | 도서 상세의 추천 이유 (캐시 우선)                                                      | V1            |
| ⑥     | `POST /preferences/extractions`     | 야간 배치 — 종료된 대화 세션에서 취향 기억 추출 (동의자만)                                       | V2            |
| ⑦     | `POST /preferences/profile`         | 온보딩 응답·기억 → 취향 프로필(centroid) 생성·재계산                                       | V1            |
| ⑧     | `POST /agent/act`                   | 쇼핑 에이전트 턴 — tool 실행                                                       | V2            |
| ⑨     | `GET /health`                       | 구성 요소별 상태 점검                                                              | 공통            |

**AI → BE** — 반대 방향은 엔드포인트가 아니라 **tool**이다 (V2 쇼핑 에이전트 전용).

| **tool**          | **기능**                                     | **성격**                   | **제약**                |
| ----------------- | ------------------------------------------ | ------------------------ | --------------------- |
| `cart.add`        | 장바구니 담기                                    | **쓰기**                   | 멱등키 필수. BE가 재고·권한 재검증 |
| `cart.update`     | 장바구니 수량 변경·항목 삭제(수량 0 = 삭제)                | **쓰기**                   | 멱등키 필수. 본인 장바구니만      |
| `cart.view`       | 장바구니 목록 요약(썸네일·수량·합계)                      | 읽기                       | 본인만                   |
| `order.preview` | 구매 직전 주문 초안 요약(수량·배송지·결제수단·금액). **주문을 생성하지 않는다** | 읽기 | 본인만. [주문하기]는 결제 화면으로 이동만 |
| `inventory.check` | 재고 조회                                      | 읽기                       | —                     |
| `delivery.track`  | 배송 조회                                      | 읽기                       | 본인 주문만                |
| `book.detail`     | 도서 메타 조회(가격·별점·재고·간단 소개) — 비교·담기 발화의 수치 근거 | 읽기                       | —                     |

- **`recommendations.candidates`는 BE tool이 아니다.** ⑧이 선택형(“예산 안에서 N권”) 후보를 만들 때 쓰는 **AI 서버 내부 모듈**이며, ④와 같은 채점 로직을 재사용한다. `tool_calls[]`에는 감사(audit)를 위해 기록되지만 BE로 나가는 호출은 아니다.
- **인증** — AI→BE tool 호출은 방향 전용 서비스 토큰으로 인증하고(§5), **소유권은 BE가 `user_id` 기준으로 tool마다 재확인**한다. “본인만”·“본인 주문만”은 그 재확인을 뜻한다.

---

## **2. 입력·출력 형식 명세**

### **① AI 검색 — `POST /search`**

> 키워드와 벡터 유사도를 RRF로 합쳐 검색한다. LLM을 쓰지 않으며, 필터·정렬은 화면에서 고른 값만 적용한다.

#### **입력**

```json
{ "query": "김영하 여행의 이유",
  "filters": { "category": "에세이", "price_min": 10000, "price_max": 20000,
               "pub_year_from": 2020, "pub_year_to": 2026, "in_stock_only": true },
  "sort": "relevance",
  "cursor": null,
  "size": 15 }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`query`|string|✅|검색어. 1–200자. 위반 시 400|
|`filters`|object|—|화면에서 사용자가 고른 필터|
|`filters.category`|string|—|카테고리명|
|`filters.price_min` · `.price_max`|int|—|판매가 구간(원)|
|`filters.pub_year_from` · `.pub_year_to`|int|—|출간연도 구간|
|`filters.in_stock_only`|bool|—|품절 도서 제외|
|`sort`|enum|—|`relevance`(기본) · `newest` · `price_asc` · `price_desc` · `popular`|
|`cursor`|string?|—|직전 응답의 `next_cursor`를 그대로 싣는다. 첫 요청은 생략. 30분 만료(§5)|
|`size`|int|—|페이지 크기. 기본 15, **최대 50**. 50 초과는 400 `invalid_request`(§5)|

#### **출력 (200)**

```json
{ "message": "search_success",
  "data": {
    "results": [ { "book_id": 2077, "title": "여행의 이유", "author": "김영하",
                   "publisher": "문학동네", "price": 13500, "in_stock": true,
                   "cover_url": "https://…/2077.jpg" } ],
    "next_cursor": "eyJ…(서명됨)",
    "fallback": null } }
```

**0건 응답** — “추천에게 물어보기” 배너 신호. 자동 전환하지 않고 제안만 한다.

```json
{ "message": "search_success",
  "data": {
    "results": [],
    "next_cursor": null,
    "fallback": { "message": "원하는 책을 못 찾았어요. AI 추천에게 물어볼까요?" } } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`results`|object[]|검색 결과 목록. 없으면 `[]`|
|`results[].book_id`|int|커머스 도서 PK|
|`results[].title` · `.author` · `.publisher`|string|제목 · 저자 · 출판사|
|`results[].price`|int|판매가(원). 할인 적용 후|
|`results[].in_stock`|bool|재고 여부|
|`results[].cover_url`|string|표지 이미지 URL|
|`next_cursor`|string?|다음 페이지 커서. 마지막이면 `null`. 다음 요청의 `cursor`에 그대로 싣는다|
|`fallback`|object?|0건일 때만 채워진다. 그 외에는 `null`|
|`fallback.message`|string|배너 문구. 배너를 누르면 AI 추천 챗봇(SEARCH-001)으로 이동한다|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|공통 — `query` 1–200자·`size` 최대 50 등 형식·길이·범위 위반|
|401|`unauthorized`|공통 — 서비스 토큰 누락·불일치|
|410|`cursor_expired`|커서가 만료·해석 불가이거나 **검색어·필터·정렬·강등 모드**가 커서와 다를 때. 첫 요청부터 다시 한다|
|429|`rate_limited`|공통 — 호출 한도 초과. `Retry-After` 동반|
|500|`internal_server_error`|공통 — AI 서버 미처리 예외. **키워드·벡터 경로가 동시에 불능**이면(예: DB 전면 장애) 강등이 아니라 500|
|200 (강등)|`search_success` + `X-Degraded: keyword-only`|벡터 인덱스·임베딩 장애. 키워드 검색만으로 응답한다|

- `popular`(인기순)은 자체 24h 판매·조회 집계다.

---

### **② 텍스트 임베딩 — `POST /embeddings`**

> 검색어·도서 문서 임베딩의 단일 창구다(내부 전용). 한 호출당 **최대 256건**이라 대량 적재는 호출을 나눈다.
> 
> **모델은 `bge-m3-2026q3`(dim 1024)로 고정한다.** 저장 인덱스 차원과 일치해야 하며. 교체 시 `model` 값과 `dim`이 함께 바뀌고 인덱스 재적재가 선행된다.

#### **입력**

```json
{ "texts": ["쓸쓸하고 담담한 위로"], "purpose": "query" }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`texts`|string[]|✅|임베딩할 텍스트.|

**1–256개**(초과는 400 `invalid_request`), 각 ≤ 8,192 토큰(초과는 400) |

|`purpose` | enum | — | `query`(검색어) · `document`(도서 문서). **기본 `document`** |

#### **출력 (200)**

```json
{ "message": "embed_success",
  "data": { "vectors": [[0.0123, -0.0456, "…"]], "dim": 1024, "model": "bge-m3-2026q3" } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`vectors`|float[][]|입력 순서와 1:1 대응|
|`dim`|int|벡터 차원(1024). 저장된 인덱스와 다르면 호출자가 거부해야 한다|
|`model`|string|어떤 모델로 만들었는지 기록용. 이 값으로 모델을 고르지는 않는다 (`bge-m3-2026q3`)|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|공통 — `texts` 1–256개·각 8,192 토큰 한도 위반 등 형식 위반|
|401|`unauthorized`|공통 — 서비스 토큰 누락·불일치|
|413|`payload_too_large`|요청 본문이 상한(약 4MB)을 넘을 때|
|429|`rate_limited`|공통 — 호출 한도 초과. `Retry-After` 동반|
|500|`internal_server_error`|공통 — AI 서버 미처리 예외|
|503|`upstream_unavailable`|임베딩 업스트림 한도·장애. `Retry-After` 만큼 대기 후 재시도|

---

### **③ 대화형 도서 추천 — `POST /recommendations/chat`**

> V1 핵심 기능. 이번 발화로 조건 스펙(`spec`)을 갱신하고 후보를 검색한다. 카드 최대 3장(매칭 점수·이유)과 말풍선(`reply`)을 한 턴에 돌려준다.
> 
> **(V2) `image_ref`가 있으면 이미지 턴이다.** 사진은 발화 없이 즉시 전송되므로 `message`와 배타다. 같은 엔드포인트가 표지를 인식해 `recognition`을 채우고 `spec.anchor_book`을 그 책으로 바꾼다. 별도 인식 엔드포인트는 없다. “나의 도서관에 담을까요?”는 BE가 `recognition.book_id`로 판단한다.
> 
> **새 대화**: AI 추천 탭에 들어갈 때마다 시작된다. 상세를 보고 돌아오는 것은 진입이 아니다. **V1**: 대화는 클라이언트가 세션 안에서만 들고 다니고 화면을 벗어나면 버린다. **V2**: 스레드는 첫 메시지를 보낼 때 BE가 만든다.

#### **입력**

```json
{ "user_id": 123,
  "consented": true,
  "spec": { "…": "현재 조건 스펙(6키 완전체)" },
  "message": "너무 무겁지 않은 걸로",
  "recent_turns": [ { "role": "user", "text": "비 오는 날 읽을 책 추천해줘" } ],
  "exclude_book_ids": [4021],
  "image_ref": null }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`user_id`|int|✅|사용자 PK|
|`consented`|bool|✅|취향 수집 동의.|

`false`면 (V2) 기억 추출을 하지 않는다. V1 동작에는 영향 없음 |

|`spec` | object | ✅ | 현재 조건 묶음(6키). 서버가 형식을 검증한다. **조달 경로 — V1: 클라이언트가 세션에 들고 있던 직전 응답의 `spec`을 그대로 싣는다. V2: BE가 스레드에 저장된 마지막 `spec`을 싣는다.** 첫 턴은 초기 spec|`message` | string | 조건부 ✅ | 이번 턴 발화. 1–200자. **`image_ref`와 배타.** 텍스트 턴에는 필수, 이미지 턴에는 금지. 둘 다 있거나 둘 다 없으면 400|
|`recent_turns` | object[] | — | 최근 대화 턴(`role`·`text`). **최대 20턴**(초과분은 서버가 최근 20턴만 사용, §5), `text` 각 200자(초과는 400)|
|`exclude_book_ids` | int[] | — | 이번 대화에서 이미 보여준 도서. 사용자가 직접 뺀 `spec.exclude`와 다르다. **서버는 후보 검색 시 `exclude_book_ids` ∪ `spec.exclude`(합집합)를 결과에서 제외한다**|
|`image_ref` | string? | — | **(V2)** 표지 사진의 **Pre-signed URL**(BE가 업로드 후 발급). 1장, JPG·PNG, 10MB 이하. 있으면 이 턴은 **이미지 턴**(`message`와 배타). 만료 URL은 404 `image_not_found`, 10MB 초과는 413, JPG·PNG 외(GIF·WebP·HEIC 등)·디코드 불가는 422 `image_unreadable`|

**`spec` 스키마** — 서버가 이 형식을 검증한다.

```json
{ "intent": "semantic",
  "exact":    { "title": null, "author": null, "publisher": null },
  "filters":  { "category": "에세이", "price_max": 20000, "in_stock_only": true },
  "semantic": "비 오는 날 카페에서 읽을 잔잔한 책",
  "anchor_book": null,
  "exclude":  [4021] }
```

**6개 키는 요청·응답 모두 항상 존재한다.** 빈 값은 `null` · `{}` · `[]`로 채운다. 키가 빠지면 422 `spec_schema_violation`이다. 아래 **초기 spec**이 그 기본형이다.

|**키**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`intent`|enum|✅|`exact`(제목·저자 지정) · `semantic`(분위기·상황)|
|`exact.title` · `.author` · `.publisher`|string?|✅|지정된 값. 없으면 `null`|
|`filters`|object|✅|①의 `filters`와 같은 키. 재고 조건은 `in_stock_only`이며 응답의 `in_stock`과 다르다|
|`semantic`|string?|✅|분위기·상황 서술|
|`anchor_book`|int?|✅|기준 도서 PK. 이미지 턴에서 인식된 책이 여기 들어간다|
|`exclude`|int[]|✅|사용자가 직접 뺀 도서|

**초기 spec** — 새 스레드의 첫 턴, 그리고 422 이후 초기화할 때 BE가 보내는 값이다.

```python
{ "intent": "semantic", "exact": { "title": null, "author": null, "publisher": null },
  "filters": {}, "semantic": null, "anchor_book": null, "exclude": [] }
```

#### **출력 (200) — 일반 추천 턴**

```python
{ "message": "recommend_success",
  "data": {
    "reply": "비 오는 날 분위기에 맞춰 골라봤어요.",
    "spec": { "…": "갱신된 스펙(6키 완전체)" },
    "recognition": null,
    "cards": [ { "book_id": 1088, "rank": 1, "match_score": 87,
                 "title": "달러구트 꿈 백화점", "author": "이미예", "price": 12420,
                 "reason_short": "비 오는 날의 차분한 분위기와 어울리는 따뜻하고 가벼운 판타지예요.",
                 "match_basis": [ { "label": "분위기", "detail": "잔잔함" }, { "label": "가격", "detail": "조건 충족" } ],
                 "reason_ref": "mr_chat_1088_123_9f2a" } ],
    "followup": null,
    "buttons": [],
    "degraded": false } }
```

> **`buttons`·`degraded`는 V1 일반 턴에도 항상 존재한다**(§5). 일반 턴은 보통 `buttons: []` · `degraded: false`.

#### **출력 (200) — 이미지 턴 (`image_ref` 있음) (V2)**

표지를 특정한 경우 — 소개 문장 + **비슷한 책 카드**(일반 턴과 같은 규칙) + 나의 도서관 제안 버튼.

```python
{ "message": "recommend_success",
  "data": {
    "reply": "이 책은 《달러구트 꿈 백화점》(이미예)예요. 잠든 사이 꿈을 사고파는 상점 이야기예요. 비슷한 결의 책도 함께 골라봤어요.",
    "spec": { "…": "anchor_book이 1088로 갱신된 스펙" },
    "recognition": { "recognized": true, "book_id": 1088, "candidates": [] },
    "cards": [ { "book_id": 4021, "rank": 1, "…": "일반 턴과 같은 카드 형식" } ],
    "followup": null,
    "buttons": [ { "label": "네", "action": "library_add", "book_id": 1088 },
                 { "label": "아니요", "action": "dismiss" } ],
    "degraded": false } }
```

**인식 후보가 여럿인 경우** — 확정하지 않고 후보를 최대 3개 제시해 사용자가 고르게 한다.

```python
{ "message": "recommend_success",
  "data": {
    "reply": "이 책이 맞을까요? 비슷한 표지가 몇 권 있어요.",
    "spec": { "…": "anchor_book은 아직 갱신하지 않은 스펙(null 유지)" },
    "recognition": { "recognized": false, "book_id": null,
      "candidates": [ { "book_id": 1088, "title": "달러구트 꿈 백화점", "author": "이미예",
                        "cover_url": "https://…/1088.jpg", "confidence": 0.62 },
                      { "book_id": 4021, "title": "…", "author": "…",
                        "cover_url": "…", "confidence": 0.55 } ] },
    "cards": [],
    "followup": null,
    "buttons": [ { "label": "달러구트 꿈 백화점", "action": "confirm_book", "book_id": 1088 },
                 { "label": "다시 찍기", "action": "retake" } ],
    "degraded": false } }
```

인식 실패면 200에 `candidates: []`와 안내 `reply`로 응답한다.

|**필드**|**타입**|**설명**|
|---|---|---|
|`reply`|string|말풍선 1–2문장. 이미지 턴에서는 책 소개 문장. 최대 200자. 스트리밍은 이 필드만|
|`spec`|object|갱신된 조건 묶음(항상 6키). 다음 턴에 그대로 보낸다|
|`cards`|object[]|최대 3장, 배열 순서가 곧 순위. 이유를 못 만들면 빼서 더 적을 수 있다. **이미지 턴에서는 표지를 특정한 경우(`recognition.recognized: true`)에만 “비슷한 책” 카드를 일반 턴과 같은 규칙으로 채운다. 후보가 여럿이거나 인식 실패면 `[]`**|
|`cards[].book_id`|int|커머스 도서 PK|
|`cards[].rank`|int|1–3. 배열 인덱스 + 1과 항상 같다 — 화면 표기·⑤ 전달용|
|`cards[].match_score`|int|0–100. **④와 계산식이 다르다.** ④는 취향 centroid 유사도 하나지만, 여기는 이번 질의(`spec.semantic`) 유사도와 취향 centroid 유사도를 함께 쓴다|
|`cards[].title` · `.author`|string|제목 · 저자|
|`cards[].price`|int|판매가(원)|
|`cards[].reason_short`|string|한 줄 추천 이유(카드 노출용). 근거 없는 내용은 넣지 않는다. ④ `items[].reason_short`와 같은 이름·성격|
|`cards[].match_basis`|object[]|근거 항목 `{label, detail}`. **카드에 표시하는 배지 전용.** 상세 화면의 근거는 ⑤가 따로 만든다(이 값을 그대로 넘기지 않는다)|
|`cards[].reason_ref`|string|카드마다 고유한 키. ⑤의 캐시 키이며 클라이언트는 해석하지 않고 그대로 넘긴다|
|`followup`|string?|**텍스트 턴에서 `cards`가 비면 항상 채운다** — 되묻는 문장. 카드가 있으면 `null`. **이미지 턴은 카드 유무와 무관하게 항상 `null`** — 후보 선택·재촬영·도서관 담기 안내는 `buttons`로 한다|
|`buttons`|object[]|인라인 버튼. 없으면 `[]`. `action` 값은 §5 “버튼 action 통합 표” 참조|
|`recognition`|object?|**이미지 턴에만** 채워진다. 그 외 `null`|
|`recognition.recognized`|bool|카탈로그의 책으로 특정했는지. `true`면 `book_id`가 있고 `false`면 `null`|
|`recognition.book_id`|int?|특정된 커머스 도서 PK. 실패 시 `null`. 나의 도서관 추가 여부는 BE가 이 값으로 판단|
|`recognition.candidates`|object[]|후보가 여럿이라 확정하지 못했을 때만 채운다(`recognized: false`). 최대 3개, `confidence` 내림차순. 항목: `book_id` · `title` · `author` · `cover_url` · `confidence`(0–1, **내부 판정용 — 화면에 숫자로 노출하지 않는다**, §5 점수 예외). 특정·실패 시에는 `[]`|
|`degraded`|bool|`true`면 폴백 모델로 응답한 것. **③은 헤더가 아니라 이 본문 필드로 노출한다**(§5)|

- `reason_ref`는 같은 책이라도 턴·대화가 다르면 다른 키다. ③이 카드를 만들 때 이 키로 캐시 행에 `reason_short`·`match_basis`(+ `user_id`·`book_id`)를 미리 써 두고, ⑤가 그 행에서 재료를 꺼내 `reason_long`을 만들어 같은 행에 채운다 — BE는 `spec`을 보관하지 않아도 된다(⑤ 요청이 spec을 싣는다).
- 표지를 못 읽은 경우와 읽었지만 카탈로그에 없는 경우는 구분하지 않는다 — 화면 문구가 같다. 실패 시 `reply`는 한 문장이다 — **“서점에 책이 없거나 잘 인식되지 않았어요. 다시 촬영해보세요”**.

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|공통 — 형식·길이 위반. **`message`와 `image_ref`가 둘 다 있거나 둘 다 없어도 400**|
|401|`unauthorized`|공통 — 서비스 토큰 누락·불일치|
|422|`spec_schema_violation`|요청의 spec이 스키마를 위반. 호출자(V1: 클라이언트 / V2: BE)가 spec을 초기 spec으로 되돌린 뒤 1회 재시도|
|429|`rate_limited`|공통 — 호출 한도 초과. `Retry-After` 동반|
|500|`internal_server_error`|공통 — AI 서버 미처리 예외|
|503|`upstream_unavailable`|업스트림 LLM 한도·장애. `Retry-After` 만큼 지연 후 재시도|
|504|`generation_timeout`|생성 30초 초과. 재시도 유도|
|404|`image_not_found`|**(V2)** 이미지 턴 — `image_ref`로 원본을 찾을 수 없음(URL 만료 포함)|
|413|`payload_too_large`|**(V2)** 이미지 턴 — 이미지 10MB 초과. 재촬영·압축 안내|
|422|`image_unreadable`|**(V2)** 이미지 턴 — 첨부 이미지 디코드 불가·손상, 또는 JPG·PNG 외 형식|

---

### **④ 개인화 추천 피드 — `POST /recommendations/feed`**

> 홈 “이런 책 어때요?”와 **추천 도서 더보기**를 같은 엔드포인트가 서빙한다. 질의어 없이 취향 프로필만으로 목록을 만든다. 채점은 **규칙 신호(작가·카테고리·태그·이력·인기)와 취향 centroid 유사도의 가중합**이다. **LLM을 쓰지 않는다**.
> 
> **책 랭킹 더보기는 이 엔드포인트가 아니다.** 개인화가 없어 BE 카탈로그가 서빙한다.
> 
> 서버는 목록을 보관하지 않는다. 커서에 담긴 값으로 **이어 붙일 위치**만 정한다. 같은 순서의 재현은 약속하지 않는다 — 프로필·인기 집계가 바뀌면 현재 값으로 잇는다. **발급 이후에 생긴 조회·구매 이력은 제외 대상에서 뺀다** — 스크롤이 한 칸 밀리지 않는다.

#### **입력**

```python
// 첫 요청 (또는 정렬·필터를 바꿔 처음부터 다시 볼 때) — cursor 없음
{ "user_id": 123, "surface": "home", "sort": "match", "size": 15 }

// 무한 스크롤로 이어 붙일 때 — 직전 응답의 next_cursor를 그대로 싣는다
{ "user_id": 123, "surface": "recommend_more", "sort": "match",
  "filters": { "category": "에세이", "pub_year_from": 2020, "match_score_min": 70 },
  "size": 15, "cursor": "eyJ…(서명됨)" }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`user_id`|int|✅|사용자 PK. 비로그인 상태에서는 호출하지 않는다|
|`surface`|enum|✅|`home` · `recommend_more`(추천 도서 더보기). 호출 화면 구분|
|`sort`|enum|—|`match`(기본) · `newest` · `price_asc`. 더보기 화면의 정렬 값|
|`filters`|object|—|더보기 화면 필터 칩 값. **아래 세 가지만 받는다** — 그 외 키는 400|
|`filters.category`|string|—|카테고리명|
|`filters.pub_year_from` · `.pub_year_to`|int|—|출간연도 구간|
|`filters.match_score_min`|int|—|**매칭도 하한(0–100)**. 더보기 화면 ‘매칭도’ 칩은 **버킷 UI**(예: 전체 / 70+ / 85+)이며, FE가 버킷을 정수 하한으로 변환해 보낸다. 사용자에게 개별 도서의 `match_score` 숫자는 보이지 않는다|
|`size`|int|—|페이지 크기. 기본 15, **최대 50**. 50 초과는 400(§5)|
|`cursor`|string?|—|직전 응답의 `next_cursor`를 그대로 싣는다. 첫 요청은 생략. **30분 만료**|

#### **출력 (200)**

```python
{ "message": "feed_success",
  "data": {
    "items": [ { "book_id": 3310, "title": "아무튼, 산", "author": "장보영", "price": 9900,
                 "cover_url": "https://…/3310.jpg", "in_stock": true,
                 "match_score": 84,
                 "reason_short": "관심 카테고리의 잔잔한 산문이에요",
                 "match_basis": [ { "label": "관심 카테고리", "detail": "에세이" }, { "label": "이력", "detail": "최근 조회한 작가" } ] } ],
    "next_cursor": "eyJ…(서명됨)",
    "cold_start": false } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`items`|object[]|추천 목록. 없으면 `[]`|
|`items[].book_id`|int|커머스 도서 PK|
|`items[].title` · `.author`|string|제목 · 저자|
|`items[].price` · `.in_stock`|int · bool|판매가(원) · 재고 여부|
|`items[].cover_url`|string|표지 이미지 URL|
|`items[].match_score`|int|0–100. 도서 벡터 ↔︎ 취향 centroid 코사인 유사도 ×100 반올림. **정렬·필터용이며 화면에 숫자로 노출하지 않는다.** `cold_start: true`면 centroid가 없어 **`0`으로 채운다**(이때 `sort: match`의 2차 정렬 키는 인기순)|
|`items[].reason_short`|string|카드 노출용 한 문장. 규칙 조립, LLM 미사용. ③ `cards[].reason_short`와 같은 이름·성격|
|`items[].match_basis`|object[]|근거 항목 `{label, detail}`. 규칙 조립, LLM 미사용. **상세 화면(⑤)에는 보내지 않는다** — feed 상세는 ⑤가 프로필로 재조립한다|
|`next_cursor`|string?|다음 페이지 커서. 마지막이면 `null`. 다음 요청의 `cursor`에 그대로 싣는다|
|`cold_start`|bool|`true`면 개인화 신호를 전부 끄고 인기·신간으로만 채운 목록|

- feed 카드에는 `reason_ref`가 없다. 카드를 눌러 상세로 가면 ⑤를 `context: feed`로 호출하며 `reason_ref`는 보내지 않는다.
- `filters` 없이 후보가 0건인 경우는 없다. `filters`로 0건이면 `items: []` · `next_cursor: null`로 200을 돌려준다 — 에러가 아니며 필터를 임의로 풀지 않는다.

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|공통 — 입력 형식 위반, 허용되지 않은 `filters` 키, `size` 50 초과|
|401|`unauthorized`|공통 — 서비스 토큰 누락·불일치|
|410|`cursor_expired`|커서가 만료·해석 불가이거나 **필터·정렬·강등 모드**가 커서와 다를 때. 첫 요청부터 다시 한다|
|429|`rate_limited`|공통 — 호출 한도 초과. `Retry-After` 동반|
|500|`internal_server_error`|공통 — AI 서버 미처리 예외. **프로필 없음은 에러가 아니라 200 + `cold_start: true`**|
|200 (강등)|`feed_success` + `X-Degraded: rule-only`|pgvector 조회 장애. 의미 유사도를 빼고 규칙 신호만으로 채점한다|

---

### **⑤ 도서 추천 이유 상세 — `POST /books/{bookId}/match-reason`**

> 도서 상세(BOOK-001)의 추천 이유·매칭 근거를 만든다. **캐시 우선**이다(적중 시 p95 100ms). 진입 경로에 따라 성격이 갈리고, `context`로 구분한다.
> 
> - **`context: chat`** — “AI 추천 이유”. 챗봇 카드를 눌러 상세로 들어온 경우. 카드의 `reason_short`를 LLM으로 2–4문장(`reason_long`)으로 상세화한다. **캐시 미적중일 때만 LLM을 호출한다.** 상세 화면에 “매칭 NN%”를 표시한다.
> - **`context: feed`** — “취향 매칭”. 홈 추천(④)의 카드를 눌러 들어온 경우. **LLM을 쓰지 않고** 프로필 + 도서 메타를 ④와 같은 규칙으로 재조립한다. **매칭 퍼센트는 표시하지 않는다**(feed의 `match_score`는 화면 비노출 값이므로).
> 
> 홈 검색 결과·책 랭킹·직접 진입(딥링크·외부 유입)으로 상세에 들어오면 이 섹션 자체가 없으므로 호출하지 않는다.
> 
> V1에서 상세 이유는 **카드를 눌렀을 때 생성**한다.

#### **입력**

```python
{ "user_id": 123,
  "context": "chat",
  "reason_ref": "mr_chat_1088_123_9f2a",
  "rank": 1,
  "match_score": 87,
  "spec": { "intent": "semantic", "exact": { "title": null, "author": null, "publisher": null },
            "filters": {}, "semantic": "이별 후 위로가 되는 잔잔한 소설",
            "anchor_book": null, "exclude": [] } }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`bookId` (경로)|int|✅|대상 도서 PK. 존재하지 않으면 404 `book_not_found`|
|`user_id`|int|✅|사용자 PK. 캐시를 사용자별로 나누는 기준|
|`context`|enum|✅|`chat`(AI 추천 이유) · `feed`(취향 매칭). 아래 필드의 필수 여부·생성 방식·캐시 키를 결정한다|
|`reason_ref`|string|`chat`만 ✅ (`feed`는 무시)|③의 카드에서 받은 키. **③이 카드 생성 시 이 키로 캐시 행에 `reason_short`·`match_basis`(+ `user_id`·`book_id`)를 미리 써 둔다** — ⑤ 입력에는 이 두 값이 없고 이 행에서 꺼낸다. ⑤는 그 행을 조회해 `reason_long`이 이미 있으면 그대로 반환(`cached: true`), 없으면 행의 `reason_short`·`match_basis`와 요청 `spec`으로 `reason_long`을 만들어 같은 행에 저장(`cached: false`). 행의 `user_id`·`book_id`가 요청의 `user_id`·경로 `bookId`와 다르면 403 `reason_ref_forbidden`. `reason_long`을 만들지 못했거나(`reason_long: null`) `spec` 없이 만든 것은 저장하지 않는다. `feed`에서는 캐시 키가 `(user_id, book_id, profile_version)`이고 프로필이 바뀌면 자동 무효화된다|
|`rank`|int|—|카드에 표시된 순위(`chat` 1–3 / `feed` 목록 위치). `feed`의 목록 위치는 ④가 순서를 재현하지 않으므로 **근사값이며 표시용**이다. 그대로 돌려준다|
|`match_score`|int|`chat`만 ✅|카드에 표시된 매칭 점수(0–100)를 그대로 보낸다. 상세 화면 “매칭 NN%” 표시용. `feed`는 보내지 않으며 응답에서 `null`|
|`spec`|object|`chat`만 ✅ (`feed`는 보내지 않음)|**카드를 만든 턴**의 조건 묶음. 캐시 미적중 시 생성 재료. **조달 경로 — V1: 클라이언트가 그 카드를 받은 턴의 `spec`을 세션 기록에서 꺼내 BE에 전달하고 BE가 그대로 싣는다. V2: BE가 스레드에 저장된 해당 턴의 `spec`을 채운다.** 어느 쪽이든 그 카드의 턴 spec이어야 한다 — 최신 spec을 쓰면 옛 카드에 다른 턴의 이유가 붙어 캐시에 남는다|

#### **출력 (200)**

```python
{ "message": "reason_success",
  "data": {
    "book_id": 1088, "context": "chat", "rank": 1, "match_score": 87,
    "reason_long": "찾으시던 '이별 후 위로가 되는 잔잔한 소설'에 맞춰 골랐어요. 담담한 문장으로 이별 이후를 다루고, 300쪽 이하라 부담이 적습니다. 선호하신 에세이 취향과도 결이 닿아요.",
    "match_basis": [ { "label": "선호 카테고리", "detail": "에세이" },
                     { "label": "분량", "detail": "300쪽 이하" } ],
    "cached": true } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`book_id`|int|대상 도서 PK|
|`context`|enum|요청으로 받은 값을 그대로 돌려준다 (**항상 존재**, §5)|
|`rank`|int?|요청 값을 그대로 돌려준다. 없으면 `null`|
|`match_score`|int?|요청 값을 그대로 돌려준다. 다시 계산하지 않는다. `feed`이거나 없으면 `null`|
|`reason_long`|string?|2–4문장. `chat`은 `reason_short`의 상세화, `feed`는 취향 매칭 설명. 만들 수 없으면 `null`|
|`match_basis`|object[]|매칭 근거 항목 `{label, detail}`. 근거가 없으면 `[]`|
|`cached`|bool|`true`면 저장돼 있던 것을 반환|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|공통 — 입력 형식·길이 위반. `context: chat`인데 `reason_ref`·`spec`·`match_score`가 없을 때 포함|
|401|`unauthorized`|공통 — 서비스 토큰 누락·불일치|
|403|`reason_ref_forbidden`|(`chat`) `reason_ref`의 캐시 행이 요청 `user_id` 또는 경로 `bookId`와 다른 카드의 것일 때. 재시도하지 않고 섹션을 숨긴다|
|404|`book_not_found`|경로의 `bookId`가 카탈로그에 존재하지 않을 때|
|422|`spec_schema_violation`|(`chat`) 해당 턴의 `spec`이 스키마를 위반 — **③과 달리 초기 spec으로 되돌려 재시도하지 않고, 재시도 없이 섹션을 숨긴다**(403과 동일). `reason_ref`가 저장 키라 조건 없는 spec으로 만든 이유가 그 카드 키로 영구히 남기 때문. BE는 위반을 로그로 남긴다|
|429|`rate_limited`|공통 — 호출 한도 초과. `Retry-After` 동반|
|500|`internal_server_error`|공통 — AI 서버 미처리 예외|
|503|`upstream_unavailable`|(`context: chat` 캐시 미적중 경로에서만 LLM 호출) 업스트림 LLM 한도·장애. `Retry-After` 동반|
|504|`generation_timeout`|이유 생성이 30초를 초과. `feed`는 LLM을 쓰지 않아 사실상 `chat`에서만 발생|
|200 (강등)|`reason_success` + `X-Degraded: llm-off`|(`context: chat`) 캐시 미적중 + LLM 장애 시. LLM 상세화를 건너뛰고 **캐시 행의 `reason_short`·`match_basis`를 규칙 기반으로 재조립**한 축약 이유를 `reason_long`에 담아 응답한다. 이 응답은 `reason_ref` 키로 캐시에 **저장하지 않는다**(복구 후 정식 생성이 덮어쓸 수 있도록). `feed`는 애초에 LLM을 쓰지 않아 이 모드가 없다|

---

### **⑥ 취향 기억 추출 — `POST /preferences/extractions` (V2)**

> **야간 배치**가 그날 활동이 있었던(종료된) 대화 세션을 모아 **세션 단위로** 호출한다. 세션의 전체 턴을 LLM에 넣어 취향 사실을 뽑고, 각 사실을 임베딩해 벡터와 함께 돌려준다. 저장은 BE가 한다(취향 테이블에 한 행씩). AI 서버는 입력을 저장하지 않는다.

#### **입력**

```python
{ "user_id": 123,
  "consented": true,
  "conversation": [ { "role": "user", "text": "비 오는 날 읽을 책 추천해줘" },
                    { "role": "assistant", "text": "잔잔한 소설 위주로 골라봤어요." },
                    { "role": "user", "text": "이별 후에 위로가 될 만한 걸로" } ],
  "conversation_id": "cv_20260903_a1",
  "existing_preferences": [ { "type": "mood", "value": "잔잔한 에세이를 선호함" } ] }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`user_id`|int|✅|사용자 PK|
|`consented`|bool|✅|취향 수집 동의(안전장치). `false`면 추출하지 않고 `nothing_found: true` 반환|
|`conversation`|object[]|✅|대화 세션 하나의 전체 턴(`role`·`text`). **최대 40턴**(초과분은 서버가 최근 40턴만 사용, §5). `text` 각 **4,000자 초과는 400 `invalid_request`**|
|`conversation_id`|string|✅|이 세션 식별자. 추출 결과의 출처. 세션이 재처리되면 BE가 이 id로 이전 결과를 교체|
|`existing_preferences`|object[]|—|그 유저의 현재 취향 전체(`{type, value}`). 이미 아는 취향은 다시 뽑지 않는다|

#### **출력 (200)**

```python
{ "message": "extract_success",
  "data": {
    "extractions": [ { "type": "mood", "value": "이별 후 위로되는 잔잔한 소설을 찾음",
                       "confidence": 0.82,
                       "vector": [0.01, -0.04, "…"], "dim": 1024,
                       "source_conversation_id": "cv_20260903_a1" } ],
    "nothing_found": false } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`extractions`|object[]|추출된 취향 사실. 뽑을 것이 없으면 `[]`|
|`extractions[].type`|enum|`mood` · `topic` · `author` · `condition`|
|`extractions[].value`|string|한두 문장 요약|
|`extractions[].confidence`|float|0–1. 서버 기준값(잠정 0.5) 미만은 반환하지 않는다. **BE 임계 비교용 — 화면에 표시하지 않는다**(§5 점수 예외)|
|`extractions[].vector`|float[]|`value` 문장을 즉시 임베딩한 벡터. BE가 취향 행에 함께 저장하고, ⑦이 centroid 계산에 쓴다|
|`extractions[].dim`|int|벡터 차원(1024)|
|`extractions[].source_conversation_id`|string|요청의 `conversation_id`를 그대로. BE가 출처 기록·재처리 교체에 쓴다|
|`nothing_found`|bool|**항상 존재**(§5). `true`면 뽑을 것이 없거나 전부 이미 저장된 것, 또는 `consented: false`. `true`일 때 `extractions`는 `[]`|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|공통 — 형식·길이·범위 위반(`text` 4,000자 초과 등). **턴 40개 초과는 400이 아니라 최근 40턴만 사용**|
|401|`unauthorized`|공통 — 서비스 토큰 누락·불일치|
|413|`payload_too_large`|요청 본문이 상한을 넘을 때|
|429|`rate_limited`|공통 — 호출 한도 초과. `Retry-After` 동반|
|500|`internal_server_error`|공통 — AI 서버 미처리 예외|
|503|`upstream_unavailable`|LLM **또는 임베딩** 업스트림 한도·장애. 배치는 다음 날 밤 재처리 무방|
|504|`generation_timeout`|추출 생성이 30초를 초과. 재시도 유도|

---

### **⑦ 취향 프로필 생성·재계산 — `POST /preferences/profile`**

> 온보딩 응답과 ‘기억’ 전체로 취향 프로필(**centroid 벡터 + 태그 가중치**)을 만들어 공유 pgvector DB의 **취향 프로필 테이블(`user_profiles`)** 에 upsert한다. 이후 이 문서에서 “취향 프로필 테이블”과 `user_profiles`는 같은 것을 가리킨다. ④·③·⑤(`context: feed`)가 모두 이 프로필을 보므로 **개인화의 단일 소스**다.
> 
> **호출될 때마다 처음부터 다시 만든다.** ‘기억’을 지우면 그 몫만 골라 빼낼 수 없으므로, 남은 것만으로 새로 만든다.
> 
> **동시 호출 시 순서는 보장하지 않는다** — 서버가 `user_id` 단위로 재계산을 직렬 처리하고, 겹친 요청 중 나중에 커밋된 것이 최종본이 된다(last-writer-wins).
> 
> **응답은 200 동기다.**
> 
> 이 경로에는 LLM도 임베딩 업스트림도 없다(그래서 503·504가 없다).

#### **입력**

```python
{ "user_id": 123,
  "idempotency_key": "prof_20260904_a1b2",
  "onboarding": { "reading_times": ["밤"], "criteria": ["베스트셀러"],
                  "categories": ["에세이", "한국소설"],
                  "tags": ["힐링", "성장"], "liked_book_ids": [1088, 3310] },
  "memories": [ { "type": "author", "value": "김영하의 문장을 좋아함",
                  "vector": [0.02, -0.01, "…"], "dim": 1024 },
                { "type": "mood", "value": "이별 후 위로되는 잔잔한 소설을 찾음",
                  "vector": [0.01, -0.04, "…"], "dim": 1024 } ] }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`user_id`|int|✅|사용자 PK|
|`idempotency_key`|string|✅|이 재계산 요청의 고유 키(⑧과 같은 규약). 같은 키·같은 본문이면 새로 계산하지 않고 저장된 결과를 200으로 반환. 같은 키에 다른 본문이면 409 `idempotency_conflict`|
|`onboarding`|object|✅|온보딩 응답 전량. 호출마다 처음부터 다시 만들므로 ‘기억’ 변경으로 부르는 경우에도 온보딩 응답을 다시 실어야 한다. 건너뛴 사용자는 `{}`(빈 객체) — 키를 통째로 빼면 400|
|`onboarding.reading_times`|string[]|—|읽는 시간대(ONBOARD-001). **최대 5개**. 태그 신호로만 쓴다|
|`onboarding.criteria`|string[]|—|책 선택 기준(ONBOARD-002). **최대 3개**. 보기는 3개뿐 — `좋아하는 출판사` / `베스트셀러` / `리뷰·별점 등 대중의 평가`. 태그 신호로만 쓴다|
|`onboarding.categories`|string[]|—|관심 대분류(ONBOARD-003). **최대 3개**. ①·④의 `filters.category`와 같은 값 체계|
|`onboarding.tags`|string[]|—|세부 태그(ONBOARD-004). **최대 9개**(전체 합산). `categories`와 함께 미리 임베딩해 둔 벡터로 반영. 벡터가 없는 값은 태그 신호로만 쓰고 즉석 임베딩을 호출하지 않는다|
|`onboarding.liked_book_ids`|int[]|—|마음에 드는 책(ONBOARD-005). **0권 가능, 상한 없음**(개수로 400을 내지 않는다). 서버가 **앞 50권만** 사용. 0권이면 카테고리·태그만으로 생성|
|`memories`|object[]|—|저장된 취향 기억 전체. `{type, value, vector, dim}` — ⑥ 응답에서 `confidence`·`source_conversation_id`를 뺀 형식이며, 그 두 필드가 함께 와도 무시. 증분이 아니라 전량 재계산. **작가 취향은 온보딩이 아니라 이 경로로만 들어온다(`type: author`).** **최대 500건** — 초과분은 서버가 최근 500건만 사용(400 아님, §5)|

- `memories[].dim`이 저장 인덱스 차원(1024)과 다르면 400 `invalid_request`.

#### **출력 (200)**

```python
{ "message": "profile_success",
  "data": { "cold_start": false, "profile_version": 3 } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`cold_start`|bool|`true`면 취향 정보가 부족해 개인화를 꺼야 하는 상태|
|`profile_version`|int|**추천 순위에 영향을 주는 값(centroid·태그 가중치)이 바뀔 때만** 1씩 오른다 — 문장·요약만 바뀌는 갱신은 올리지 않는다. ④ 커서에 실려 로그·관측용으로 쓴다 — 스크롤 도중 바뀌어도 410으로 끊지 않는다(§2 ④). `user_profiles`에 쓰는 주체는 AI 서버뿐이며 BE는 직접 쓰지 않는다|

#### **처리(참고)**

```python
centroid = 가중평균( liked 책 문서벡터 ∪ memories(type:author) 작가벡터
                   ∪ 카테고리·태그 사전임베딩 벡터 ∪ memories[].vector )
태그 가중치 = 온보딩 태그 + 기억 type 집계
→ {centroid, tag_weights, cold_start} 를 취향 프로필 테이블에 upsert
```

|**취향 조각**|**벡터 출처**|**언제**|
|---|---|---|
|좋아한 책 (`liked_book_ids`)|책 적재 때 만든 문서 벡터 재사용|이미 있음|
|관심 작가 (`memories` `type: author`)|작가 대표 벡터(그 작가 책들 평균 등)|미리 만들어둠|
|관심 카테고리·태그|종류가 적어 미리 임베딩|미리 만들어둠|
|기억 문장|⑥이 추출하며 임베딩|야간 배치, 문장당 1번|
|`reading_times`·`criteria`|벡터 안 만듦 — 태그 신호로만|—|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|공통 — 입력 형식 위반, `onboarding` 키 누락, 배열 상한 초과(`reading_times` 5 · `criteria` 3 · `categories` 3 · `tags` 9), `memories[].dim` 불일치. **`liked_book_ids` 개수·`memories` 건수 초과는 400이 아니다** — 각각 앞 50권 / 최근 500건만 사용|
|401|`unauthorized`|공통 — 서비스 토큰 누락·불일치|
|409|`idempotency_conflict`|같은 `idempotency_key`에 다른 본문. 같은 키·같은 본문은 저장된 결과를 200으로 반환. 클라이언트는 재시도 중단|
|413|`payload_too_large`|요청 본문이 상한을 넘을 때|
|429|`rate_limited`|공통 — 호출 한도 초과. `Retry-After` 동반|
|500|`internal_server_error`|공통 — AI 서버 미처리 예외. LLM·임베딩 무호출 경로라 모델 전면 장애에도 정상 동작|

---

### **⑧ 쇼핑 에이전트 턴 — `POST /agent/act` (V2)**

> 대화 중 쇼핑 의도(“담아줘”, “빼줘”, “3만원 안에서 골라줘”, “재고 있어?”, “1번이랑 3번 뭐 달라”, “배송 언제?”)를 감지해 BE tool을 실행하는 한 턴. **무상태** — 대화 맥락은 요청에 실려 온다. 주문 생성·결제는 범위 밖이며 결제 화면으로의 이동만 안내한다.
> 
> 다루는 의도: 실행형(담기·수량편집·장바구니 조회·주문 요약·재고), 선택형(예산·권수·무료배송 채우기 — 후보 조합 전수 열거로 결정적 선택), 비교, 지시어 해소 + 되물음. 제외: ‘제일 취향인 거’, 선물 의도, 단건 Q&A, 취소·환불·결제수단·결제 확정·실시간 배송 추적.

#### **입력**

```python
{ "user_id": 123,
  "conversation_id": "cv_…",
  "message": "3만원 안에서 2권 골라 담아줘",
  "context_cards": [
    { "book_id": 1088, "rank": 1, "price": 13500, "match_score": 92, "in_stock": true },
    { "book_id": 4021, "rank": 2, "price": 14000, "match_score": 87, "in_stock": true },
    { "book_id": 3310, "rank": 3, "price": 12800, "match_score": 81, "in_stock": true }
  ],
  "focused_book_id": 1088,
  "user_context": { "logged_in": true, "has_default_address": true },
  "allow_tools": null,
  "idempotency_key": "idem_…" }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`user_id`|int|✅|사용자 PK. BE tool 호출 시 주체 지정|
|`conversation_id`|string|—|대화 턴 상관관계용(로그·멱등 대조). AI는 저장하지 않는다|
|`message`|string|✅|이번 턴 발화(1–200자). 로그에서는 가린다|
|`context_cards`|object[]|—|직전 턴에 제시한 추천 카드. 지시어(“1번·이거”) 해소와 선택형 후보 산정의 재료. 항목: `book_id` · `rank` · `price` · `match_score`(정수 0–100, 카드 표시값 그대로) · `in_stock`. **최대 10개** — ③ 카드가 최대 3장이라 정상값은 3 이하이며, **초과는 400 `invalid_request`**|
|`focused_book_id`|int?|—|상세 화면 등에서 지목된 도서. “이거·그 책” 해석에 쓴다|
|`user_context.logged_in`|bool|✅|미로그인 시 LOGIN-001 유도(쓰기 tool 미실행)|
|`user_context.has_default_address`|bool|✅|미설정 시 주문 요약에서 ADDRESS-001 유도|
|`allow_tools`|string[]?|—|이번 턴에 허용할 tool 이름 목록. 생략(`null`)하면 §1 tool 표 전체. §1 표에 없는 이름이 들어 있으면 400 `invalid_request`|
|`idempotency_key`|string|✅|쓰기 tool의 중복 실행 방지 키. **항상 전송하되, 읽기만 하는 턴에서는 서버가 무시한다.** 파생 규칙은 §5|

#### **출력 (200)**

```python
{ "message": "agent_success",
  "data": {
    "reply": "《달러구트 꿈 백화점》 + 《아무튼, 산》 = 26,300원. 이 둘 담을까요?",
    "tool_calls": [
      { "name": "recommendations.candidates", "arguments": { "size": 20 },
        "result": { "count": 20,
                    "candidates": [ { "book_id": 1088, "match_score": 92 },
                                    { "book_id": 3310, "match_score": 81 },
                                    { "book_id": 4021, "match_score": 87 } ] },
        "grounded": true },
      { "name": "inventory.check", "arguments": { "book_ids": [1088, 3310, 4021] },
        "result": { "1088": { "price": 13500, "in_stock": true },
                    "3310": { "price": 12800, "in_stock": true },
                    "4021": { "price": 14000, "in_stock": true } },
        "grounded": true } ],
    "resolved_reference": { "ref": "3만원·2권", "book_ids": [1088, 3310], "confidence": 0.9 },
    "selection": {
      "goal": "budget_pick",
      "constraints": { "budget_total": 30000, "count": 2, "in_stock": true },
      "chosen": [ { "book_id": 1088, "price": 13500, "match_score": 92 },
                  { "book_id": 3310, "price": 12800, "match_score": 81 } ],
      "total_price": 26300,
      "alternatives_considered": 3 },
    "buttons": [
      { "label": "담기", "action": "confirm_selection", "book_ids": [1088, 3310] },
      { "label": "다른 조합", "action": "reselect" } ] } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`reply`|string|사용자에게 보일 발화. 수치·상태·재고·합계는 `tool_calls[].result`에서만 채운다|
|`tool_calls`|object[]|실행한 tool과 결과(없으면 `[]`). `recommendations.candidates`는 AI 내부 모듈 호출도 감사 목적으로 여기 기록된다|
|`tool_calls[].name`|string|§1 tool 표의 이름 또는 `recommendations.candidates`(내부)|
|`tool_calls[].arguments`|object|tool에 넘긴 인자. BE가 권한·재고를 다시 확인한다|
|`tool_calls[].result`|object|tool 실행 결과. `recommendations.candidates`는 `{ count, candidates[] }`이고 `candidates[]` 각 항목은 `book_id` + `match_score`(④ 채점) — 가격·재고는 여기 담지 않고 `inventory.check`로 재검증한다(내부 처리 3). 나머지 tool별 result 형식은 예시이며 BE와 별도 합의로 확정한다|
|`tool_calls[].grounded`|bool|`false`면 그 tool 결과가 발화를 뒷받침하지 못함. 규칙은 아래 grounding 판정|
|`resolved_reference`|object?|지시어 해석 결과 `{ ref, book_ids, confidence }`. `confidence < 0.6`이면 `reply`가 되물음이고 `tool_calls`는 `[]`. 해소가 필요 없으면 `null`|
|`selection`|object?|**선택형**일 때만 `{ goal, constraints, chosen[], total_price, alternatives_considered }`. 선택형이 아니면 `null`|
|`buttons`|object[]|인라인 버튼(없으면 `[]`). `action` 값은 §5 “버튼 action 통합 표” 참조|

> `resolved_reference.confidence`는 0–1 되물음 판정용이며 화면에 표시하지 않는다(§5 점수 예외).

#### **grounding 판정 규칙**

1. 발화에 담긴 **수치·상태(가격·재고·수량·합계·별점)**는 반드시 `tool_calls[].result`에서만 주입한다.
2. 특정 수치를 뒷받침한 tool 결과가 없으면 → 그 tool_call의 `grounded: false`로 기록하고, **가능하면 해당 문장만 축약·제거**해 200으로 응답한다.
3. 축약해도 발화의 핵심 주장(사용자가 요청한 행동의 결과)이 근거 미확보로 남으면 → **발화 전체를 폐기하고 422 `grounding_failed`**. 클라이언트는 발화를 표시하지 않고 일반 안내로 대체한다.
4. 되물음(1단계 confidence 미달)·범위 밖 안내·BE tool 실패 흡수는 **모두 200**이다(발화로 안내, `tool_calls`에 실패 기록).

#### **출력 예시 — 유형별**

**실행형 · 담기**

```python
{ "message": "agent_success",
  "data": {
    "reply": "《달러구트 꿈 백화점》을 장바구니에 담았어요.",
    "tool_calls": [ { "name": "cart.add", "arguments": { "book_id": 1088, "qty": 1 },
                      "result": { "cart_count": 3 }, "grounded": true } ],
    "resolved_reference": { "ref": "1번", "book_ids": [1088], "confidence": 0.97 },
    "selection": null,
    "buttons": [ { "label": "장바구니 보기", "action": "navigate", "target": "CART-001" } ] } }
```

**되물음 (confidence 낮음 · tool 미실행)**

```python
{ "message": "agent_success",
  "data": {
    "reply": "어떤 책 말씀이실까요? 방금 추천한 1번 《달러구트 꿈 백화점》이 맞을까요?",
    "tool_calls": [],
    "resolved_reference": { "ref": "그 책", "book_ids": [], "confidence": 0.41 },
    "selection": null,
    "buttons": [ { "label": "네, 1번", "action": "confirm_reference", "book_id": 1088 },
                 { "label": "아니요", "action": "dismiss" } ] } }
```

**비교** (`book.detail` 읽기 tool 사용)

```python
{ "message": "agent_success",
  "data": {
    "reply": "1번은 문장이 담백해 부담이 적고, 3번은 화제작인데 호흡이 무거워요. 가격은 700원 차이(1번 13,500 / 3번 12,800), 별점은 1번 4.6 · 3번 4.4예요.",
    "tool_calls": [
      { "name": "book.detail", "arguments": { "book_id": 1088 }, "result": { "price": 13500, "rating_avg": 4.6 }, "grounded": true },
      { "name": "book.detail", "arguments": { "book_id": 3310 }, "result": { "price": 12800, "rating_avg": 4.4 }, "grounded": true } ],
    "resolved_reference": { "ref": "1번·3번", "book_ids": [1088, 3310], "confidence": 0.95 },
    "selection": null,
    "buttons": [ { "label": "1번 담기", "action": "confirm_reference", "book_id": 1088 } ] } }
```

**배송 문의 · 범위 밖 (tool 없음 · 딥링크)**

```python
{ "message": "agent_success",
  "data": {
    "reply": "주문 상태는 주문내역에서 확인하실 수 있어요.",
    "tool_calls": [],
    "resolved_reference": null,
    "selection": null,
    "buttons": [ { "label": "주문내역", "action": "navigate", "target": "ORDER-LIST-001" } ] } }
```

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|200|`agent_success`|정상. **되물음 · 범위 밖 안내 · BE tool 실패 흡수도 전부 200**(발화로 안내, `tool_calls`에 실패 기록)|
|401|`unauthorized`|공통 — 서비스 토큰 누락·무효|
|409|`idempotency_conflict`|같은 `idempotency_key`에 다른 본문. 같은 키·같은 본문은 저장된 결과를 200으로 반환. 클라이언트는 재시도 중단|
|422|`grounding_failed`|grounding 규칙 3단계 — 발화 전체 폐기. 클라이언트는 발화 미표시 + 일반 안내|
|429|`rate_limited`|공통 — 호출 한도 초과. `Retry-After` 동반|
|503|`upstream_unavailable`|업스트림(LLM) 한도·장애. `Retry-After` 만큼 지연 후 재시도|
|504|`generation_timeout`|생성 30초 초과. 재시도 유도|
|400 · 500|`invalid_request` · `internal_server_error`|공통(§5)|

#### **내부 처리 (요청 1건에 끝남)**

1. **지시어 해소** — `"N번"` → `context_cards[N-1]` · `"이거·그 책"` → `focused_book_id`. `confidence < 0.6` → 되물음 발화, tool 미실행
2. **의도 분류** — 담기 / 수량편집 / 장바구니 조회 / 주문 요약 / 재고 / 선택형 / 비교
3. **tool 루프** — 상한 3스텝, 독립 호출은 병렬. 쓰기 tool엔 파생 멱등키(`{idempotency_key}:{tool_call_index}`, §5) 전달
    - 선택형 → `recommendations.candidates`(내부) → `inventory.check`/`book.detail`로 가격·재고 재검증 → 예산·재고 필터 후 `match_score` 합이 최대인 조합 → `[담기]` 확인 버튼. `selection.chosen[].price`·`total_price`는 재검증된 값이다(`context_cards[].price`는 직전 턴 스냅샷이라 쓰지 않는다)
4. **grounding** — 위 “grounding 판정 규칙” 적용
5. `reply` + `buttons` + `resolved_reference`(+ `selection`) 조립

---

### **⑨ 서버 상태 점검 — `GET /health`**

> 배포·모니터링용 상태 점검. 요청 본문과 인증이 없으며, 응답 봉투(§5)의 유일한 예외다. **인증이 없는 대신 이 엔드포인트는 네트워크 레벨(방화벽·서비스 메시)에서 내부망으로만 노출한다** — `version`(커밋 해시)·컴포넌트 상태가 외부에 나가지 않도록.

#### **입력**

요청 본문·쿼리 파라미터 없음.

#### **출력 (200)**

```python
{ "status": "degraded",
  "version": "a1b2c3d",
  "components": { "gateway": "ok", "database": "ok", "vector_index": "ok",
                  "llm": "unavailable", "embedding": "ok" } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`status`|enum|`ok` · `degraded`(일부 장애) · `down`(503일 때만)|
|`version`|string|배포된 커밋 해시 7자|
|`components`|object|항상 온다. 각 값은 `ok` · `unavailable`|
|`components.gateway` · `.llm` · `.embedding`|enum|모델 게이트웨이 · LLM 백엔드 · 임베딩 백엔드 상태|
|`components.database` · `.vector_index`|enum|PostgreSQL · pgvector 인덱스 상태|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|503|(봉투 미적용) 본문 `{"status":"down"}`|부분 장애(`degraded` · 200)를 넘어 서비스 전체가 응답 불능일 때|

인증 예외 엔드포인트라 401은 발생하지 않으며, 요청 본문이 없어 400도 해당 없다.

---

## **3. 서비스 구조에서의 역할과 연동**

**연동 구조 설명**

북적북적은 **책을 파는 커머스**다. 회원·카탈로그·장바구니·주문·결제는 전부 백엔드가 한다. AI 서버는 그 위에 “무엇을 보여줄지”를 얹는다 — 검색 순위, 챗봇이 골라주는 3권, 홈 피드, 도서 상세의 추천 이유, 그 바탕인 취향 프로필. 재고·가격·결제에는 관여하지 않는다.

```mermaid
flowchart TB
    U[사용자] --> FE[프론트엔드]
    FE --> BE[백엔드 — 회원 · 카탈로그 · 장바구니 · 주문 · 결제]
    subgraph AI[AI 서버]
        F5["취향이 쌓인다<br/>⑦ /preferences/profile — 온보딩 · 기억 변경 시 다시 만든다<br/>(V2) ⑥ /preferences/extractions — 야간 배치로 대화에서 취향 추출"]
        F1["책을 찾는다<br/>① /search — 키워드 + 의미 유사도, LLM 없음<br/>0건이면 'AI 추천으로 가볼까요?' 배너 신호"]
        F2["말로 추천받는다<br/>③ /recommendations/chat — 조건 해석 → 후보 검색<br/>→ 카드 3장 (순위 · 매칭 점수 · 한 줄 이유)"]
        F3["홈에서 받아본다<br/>④ /recommendations/feed — 취향 순 목록, LLM 없음"]
        F4["왜 이 책인지 본다<br/>⑤ 도서 상세 추천 이유 — 한 줄 이유를 2~4문장으로"]
        AG["(V2) 대화로 장바구니를 다룬다<br/>⑧ /agent/act"]
    end
    BE -->|온보딩 완료 · 기억 변경| F5
    BE -->|검색어| F1
    BE -->|발화| F2
    BE -->|홈 진입| F3
    BE -->|추천 카드 클릭| F4
    BE -->|쇼핑 요청| AG
    F5 -. 취향 프로필 .-> F2
    F5 -. 취향 프로필 .-> F3
    F5 -. 취향 프로필 .-> F4
    F2 -. 카드의 한 줄 이유 + reason_ref .-> F4
    AG -. "tool — 담기 · 주문 요약 · 재고 · 도서 메타<br/>(V1에는 없는 유일한 역방향)" .-> COM["백엔드 · 장바구니 · 주문 · 카탈로그"]
```

**핵심 설계 원칙**

- **프론트엔드는 AI 서버를 직접 부르지 않는다.** 모든 호출이 백엔드를 거친다. 로그인 확인은 백엔드에서 끝나고, AI 서버는 백엔드가 보낸 요청인지만 확인한다.
- **검색과 홈 피드는 LLM을 쓰지 않는다.** LLM이 멈춰도 책을 찾고 담고 사는 길은 열려 있다. 같이 멈추는 것은 챗봇 추천(③)과 도서 상세의 추천 이유(⑤, `context: chat`)뿐이다 — 그마저도 ⑤는 `llm-off` 강등으로 규칙 축약 이유를 낸다.
- **취향 프로필이 개인화의 단일 소스다.** ⑦이 만들어 두면 ③·④·⑤(`context: feed`)가 같은 것을 본다. 사용자가 기억을 지우면 ⑦을 다시 불러 새로 만들고, 화면들의 추천이 함께 바뀐다.
- **AI 서버는 대화를 저장하지 않는다.** 조건과 최근 대화는 클라이언트가 들고 다니며 매 턴 보낸다. 서버가 사용자별 상태를 갖지 않아 요청이 어느 서버로 가도 같은 대화가 이어진다.
- **V1의 화살표는 백엔드 → AI 한 방향뿐이다.** 반대 방향은 V2 쇼핑 에이전트에만 생긴다. 공유 DB에도 AI 서버가 쓰는 것은 도서 임베딩·취향 프로필·추천 이유 캐시 셋뿐이다.

**화면 ↔︎ 엔드포인트 매핑**

|**화면**|**트리거**|**엔드포인트**|
|---|---|---|
|홈 검색바 → 검색 결과|검색 실행|① `/search`|
|검색 결과 0건|응답 필드|①의 `fallback`|
|홈 “이런 책 어때요?” · 추천 도서 더보기|화면 로드|④ `/recommendations/feed`|
|책 랭킹 더보기|화면 로드|— (BE 카탈로그. 개인화가 없어 AI 범위 밖)|
|AI 추천 탭 진입|새 대화 시작|— (진입할 때마다 새 대화. 상세 왕복은 진입이 아님)|
|챗봇|질의 전송|③ `/recommendations/chat`|
|챗봇 [＋] 사진 전송 (V2)|사진 전송|③ `/recommendations/chat` — `image_ref` 이미지 턴|
|도서 상세 “짧은 추천 이유” · “긴 추천 이유”|**챗봇 카드 경유**(⑤ `context: chat`) 또는 **홈 추천 카드 경유**(⑤ `context: feed`) — 홈 검색 결과·책 랭킹·직접 진입(딥링크)에는 두 섹션이 없다|짧은 것은 카드가 이미 들고 온 `reason_short`(chat = ③ `cards[].reason_short` / feed = ④ `items[].reason_short`) 그대로, 긴 것은 ⑤ `/books/{bookId}/match-reason`의 `reason_long`(chat = `reason_ref`로 호출 / feed = `context: feed`로 호출, `reason_ref` 없음)|
|야간 배치 (V2)|종료된 세션 단위로 자동|⑥ `/preferences/extractions`|
|온보딩 완료 · ‘기억’ 변경|자동|⑦ `/preferences/profile`|
|챗봇 쇼핑 요청 (V2)|의도 감지|⑧ `/agent/act`|

---

## **4. API 호출 예시와 예시 응답**

서버 구현 전이라 응답은 **명세 기준 예상 응답**이다. 구현 직후 고정 질의 셋 30개 × 3회로 실측해 실제 응답으로 교체한다.

### **예시 1: AI 검색 `POST /search`**

```python
curl -X POST <https://ai.internal.bookjeok.com/search> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -H "X-Request-Id: req_20260907_0001" \
  -d '{"query":"쓸쓸하고 담담한 위로","filters":{"category":"에세이"},"sort":"relevance","size":15}'
```

```python
{ "message": "search_success",
  "data": { "results": [ { "book_id": 1088, "title": "슬픔을 아는 사람", "author": "유진목",
                           "publisher": "문학동네", "price": 14400, "in_stock": true,
                           "cover_url": "https://…/1088.jpg" } ],
            "next_cursor": "eyJ…(서명됨)", "fallback": null } }
```

### **예시 2: 텍스트 임베딩 `POST /embeddings`**

```python
curl -X POST <https://ai.internal.bookjeok.com/embeddings> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"texts":["쓸쓸하고 담담한 위로"],"purpose":"query"}'
```

```python
{ "message": "embed_success",
  "data": { "vectors": [[0.0123, -0.0456, "…"]], "dim": 1024, "model": "bge-m3-2026q3" } }
```

### **예시 3: 대화형 도서 추천 `POST /recommendations/chat`**

```python
curl -X POST <https://ai.internal.bookjeok.com/recommendations/chat> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"user_id":123,"consented":true,"spec":{"intent":"semantic","exact":{"title":null,"author":null,"publisher":null},"filters":{},"semantic":"퇴근길에 읽을 짧은 소설","anchor_book":null,"exclude":[]},"message":"유머 있으면 좋겠어","recent_turns":[],"exclude_book_ids":[],"image_ref":null}'
```

```python
{ "message": "recommend_success",
  "data": { "reply": "퇴근길에 가볍게 읽히는 쪽으로 골라봤어요.",
            "spec": { "intent": "semantic", "exact": { "title": null, "author": null, "publisher": null },
                      "filters": { "in_stock_only": true }, "semantic": "퇴근길에 읽을 짧고 유머 있는 소설",
                      "anchor_book": null, "exclude": [] },
            "recognition": null,
            "cards": [ { "book_id": 1088, "rank": 1, "match_score": 87, "title": "…", "author": "…",
                         "price": 12420, "reason_short": "짧은 호흡에 유머가 섞인 연작이라 퇴근길 한 편씩 읽기 좋아요.",
                         "match_basis": [ { "label": "분위기", "detail": "유머" }, { "label": "분량", "detail": "짧은 호흡" } ],
                         "reason_ref": "mr_chat_1088_123_7c1b" } ],
            "followup": null,
            "buttons": [],
            "degraded": false } }
```

### **예시 4: 표지 사진 인식 (V2) — `POST /recommendations/chat` 이미지 턴**

```python
curl -X POST <https://ai.internal.bookjeok.com/recommendations/chat> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"user_id":123,"consented":true,"spec":{"intent":"semantic","exact":{"title":null,"author":null,"publisher":null},"filters":{},"semantic":null,"anchor_book":null,"exclude":[]},"recent_turns":[],"exclude_book_ids":[],"image_ref":"<https://s3>.…/up_20260903_abc?X-Amz-Signature=…"}'
```

응답 — 한 권으로 특정한 경우:

```python
{ "message": "recommend_success",
  "data": { "reply": "이 책은 《달러구트 꿈 백화점》(이미예)예요. 잠든 사이 꿈을 사고파는 상점 이야기예요. 비슷한 결의 책도 함께 골라봤어요.",
            "spec": { "intent": "semantic", "exact": { "title": null, "author": null, "publisher": null },
                      "filters": {}, "semantic": null, "anchor_book": 1088, "exclude": [] },
            "recognition": { "recognized": true, "book_id": 1088, "candidates": [] },
            "cards": [ { "book_id": 4021, "rank": 1, "match_score": 79, "title": "…", "author": "…",
                         "price": 13800, "reason_short": "같은 결의 따뜻한 판타지예요.",
                         "match_basis": [ { "label": "분위기", "detail": "따뜻함" } ],
                         "reason_ref": "mr_chat_4021_123_3d5e" } ],
            "followup": null,
            "buttons": [ { "label": "네", "action": "library_add", "book_id": 1088 },
                         { "label": "아니요", "action": "dismiss" } ],
            "degraded": false } }
```

응답 — 후보가 여럿이라 확정하지 못한 경우(`spec.anchor_book`은 갱신하지 않는다):

```python
{ "message": "recommend_success",
  "data": { "reply": "이 책이 맞을까요? 비슷한 표지가 몇 권 있어요.",
            "spec": { "intent": "semantic", "exact": { "title": null, "author": null, "publisher": null },
                      "filters": {}, "semantic": null, "anchor_book": null, "exclude": [] },
            "recognition": { "recognized": false, "book_id": null,
              "candidates": [ { "book_id": 1088, "title": "달러구트 꿈 백화점", "author": "이미예",
                                "cover_url": "https://…/1088.jpg", "confidence": 0.62 },
                              { "book_id": 4021, "title": "…", "author": "…",
                                "cover_url": "…", "confidence": 0.55 } ] },
            "cards": [], "followup": null,
            "buttons": [ { "label": "달러구트 꿈 백화점", "action": "confirm_book", "book_id": 1088 },
                         { "label": "다시 찍기", "action": "retake" } ],
            "degraded": false } }
```

### **예시 5: 개인화 추천 피드 `POST /recommendations/feed`**

```python
curl -X POST <https://ai.internal.bookjeok.com/recommendations/feed> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"user_id":123,"surface":"home","sort":"match","size":15}'
```

```python
{ "message": "feed_success",
  "data": { "items": [ { "book_id": 3310, "title": "…", "author": "…", "price": 9900,
                         "cover_url": "…", "in_stock": true, "match_score": 84,
                         "reason_short": "관심 카테고리의 잔잔한 산문이에요",
                         "match_basis": [ { "label": "관심 카테고리", "detail": "에세이" } ] } ],
            "next_cursor": "eyJ…(서명됨)", "cold_start": false } }
```

### **예시 6: 도서 추천 이유 상세 `POST /books/{bookId}/match-reason`**

첫 탭 — 캐시 미적중이라 LLM으로 생성하고 `reason_ref` 키로 저장한다(`cached: false`):

```python
curl -X POST <https://ai.internal.bookjeok.com/books/1088/match-reason> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"user_id":123,"context":"chat","reason_ref":"mr_chat_1088_123_9f2a","rank":1,"match_score":87,"spec":{"intent":"semantic","exact":{"title":null,"author":null,"publisher":null},"filters":{},"semantic":"이별 후 위로가 되는 잔잔한 소설","anchor_book":null,"exclude":[]}}'
```

```python
{ "message": "reason_success",
  "data": { "book_id": 1088, "context": "chat", "rank": 1, "match_score": 87,
            "reason_long": "이별의 감정을 직접 파고들기보다 일상의 감각으로 감싸는 산문이라, 위로가 필요한 지금의 결에 맞아요. 한 편이 짧아 부담 없이 읽힙니다.",
            "match_basis": [ { "label": "분위기", "detail": "잔잔한 위로" }, { "label": "분량", "detail": "짧은 편" } ],
            "cached": false } }
```

같은 카드를 다시 탭 — 캐시 적중, LLM 호출 없음:

```python
{ "message": "reason_success",
  "data": { "book_id": 1088, "context": "chat", "rank": 1, "match_score": 87,
            "reason_long": "이별의 감정을 직접 파고들기보다 일상의 감각으로 감싸는 산문이라, 위로가 필요한 지금의 결에 맞아요. 한 편이 짧아 부담 없이 읽힙니다.",
            "match_basis": [ { "label": "분위기", "detail": "잔잔한 위로" }, { "label": "분량", "detail": "짧은 편" } ],
            "cached": true } }
```

`context: feed` — LLM 없이 프로필로 재조립(`match_score`·`reason_ref` 미전송):

```python
curl -X POST <https://ai.internal.bookjeok.com/books/3310/match-reason> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"user_id":123,"context":"feed","rank":2}'
```

```python
{ "message": "reason_success",
  "data": { "book_id": 3310, "context": "feed", "rank": 2, "match_score": null,
            "reason_long": "관심 카테고리인 에세이에서, 최근 조회하신 작가와 결이 닿는 잔잔한 산문이에요.",
            "match_basis": [ { "label": "관심 카테고리", "detail": "에세이" }, { "label": "이력", "detail": "최근 조회한 작가" } ],
            "cached": true } }
```

### **예시 7: 취향 기억 추출 (V2) `POST /preferences/extractions`**

```python
curl -X POST <https://ai.internal.bookjeok.com/preferences/extractions> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"user_id":123,"consented":true,"conversation":[{"role":"user","text":"비 오는 날 읽을 책 추천해줘"},{"role":"assistant","text":"잔잔한 소설 위주로 골라봤어요."},{"role":"user","text":"이별 후에 위로가 될 만한 걸로"}],"conversation_id":"cv_20260903_a1","existing_preferences":[{"type":"mood","value":"잔잔한 에세이를 선호함"}]}'
```

```python
{ "message": "extract_success",
  "data": { "extractions": [ { "type": "mood", "value": "이별 후 위로되는 잔잔한 소설을 찾음",
                               "confidence": 0.86, "vector": [0.01, -0.04, "…"], "dim": 1024,
                               "source_conversation_id": "cv_20260903_a1" } ],
            "nothing_found": false } }
```

### **예시 8: 취향 프로필 생성·재계산 `POST /preferences/profile`**

온보딩 완료 — 응답만으로 프로필을 만들고 200 동기로 즉시 끝난다. 작가 취향은 `memories`(`type: author`)로만 들어온다.

```python
curl -X POST <https://ai.internal.bookjeok.com/preferences/profile> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"user_id":123,"idempotency_key":"prof_20260904_a1b2","onboarding":{"reading_times":["밤"],"criteria":["베스트셀러"],"categories":["에세이","한국소설"],"tags":["힐링","성장"],"liked_book_ids":[1088,3310]},"memories":[{"type":"author","value":"김영하의 문장을 좋아함","vector":[0.02,-0.01,"…"],"dim":1024}]}'
```

```python
{ "message": "profile_success",
  "data": { "cold_start": false, "profile_version": 1 } }
```

### **예시 9: 쇼핑 에이전트 턴 (V2) `POST /agent/act`**

```python
curl -X POST <https://ai.internal.bookjeok.com/agent/act> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"user_id":123,"conversation_id":"cv_20260904_x1","message":"이거 장바구니에 담아줘","context_cards":[{"book_id":1088,"rank":1,"price":13500,"match_score":92,"in_stock":true},{"book_id":4021,"rank":2,"price":14000,"match_score":87,"in_stock":true}],"focused_book_id":1088,"user_context":{"logged_in":true,"has_default_address":true},"allow_tools":null,"idempotency_key":"idem_a1b2c3"}'
```

```python
{ "message": "agent_success",
  "data": { "reply": "담았어요. 장바구니에서 확인해 보세요.",
            "tool_calls": [ { "name": "cart.add", "arguments": { "book_id": 1088, "qty": 1 },
                              "result": { "cart_count": 3 }, "grounded": true } ],
            "resolved_reference": { "ref": "이거", "book_ids": [1088], "confidence": 0.96 },
            "selection": null,
            "buttons": [ { "label": "장바구니 보기", "action": "navigate", "target": "CART-001" } ] } }
```

### **예시 10: 서버 상태 점검 `GET /health`**

```python
curl <https://ai.internal.bookjeok.com/health>
```

```python
{ "status": "ok", "version": "a1b2c3d",
  "components": { "gateway": "ok", "database": "ok", "vector_index": "ok",
                  "llm": "ok", "embedding": "ok" } }
```

---

## **5. 공통 규약**

|**규약**|**내용**|
|---|---|
|응답 봉투|모든 응답은 `{ "message": <상태 문자열>, "data": <payload 또는 null> }`. **`/health`만 예외**|
|필드 완결성|**문서화된 응답 필드는 응답에 항상 존재한다.** 빈 값은 `null` · `[]` · `{}`로 채운다. “이미지 턴에만”, “0건일 때만” 같은 조건부 필드도 그 외 상황에서 `null`로 존재한다 **빈 결과(0건·카드 없음·인식 실패·추출 없음)는 에러가 아니라 200이다.**|
|오류 본문|성공과 같은 봉투에 `data: null`. 사유는 `message`의 언더바 문자열|
|인증|BE→AI는 서비스 토큰(`Authorization: Bearer`), 누락·불일치는 401. `/health`는 예외이며 네트워크 레벨에서 내부망으로만 노출|
|인증 · V2 역방향 (⑧)|AI→BE tool 호출도 **같은 내부망 신뢰 경계** 안이며, 방향 전용 서비스 토큰(BE가 AI에 발급, `Authorization: Bearer`)으로 인증한다. 별도 사용자 위임 토큰은 쓰지 않는다 — **리소스 소유권 검증은 BE가 tool 실행 시 `arguments`의 `user_id`(＝`/agent/act` 요청의 `user_id`) 기준으로 자체 재확인**한다(§1 tool 표 “본인만”·“BE가 재고·권한 재검증”). blast radius는 장바구니 담기·수정·조회 수준이며 주문 생성·결제 확정은 이 시스템 밖이다|
|상관관계 ID|모든 요청에 `X-Request-Id` 헤더를 권장한다. 없으면 서버가 발급하고 응답 헤더로 되돌린다. 로그·분산 추적의 조인 키|
|상한 초과 처리|**개수 상한 초과 = 서버가 최근 N개만 사용하고 200으로 응답**(`recent_turns` 20 · ⑥ `conversation` 40 · ⑦ `liked_book_ids` 50 · ⑦ `memories` 500). **항목 길이·형식·값 범위 위반 = 400 `invalid_request`**. **`size` 상한(①④ 50) 초과 = 400**. 예외 — ⑧ `context_cards`(최대 10)는 초과 시 truncate가 아니라 400 (앞을 자르면 `"N번"` 해석이 어긋남)|
|점수 필드|**사용자에게 보이는** 점수는 `match_score`(0–100) 하나다. 0–1 중간 점수는 응답에 싣지 않는다|
|점수 필드 · 예외|화면에 표시하지 않고 BE/클라이언트가 임계 비교에만 쓰는 0–1 값: ⑥ `extractions[].confidence` · ⑧ `resolved_reference.confidence` · ③ `recognition.candidates[].confidence`|
|강등 헤더|`X-Degraded` — 200 응답에만. `keyword-only`(①) · `rule-only`(④) · `llm-off`(⑤). BE가 FE로 전달한다|
|강등 · 본문 노출|③은 강등을 헤더가 아니라 본문 `data.degraded`로 노출한다 — SSE로 응답 시 200 헤더가 이미 나간 뒤라 헤더를 추가할 수 없기 때문|
|재시도 헤더|`Retry-After` — 429·503에만|
|대화 원문|AI 서버는 저장하지 않고 요청 로그에서 가린다. V1은 세션 안에서만, V2 스레드 보관은 BE 책임|
|식별자|`book_id`·`user_id`는 커머스 정수 PK. 모든 엔드포인트에서 평면 `user_id`로 쓴다|
|이미지 입력|BE가 올리고 **Pre-signed URL**을 `image_ref`로 넘긴다. AI 서버는 이미지를 저장하지 않는다|
|멱등 키|⑦·⑧의 `idempotency_key`는 같은 이름·같은 규약. 같은 키·같은 본문 = 저장 결과 200 반환, 같은 키·다른 본문 = 409 `idempotency_conflict`. **키·결과 매핑은 최소 24h 보관**한다|
|멱등 키 · tool 파생 (⑧)|한 턴에서 쓰기 tool이 여러 번 나갈 수 있으므로(예: `cart.update` + `cart.add`), BE로 넘기는 tool별 멱등키는 **`{idempotency_key}:{tool_call_index}`** 로 파생한다(`tool_call_index` = 그 턴 `tool_calls[]`에서의 0-기반 위치). 턴 전체의 재시도 판정은 요청 본문의 `idempotency_key`로, 개별 쓰기의 중복 방지는 파생 키로 한다|
|커서 · 방식|목록 엔드포인트(①·④)는 커서 방식. 요청 `cursor` / 응답 `next_cursor`, 마지막은 `null`|
|커서 · 불투명|서버가 **HMAC로 서명한 불투명 문자열**이다. 클라이언트는 해석·생성하지 않는다. 서명 불일치·변조는 410 `cursor_expired`로 처리|
|커서 · 만료|발급 후 30분. 만료·해석 불가이거나 검색어·필터·정렬·강등 모드가 다르면 `410 cursor_expired`|
|커서 · 이어 붙이기|**④만** 발급 이후 생긴 조회·구매 이력을 제외 대상에서 뺀다|

### **버튼 action 통합 표**

③·⑧이 응답 `buttons[].action`에 쓰는 값의 전체 목록이다. 클라이언트는 이 합집합을 처리한다.

|**action**|**쓰는 곳**|**동반 필드**|**의미**|
|---|---|---|---|
|`library_add`|③ (이미지 턴)|`book_id`|나의 도서관에 담기|
|`confirm_book`|③ (이미지 턴, 인식 후보)|`book_id`|인식 후보 중 이 책으로 확정|
|`retake`|③ (이미지 턴)|—|표지 재촬영|
|`confirm_reference`|⑧|`book_id`|되물음·비교에서 지목한 책 확정|
|`confirm_selection`|⑧ (선택형)|`book_ids`|선택형 결과 조합을 장바구니에 담기|
|`reselect`|⑧ (선택형)|—|다른 조합으로 다시 고르기|
|`confirm_order`|⑧|—|주문 요약 확인 → 결제 화면으로 이동|
|`open_book`|⑧|`book_id`|도서 상세로 이동|
|`navigate`|③·⑧|`target`(화면 ID)|지정 화면으로 이동|
|`dismiss`|③·⑧|—|제안 닫기|

### **공통 에러 (모든 엔드포인트)**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|입력 형식·길이·범위 위반|
|401|`unauthorized`|서비스 토큰 누락·불일치 (`/health` 제외)|
|413|`payload_too_large`|요청 본문이 엔드포인트별 상한을 초과|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 동반|
|500|`internal_server_error`|서버 내부 오류|

### **스트리밍 전송 (SSE)**

③은 `Content-Type: text/event-stream`으로 응답할 수 있다. 이벤트는 셋뿐이다.

|**이벤트**|**`data`**|**언제**|
|---|---|---|
|`delta`|`{"text": "…"}`|`reply` 토큰 조각. 0회 이상|
|`done`|`{message, data}` 봉투 전체 — `cards`·`spec`·`buttons`·`degraded` 포함|정상 종료. **반드시 1회**|
|`error`|§5 오류 본문 그대로 (`{message, data: null}`)|실패 종료|

- **V1은 `done`만 보낸다.**
- `error` 이벤트가 따로 있는 이유는 **200 OK 헤더가 나간 뒤에는 상태 코드를 바꿀 수 없기 때문**이다. 상태 코드로 판정하던 클라이언트는 `error` 이벤트의 **`message`** 값을 같은 자리에 쓰면 된다(에러 식별자는 봉투의 `message` 필드 하나로 통일한다 — 별도 `code` 필드는 없다).
- `EventSource`는 끊기면 재연결해 LLM을 다시 부르므로, `fetch` + `ReadableStream`으로 읽는다.