책 커머스 “북적북적”의 AI 서버 API 명세다.

## **목차**

1. 엔드포인트 목록
2. 입력·출력 형식 명세
3. 서비스 구조에서의 역할과 연동
4. API 호출 예시와 예시 응답
5. 공통 규약

## 용어

| 용어                                 | 뜻                                                                           |
| ---------------------------------- | --------------------------------------------------------------------------- |
| **턴(turn)**                        | 사용자 메시지 한 번과 그에 대한 응답 한 번. 텍스트 턴 = 글, 이미지 턴 = 사진                            |
| **spec(추천 조건)**                    | 챗봇이 지금까지 파악한 추천 조건. 6개 키를 가진 객체다. 서버가 대화를 저장하지 않으므로 클라이언트가 매번 함께 보내고 돌려받는다  |
| **공통 응답 형식(envelope)**             | 모든 응답을 같은 모양으로 감싼다 — `{ message, data }`                                    |
| **커서(cursor)**                     | 목록에서 “여기까지 봤다”를 가리키는 표식. 서버가 만들어 주며 클라이언트는 내용을 해석하지 않고 그대로 되돌려 보낸다          |
| **캐시(cache)**                      | 한 번 만든 추천 이유를 저장해 두고 다시 쓰는 것. 저장된 게 있으면 그대로 반환하고, 없을 때만 새로 만든다              |
| **idempotency key(멱등 키)**          | 같은 요청이 재시도로 두 번 와도 한 번만 실행되게 하는 키                                           |
| **축소 응답(degraded)**                | 일부 기능이 죽었을 때 에러를 내지 않고 **기능을 줄여서라도 정상(200)으로 응답**하는 것. `X-Degraded` 헤더로 알린다 |
| **upstream(업스트림)**                 | AI 서버가 호출하는 외부 모델 서비스(LLM·임베딩)                                              |
| **embedding(임베딩)**                 | 텍스트를 벡터로 바꾼 것. 검색·추천의 유사도 계산 재료                                             |
| **centroid**                       | 사용자 취향을 대표하는 벡터(좋아한 책·태그·기억 벡터의 가중평균)                                       |
| **근거 검증(grounding)**               | 답변에 들어간 가격·재고 같은 숫자를 **tool 실행 결과에서만** 가져왔는지 확인하는 것. AI가 지어내지 못하게 막는 장치다    |
| **지시 표현 해석(reference resolution)** | “이거”·“1번” 같은 말이 어느 책을 가리키는지 찾아내는 것                                          |
| **Pre-signed URL**                 | 만료 시간이 있는 임시 접근 URL. 이미지 업로드에 사용                                            |
| **tool**                           | AI가 BE에 요청하는 기능 단위(장바구니 담기 등). V2 쇼핑 에이전트 전용                                |

---

## **1. 엔드포인트 목록**

**BE → AI** — 백엔드가 호출한다.

|**#**|**메서드·경로**|**기능**|**버전**|
|---|---|---|---|
|①|`POST /search`|검색어로 책을 찾는다. 키워드 검색과 의미(벡터) 검색을 합쳐 순위를 매긴다. 결과가 0건이면 “챗봇에게 물어볼까요?” 신호를 함께 준다|V1|
|②|`POST /embeddings`|글을 벡터로 바꾼다. 검색어와 도서 정보 모두 이 API를 쓴다(내부 전용)|V1|
|③|`POST /recommendations/chat`|챗봇이 대화로 책을 추천한다. 사용자 메시지를 읽어 추천 조건을 갱신하고 카드를 최대 3장 준다. **(V2)** 사진을 보내면 같은 요청에서 표지를 인식한다|V1 (이미지 턴 V2)|
|④|`POST /recommendations/feed`|취향에 맞는 책 목록을 만든다. 홈 “이런 책 어때요?” 화면이 쓴다|V1|
|⑤|`POST /books/{bookId}/match-reason`|“왜 이 책을 추천했는지”를 도서 상세용으로 길게 쓴다. 한 번 만든 이유는 저장해 두고 다시 쓴다|V1|
|⑥|`POST /preferences/extractions`|밤에 한 번, 그날 끝난 대화에서 취향을 뽑아낸다(동의한 사용자만)|V2|
|⑦|`POST /preferences/profile`|온보딩 답변과 취향 기억으로 그 사람의 취향 프로필을 만든다. 바뀔 때마다 처음부터 다시 만든다|V1|
|⑧|`POST /agent/act`|대화로 장바구니를 다룬다. “담아줘” 같은 말을 읽고 백엔드 기능(tool)을 대신 실행한다|V2|
|⑨|`GET /health`|서버가 살아 있는지, 어느 부분이 죽었는지 알려준다|공통|

**AI → BE** — 반대 방향은 엔드포인트가 아니라 **tool**이다 (V2 쇼핑 에이전트 전용).

|**tool**|**기능**|**성격**|**제약**|
|---|---|---|---|
|`cart.add`|장바구니 담기|**쓰기**|멱등 키 필수. 재고·권한은 BE가 다시 확인|
|`cart.update`|장바구니 수량 변경·삭제(수량 0 = 삭제)|**쓰기**|멱등 키 필수. 본인 장바구니만|
|`cart.view`|장바구니 목록 요약(썸네일·수량·합계)|읽기|본인만|
|`order.preview`|구매 직전 주문 요약(수량·배송지·결제수단·금액). **주문을 만들지는 않음**|읽기|본인만. [주문하기]는 결제 화면으로 이동만|
|`inventory.check`|재고 조회|읽기|—|
|`delivery.track`|배송 조회|읽기|본인 주문만|
|`book.detail`|도서 정보 조회(가격·별점·재고·소개) — 비교·담기 요청에서 수치 근거로 씀|읽기|—|

- **`recommendations.candidates`는 BE tool이 아니다.** 쇼핑 에이전트가 “예산 안에서 N권” 같은 요청에서 후보를 고를 때 쓰는 AI 서버 안의 모듈이고, 홈 피드와 같은 점수 계산을 재사용한다. `tool_calls[]`에 기록은 되지만 BE로 나가는 호출은 아니다.
- **인증** — AI→BE tool 호출은 방향 전용 서비스 토큰으로 인증하고, 누구 장바구니인지는 BE가 `user_id`로 tool마다 다시 확인한다. “본인만”·“본인 주문만”은 그 확인을 뜻한다.

---

## **2. 입력·출력 형식 명세**

### **① AI 검색 — `POST /search`**

> 키워드 검색과 의미(벡터) 검색을 각각 돌린 뒤 두 순위를 합쳐(RRF) 최종 순위를 만든다. **LLM은 쓰지 않는다.** 필터와 정렬은 사용자가 화면에서 고른 값을 그대로 적용한다.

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
|`query`|string|✅|검색어. 1–200자|
|`filters`|object|—|화면에서 사용자가 고른 필터. 검색어에서 조건을 추측하지 않고 이 값만 씀|
|`filters.category`|string|—|카테고리명|
|`filters.price_min` · `.price_max`|int|—|판매가 구간(원)|
|`filters.pub_year_from` · `.pub_year_to`|int|—|출간연도 구간|
|`filters.in_stock_only`|bool|—|품절 도서 제외|
|`sort`|enum|—|`relevance`(기본, 관련도) · `newest` · `price_asc` · `price_desc` · `popular`(24시간 판매·조회 집계)|
|`cursor`|string?|—|페이지 커서. 직전 응답의 `next_cursor`를 그대로 싣는다. 첫 턴은 생략. 30분 지나면 만료|
|`size`|int|—|한 페이지 개수. 기본 15, 최대 50|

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

**0건 응답** — “추천에게 물어보기” 배너 신호. 자동 전환하지 않고 제안만 한다.

```json
{ "message": "search_success",
  "data": {
    "results": [],
    "next_cursor": null,
    "fallback": { "message": "원하는 책을 못 찾았어요. AI 추천에게 물어볼까요?" } } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`results`|object[]|검색 결과. 없으면 `[]`|
|`results[].book_id`|int|도서 ID|
|`results[].title` · `.author` · `.publisher`|string|제목 · 저자 · 출판사|
|`results[].price`|int|판매가(원). 할인 적용 후|
|`results[].in_stock`|bool|재고 여부|
|`results[].cover_url`|string|표지 이미지 URL|
|`next_cursor`|string?|다음 페이지 커서. 마지막이면 `null`. 다음 요청의 `cursor`에 그대로 싣는다|
|`fallback`|object?|0건일 때만 값이 있고 그 외 `null`. 검색이 비었을 때 챗봇으로 안내하기 위한 신호|
|`fallback.message`|string|배너 문구. 누르면 AI 추천 챗봇으로 이동|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|형식·길이·범위 위반(`query` 1–200자, `size` 최대 50 등)|
|401|`unauthorized`|서비스 토큰 없음·불일치|
|410|`cursor_expired`|커서가 만료됐거나, 검색어·필터·정렬·축소 모드가 커서 발급 시점과 다름. 첫 페이지부터 다시 요청|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 헤더(대기 초)를 함께 보냄|
|500|`internal_server_error`|서버 내부 오류. 키워드·벡터 검색이 둘 다 안 될 때(DB 장애 등)도 500|
|200 (축소)|`search_success` + `X-Degraded: keyword-only`|벡터 검색이 안 될 때 키워드 검색만으로 200 응답. 헤더로 알림|

- `popular`(인기순)은 자체 24h 판매·조회 집계다.

---

### **② 텍스트 임베딩 — `POST /embeddings`**

> 글을 벡터로 바꾸는 창구를 하나로 모았다(내부 전용). 검색어든 도서 정보든 여기를 쓴다. 한 번에 **최대 256건**이라 책을 대량으로 넣을 때는 나눠서 호출한다.
> 
> **모델은 `bge-m3-2026q3`(dim 1024)로 고정한다.** 저장 인덱스 차원과 일치해야 하며. 교체 시 `model` 값과 `dim`이 함께 바뀌고 인덱스 재적재가 선행된다.

#### **입력**

```json
{ "texts": ["쓸쓸하고 담담한 위로"], "purpose": "query" }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`texts`|string[]|✅|임베딩할 텍스트. 1–256개, 각 8,192토큰 이하|
|`purpose`|enum|—|`query`(검색어) · `document`(도서 소개). 기본 `document`. 용도에 따라 벡터를 다르게 만들기 때문에 구분|

#### **출력 (200)**

```json
{ "message": "embed_success",
  "data": { "vectors": [[0.0123, -0.0456, "…"]], "dim": 1024, "model": "bge-m3-2026q3" } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`vectors`|float[][]|입력과 같은 순서의 벡터|
|`dim`|int|벡터 길이(1024). 저장된 인덱스와 다르면 쓰면 안 됨|
|`model`|string|만든 모델 이름(`bge-m3-2026q3`). 기록용|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|`texts` 개수·길이 한도 위반 등 형식 오류|
|401|`unauthorized`|서비스 토큰 없음·불일치|
|413|`payload_too_large`|요청 본문이 약 4MB 초과|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 헤더(대기 초)를 함께 보냄|
|500|`internal_server_error`|서버 내부 오류|
|503|`upstream_unavailable`|외부 임베딩 업스트림 장애·한도. `Retry-After` 뒤 재시도|

---

### **③ 챗봇 도서 추천 — `POST /recommendations/chat`**

> V1의 핵심 기능이다. 사용자 메시지를 읽어 추천 조건(`spec`)을 갱신하고, 그 조건으로 책을 찾는다. 추천 카드 최대 3장(매칭 점수·한 줄 이유)과 챗봇 말풍선(`reply`)을 한 번에 돌려준다.
> 
> **(V2) `image_ref`가 있으면 이미지 턴이다.** 사진은 글 없이 바로 보내므로 `message`와 배타다. 같은 엔드포인트가 표지를 인식해 `recognition`을 채우고 `spec.anchor_book`을 그 책으로 바꾼다. 별도 인식 엔드포인트는 없다.
> 
> **새 대화**: AI 추천 탭에 들어갈 때마다 시작된다. 상세를 보고 돌아오는 것은 진입이 아니다. **V1**: 대화는 클라이언트가 세션 안에서만 들고 다니고 화면을 벗어나면 버린다. **V2**: 스레드는 첫 메시지를 보낼 때 BE가 만든다.

#### **입력**

```json
{ "user_id": 123,
  "consented": true,
  "spec": { "…": "현재 추천 조건(6키 전체)" },
  "message": "너무 무겁지 않은 걸로",
  "recent_turns": [ { "role": "user", "text": "비 오는 날 읽을 책 추천해줘" } ],
  "exclude_book_ids": [4021],
  "image_ref": null }
```

|**필드**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`user_id`|int|✅|사용자 ID|
|`consented`|bool|✅|취향 수집 동의 여부. `false`면 (V2) 대화에서 취향을 뽑지 않음. V1에서는 동작에 영향 없음|
|`spec`|object|✅|spec(추천 조건 객체, 6개 키). 서버가 대화를 저장하지 않으므로 클라이언트가 직전 응답의 `spec`을 그대로 돌려보내야 대화가 이어짐(V2는 BE가 보관). 첫 턴은 초기 spec|
|`message`|string|조건부 ✅|이번 턴의 사용자 메시지. 1–200자. 텍스트 턴에는 필수, 이미지 턴(`image_ref` 있음)에는 보내지 않음|
|`recent_turns`|object[]|—|최근 대화(`role`·`text`). 서버가 대화를 기억하지 않아 매 턴 같이 보냄. 최대 20턴(초과분은 최근 20턴만 사용), `text` 각 200자 이하|
|`exclude_book_ids`|int[]|—|이 대화에서 이미 보여준 도서 ID. 같은 책이 또 나오지 않게 검색에서 제외(사용자가 뺀 `spec.exclude`와 합쳐서)|
|`image_ref`|string?|—|**(V2)** 표지 사진의 Pre-signed URL(BE가 업로드 후 발급). 1장, JPG·PNG, 10MB 이하. 있으면 이미지 턴이 됨|

**`spec` 스키마** — 서버가 이 형식을 검증한다.

```json
{ "intent": "semantic",
  "exact":    { "title": null, "author": null, "publisher": null },
  "filters":  { "category": "에세이", "price_max": 20000, "in_stock_only": true },
  "semantic": "비 오는 날 카페에서 읽을 잔잔한 책",
  "anchor_book": null,
  "exclude":  [4021] }
```

**6개 키는 요청·응답 모두 항상 존재한다.** 빈 값은 `null` · `{}` · `[]`로 채운다. 아래 **초기 spec**이 그 기본형이다.

|**키**|**타입**|**필수**|**설명**|
|---|---|---|---|
|`intent`|enum|✅|`exact`(제목·저자를 지정한 요청) · `semantic`(분위기·상황 요청)|
|`exact.title` · `.author` · `.publisher`|string?|✅|지정된 제목·저자·출판사. 없으면 `null`|
|`filters`|object|✅|검색 API와 같은 필터 키. 재고 조건은 `in_stock_only`|
|`semantic`|string?|✅|분위기·상황 설명 문장|
|`anchor_book`|int?|✅|기준 도서 ID(“이 책과 비슷한”). 이미지 턴에서 인식된 책이 들어감|
|`exclude`|int[]|✅|사용자가 직접 뺀 도서 ID|

**초기 spec** — 새 스레드의 첫 턴, 그리고 422 이후 초기화할 때 BE가 보내는 값이다.

```python
{ "intent": "semantic", "exact": { "title": null, "author": null, "publisher": null },
  "filters": {}, "semantic": null, "anchor_book": null, "exclude": [] }
```

#### **출력 (200) — 일반 추천 턴**

```python
{ "message": "recommend_success",
  "data": {
    "reply": "비 오는 날 분위기에 맞춰 골라봤어요.",
    "spec": { "…": "갱신된 추천 조건(6키 전체)" },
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

> **`buttons`·`degraded`는 V1 일반 턴에도 항상 존재한다.** 일반 턴은 보통 `buttons: []` · `degraded: false`.

#### **출력 (200) — 이미지 턴 (`image_ref` 있음) (V2)**

표지를 특정한 경우 — 소개 문장 + **비슷한 책 카드**(일반 턴과 같은 규칙) + 나의 도서관 제안 버튼.

```python
{ "message": "recommend_success",
  "data": {
    "reply": "이 책은 《달러구트 꿈 백화점》(이미예)예요. 잠든 사이 꿈을 사고파는 상점 이야기예요. 비슷한 결의 책도 함께 골라봤어요.",
    "spec": { "…": "anchor_book이 1088로 갱신된 추천 조건" },
    "recognition": { "recognized": true, "book_id": 1088, "candidates": [] },
    "cards": [ { "book_id": 4021, "rank": 1, "…": "일반 턴과 같은 카드 형식" } ],
    "followup": null,
    "buttons": [ { "label": "네", "action": "library_add", "book_id": 1088 },
                 { "label": "아니요", "action": "dismiss" } ],
    "degraded": false } }
```

**인식 후보가 여럿인 경우** — 확정하지 않고 후보를 최대 3개 제시해 사용자가 고르게 한다.

```python
{ "message": "recommend_success",
  "data": {
    "reply": "이 책이 맞을까요? 비슷한 표지가 몇 권 있어요.",
    "spec": { "…": "anchor_book은 아직 갱신하지 않은 추천 조건(null 유지)" },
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
|`reply`|string|말풍선 1–2문장(이미지 턴은 책 소개). 최대 200자. 스트리밍 시 이 필드만 흘려보냄|
|`spec`|object|업데이트된 spec(6개 키). 다음 턴 요청에 그대로 싣는다|
|`cards`|object[]|추천 카드 최대 3장, 배열 순서가 순위. 이유를 못 만든 책은 뺌. 이미지 턴은 책이 매칭된 경우(`recognized: true`)에만 채우고 그 외 `[]`|
|`cards[].book_id`|int|도서 ID|
|`cards[].rank`|int|순위 1–3(배열 순서와 같음). 화면 표기용이고 상세 이유 요청에 그대로 보냄|
|`cards[].match_score`|int|매칭 점수 0–100. 이번 요청 조건(`spec.semantic`)과의 유사도 + 취향 유사도. 홈 피드 점수와는 계산식이 다름|
|`cards[].title` · `.author`|string|제목 · 저자|
|`cards[].price`|int|판매가(원)|
|`cards[].reason_short`|string|한 줄 추천 이유(카드용). 근거 없는 내용은 넣지 않음|
|`cards[].match_basis`|object[]|근거 항목 `{label, detail}`. 카드 배지 전용. 상세 화면 근거는 상세 이유 API가 따로 만듦|
|`cards[].reason_ref`|string|카드마다 다른 키. 상세 이유를 요청할 때 그대로 보냄 — 카드를 만든 근거 그대로 긴 이유를 만들기 위해 카드마다 키를 둠|
|`followup`|string?|텍스트 턴에서 카드가 없으면 되묻는 문장, 있으면 `null`. 이미지 턴은 항상 `null`(안내는 `buttons`로)|
|`buttons`|object[]|인라인 버튼. 없으면 `[]`. `action` 값은 문서 끝 버튼 action 표에|
|`recognition`|object?|이미지 턴에만 값이 있고 그 외 `null`|
|`recognition.recognized`|bool|카탈로그의 책 한 권으로 매칭했는지|
|`recognition.book_id`|int?|매칭된 도서 ID. 못 하면 `null`. 나의 도서관 추가 여부는 BE가 이 값으로 판단|
|`recognition.candidates`|object[]|`recognized: false`일 때 후보 최대 3개, confidence 내림차순. 항목: `book_id` · `title` · `author` · `cover_url` · `confidence`(0–1, 화면에는 안 보임). 그 외 `[]`|
|`degraded`|bool|`true`면 LLM 장애로 규칙만으로(직전 조건으로 검색만) 만든 응답. 다른 API는 헤더로 알리지만 이 API는 스트리밍 때문에 본문에 넣음|

- `reason_ref`는 턴·대화마다 다른 키다. 챗봇이 카드를 만들 때 이 키로 한 줄 이유·근거를 저장해 두고, 상세 이유 API가 그 자리에 긴 이유를 채운다.
- 표지를 못 읽은 경우와 읽었지만 카탈로그에 없는 경우는 구분하지 않는다 — 화면 문구가 같다. 실패 시 `reply`는 한 문장이다 — **“서점에 책이 없거나 잘 인식되지 않았어요. 다시 촬영해보세요”**.

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|형식·길이 위반. `message`와 `image_ref`가 둘 다 있거나 둘 다 없어도 400|
|401|`unauthorized`|서비스 토큰 없음·불일치|
|422|`spec_schema_violation`|요청의 `spec`이 형식 위반. 호출자가 초기 spec으로 되돌려 1회 재시도|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 헤더(대기 초)를 함께 보냄|
|500|`internal_server_error`|서버 내부 오류|
|503|`upstream_unavailable`|업스트림 LLM 장애·한도. `Retry-After` 뒤 재시도|
|504|`generation_timeout`|생성 30초 초과. 재시도 안내|
|404|`image_not_found`|**(V2)** `image_ref`로 이미지를 못 찾음(URL 만료 포함)|
|413|`payload_too_large`|**(V2)** 이미지 10MB 초과. 재촬영·압축 안내|
|422|`image_unreadable`|**(V2)** 이미지가 깨졌거나 JPG·PNG 외 형식|

---

### **④ 개인화 추천 피드 — `POST /recommendations/feed`**

> 홈 “이런 책 어때요?”와 **추천 도서 더보기**를 이 API 하나가 담당한다. 검색어 없이 그 사람의 취향 프로필만으로 목록을 만든다. 점수는 **규칙 기반 점수(작가·카테고리·태그·이력·인기)와 취향 벡터 유사도를 가중합**해 계산한다. **LLM을 쓰지 않는다.**
> 
> **책 랭킹 더보기는 이 엔드포인트가 아니다.** 개인화가 없어 BE 카탈로그가 담당한다.
> 
> 서버는 목록을 보관하지 않는다. 커서에 담긴 값으로 **이어 붙일 위치**만 정한다. 같은 순서의 재현은 약속하지 않는다 — 프로필·인기 집계가 바뀌면 현재 값으로 잇는다. **발급 이후에 생긴 조회·구매 이력은 제외 대상에서 뺀다** — 스크롤이 한 칸 밀리지 않는다.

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
|`user_id`|int|✅|사용자 ID. 비로그인은 호출 안 함|
|`surface`|enum|✅|호출 화면 — `home` · `recommend_more`(추천 도서 더보기). 화면마다 정렬·필터 규칙이 달라 구분|
|`sort`|enum|—|`match`(기본, 매칭 순) · `newest` · `price_asc`. 더보기 화면용|
|`filters`|object|—|더보기 화면 필터 칩 값. 아래 세 종류만 허용|
|`filters.category`|string|—|카테고리명|
|`filters.pub_year_from` · `.pub_year_to`|int|—|출간연도 구간|
|`filters.match_score_min`|int|—|매칭도 하한(0–100). 화면 칩(전체 / 70+ / 85+)을 FE가 숫자로 바꿔 보냄|
|`size`|int|—|한 페이지 개수. 기본 15, 최대 50|
|`cursor`|string?|—|페이지 커서. 직전 응답의 `next_cursor` 그대로. 첫 턴은 생략. 30분 만료|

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
|`items`|object[]|추천 목록. 없으면 `[]`|
|`items[].book_id`|int|도서 ID|
|`items[].title` · `.author`|string|제목 · 저자|
|`items[].price` · `.in_stock`|int · bool|판매가(원) · 재고 여부|
|`items[].cover_url`|string|표지 이미지 URL|
|`items[].match_score`|int|매칭 점수 0–100(도서 벡터 ↔ centroid 코사인 유사도). 정렬·필터용이고 화면에는 안 보임. `cold_start: true`면 `0`|
|`items[].reason_short`|string|카드용 한 문장. 규칙 기반 생성, LLM 안 씀|
|`items[].match_basis`|object[]|근거 항목 `{label, detail}`. 규칙 기반 생성. 상세 화면에는 넘기지 않음(상세 이유 API가 재구성)|
|`next_cursor`|string?|다음 페이지 커서. 마지막이면 `null`|
|`cold_start`|bool|`true`면 취향 정보가 없어 개인화를 끄고 인기·신간으로 채운 목록|

- feed 카드에는 `reason_ref`가 없다. 카드를 눌러 상세로 가면 상세 이유 API를 `context: feed`로 호출한다.
- `filters` 없이 후보가 0건인 경우는 없다. `filters`로 0건이면 `items: []` · `next_cursor: null`로 200을 돌려준다 — 에러가 아니며 필터를 임의로 풀지 않는다.

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|형식 오류, 허용되지 않은 `filters` 키, `size` 50 초과|
|401|`unauthorized`|서비스 토큰 없음·불일치|
|410|`cursor_expired`|커서가 만료됐거나 필터·정렬·축소 모드가 발급 때와 다름. 첫 페이지부터 다시|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 헤더(대기 초)를 함께 보냄|
|500|`internal_server_error`|서버 내부 오류. 프로필이 없는 건 오류가 아니라 200 + `cold_start: true`|
|200 (축소)|`feed_success` + `X-Degraded: rule-only`|벡터 조회가 안 될 때 취향 유사도를 빼고 규칙 기반 점수만으로 200 응답|

---

### **⑤ 도서 추천 이유 상세 — `POST /books/{bookId}/match-reason`**

> 도서 상세(BOOK-001)에 보여줄 “왜 이 책인지”를 만든다. 한 번 만든 이유는 저장해 두고 다시 쓴다(저장된 게 있으면 p95 100ms). **어느 화면에서 들어왔는지에 따라 만드는 방식이 다르며, `context`로 구분한다.**
> 
> - **`context: chat`** — “AI 추천 이유”. 챗봇 카드를 눌러 들어온 경우. 카드의 한 줄 이유를 LLM으로 2–4문장으로 풀어 쓴다. **저장된 게 없을 때만 LLM을 부른다.** 상세 화면에 “매칭 NN%”를 표시한다.
> - **`context: feed`** — “취향 매칭”. 홈 추천 카드를 눌러 들어온 경우. **LLM 없이** 프로필과 도서 정보를 피드와 같은 규칙 기반 생성한다. 매칭 퍼센트는 표시하지 않는다.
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
|`bookId` (경로)|int|✅|대상 도서 ID|
|`user_id`|int|✅|사용자 ID. 이유 캐시를 사용자별로 나누는 기준|
|`context`|enum|✅|어디서 들어왔나 — `chat`(챗봇 카드) · `feed`(홈 추천 카드). 이 값에 따라 아래 필드의 필수 여부와 만드는 방식이 달라짐|
|`reason_ref`|string|`chat`만 ✅ (`feed`는 무시)|챗봇 카드에서 받은 키. 이 키로 캐시된 이유가 있으면 그대로 반환(`cached: true`), 없으면 카드의 한 줄 이유·근거와 `spec`으로 새로 만들어 저장. `feed`는 `(user_id, book_id, profile_version)`이 키|
|`rank`|int|—|카드에 표시된 순위. 그대로 돌려줌(`feed`는 표시용 근사값)|
|`match_score`|int|`chat`만 ✅|카드의 매칭 점수(0–100). 상세 화면 “매칭 NN%”에 그대로 씀. `feed`는 안 보내고 응답도 `null`|
|`spec`|object|`chat`만 ✅ (`feed`는 보내지 않음)|그 카드를 만든 턴의 spec. 저장된 게 없을 때 새로 만드는 재료. 반드시 그 카드가 나온 턴의 값이어야 함 — 최신 조건을 쓰면 옛 카드에 엉뚱한 이유가 붙음|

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
|`book_id`|int|도서 ID|
|`context`|enum|요청 값 그대로|
|`rank`|int?|요청 값 그대로. 없으면 `null`|
|`match_score`|int?|요청 값 그대로(다시 계산 안 함). `feed`거나 없으면 `null`|
|`reason_long`|string?|긴 추천 이유 2–4문장. `chat`은 한 줄 이유를 풀어 쓴 것, `feed`는 취향 매칭 설명. 못 만들면 `null`|
|`match_basis`|object[]|근거 항목 `{label, detail}`. 없으면 `[]`|
|`cached`|bool|`true`면 캐시된 이유를 반환|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|형식·길이 위반. `chat`인데 `reason_ref`·`spec`·`match_score`가 없을 때 포함|
|401|`unauthorized`|서비스 토큰 없음·불일치|
|403|`reason_ref_forbidden`|`reason_ref`가 다른 사용자·다른 책의 카드 키일 때. 재시도하지 않고 섹션을 숨김|
|404|`book_not_found`|`bookId`가 카탈로그에 없음|
|422|`spec_schema_violation`|`spec`이 형식 위반. 재시도 없이 섹션을 숨김(403과 같음)|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 헤더(대기 초)를 함께 보냄|
|500|`internal_server_error`|서버 내부 오류|
|503|`upstream_unavailable`|업스트림 LLM 장애·한도. `Retry-After` 뒤 재시도|
|504|`generation_timeout`|이유 생성 30초 초과(`chat`에서만)|
|200 (축소)|`reason_success` + `X-Degraded: llm-off`|저장된 것도 없고 LLM도 안 될 때, 카드의 한 줄 이유·근거를 규칙으로 늘린 짧은 이유를 200으로 응답. 이 응답은 저장하지 않음|

---

### **⑥ 취향 기억 추출 — `POST /preferences/extractions` (V2)**

> **야간 배치**가 그날 활동이 있었던(종료된) 대화 세션을 모아 **세션 단위로** 호출한다. 세션의 메시지 전체를 LLM에 넣어 취향 사실을 뽑고, 각 사실을 임베딩해 벡터와 함께 돌려준다. 저장은 BE가 한다(취향 테이블에 한 행씩). AI 서버는 입력을 저장하지 않는다.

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
|`user_id`|int|✅|사용자 ID|
|`consented`|bool|✅|취향 수집 동의 여부. `false`면 뽑지 않고 `nothing_found: true`|
|`conversation`|object[]|✅|대화 세션 한 개의 전체 턴(`role`·`text`). 최대 40턴(초과분은 최근 40턴만 사용), `text` 각 4,000자 이하|
|`conversation_id`|string|✅|세션 ID. 뽑은 취향의 출처로 기록하고, 세션을 다시 처리하면 이 ID로 이전 결과를 교체|
|`existing_preferences`|object[]|—|이미 저장된 취향 전체(`{type, value}`). 같은 취향을 또 뽑지 않기 위해 보냄|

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
|`extractions`|object[]|뽑은 취향 사실. 없으면 `[]`|
|`extractions[].type`|enum|`mood` · `topic` · `author` · `condition`|
|`extractions[].value`|string|한두 문장 요약|
|`extractions[].confidence`|float|confidence 0–1. 0.5 미만은 안 돌려줌. BE 판정용이고 화면에는 안 보임|
|`extractions[].vector`|float[]|`value` 문장의 벡터. BE가 함께 저장하고 프로필 계산에 씀|
|`extractions[].dim`|int|벡터 길이(1024)|
|`extractions[].source_conversation_id`|string|요청의 `conversation_id` 그대로|
|`nothing_found`|bool|`true`면 뽑을 게 없거나 전부 이미 있거나 동의 안 함. 이때 `extractions`는 `[]`|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|형식·길이 위반(`text` 4,000자 초과 등)|
|401|`unauthorized`|서비스 토큰 없음·불일치|
|413|`payload_too_large`|요청 본문이 상한 초과|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 헤더(대기 초)를 함께 보냄|
|500|`internal_server_error`|서버 내부 오류|
|503|`upstream_unavailable`|외부 LLM 또는 임베딩 업스트림 장애. 배치는 다음 날 밤 다시 돌리면 됨|
|504|`generation_timeout`|생성 30초 초과|

---

### **⑦ 취향 프로필 생성·재계산 — `POST /preferences/profile`**

> 온보딩 답변과 취향 기억 전체를 재료로 취향 프로필(**취향 벡터 + 태그 가중치**)을 만들어 `user_profiles` 테이블에 저장한다. 챗봇·홈 피드·상세 이유가 모두 이 프로필 하나를 보므로, **개인화는 여기서만 정해진다.**
> 
> **호출될 때마다 처음부터 다시 만든다.** ‘기억’을 지우면 그 몫만 골라 빼낼 수 없으므로, 남은 것만으로 새로 만든다.
> 
> **동시 호출 시 순서는 보장하지 않는다** — 서버가 `user_id` 단위로 재계산을 직렬 처리하고, 겹친 요청은 나중에 끝난 것이 최종본이 된다.
> 
> **응답은 200 동기다.**
> 
> 이 경로에는 LLM도 임베딩도 호출하지 않는다(그래서 503·504가 없다).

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
|`user_id`|int|✅|사용자 ID|
|`idempotency_key`|string|✅|이 요청의 고유 키. 같은 키·같은 본문이면 다시 계산하지 않고 저장 결과를 200으로 반환 — 응답이 유실돼 재시도해도 프로필이 두 번 바뀌지 않게|
|`onboarding`|object|✅|온보딩 응답 전체. 매번 처음부터 다시 만들기 때문에 기억만 바뀌어도 온보딩 응답을 다시 보냄. 건너뛴 사용자는 `{}`|
|`onboarding.reading_times`|string[]|—|읽는 시간대. 최대 5개|
|`onboarding.criteria`|string[]|—|책 고르는 기준. 최대 3개(보기: 좋아하는 출판사 / 베스트셀러 / 리뷰·별점)|
|`onboarding.categories`|string[]|—|관심 대분류. 최대 3개. 검색·피드 필터의 카테고리와 같은 값|
|`onboarding.tags`|string[]|—|세부 태그. 최대 9개|
|`onboarding.liked_book_ids`|int[]|—|마음에 드는 책 ID. 0권 가능, 상한 없음. 서버는 앞 50권만 씀|
|`memories`|object[]|—|저장된 취향 기억 전체 `{type, value, vector, dim}`. 매번 전체를 보내 처음부터 다시 계산. 작가 취향은 이 경로로만 들어옴(`type: author`). 최대 500건(넘으면 최근 500건만)|

- `memories[].dim`이 저장 인덱스 차원(1024)과 다르면 400 `invalid_request`.

#### **출력 (200)**

```python
{ "message": "profile_success",
  "data": { "cold_start": false, "profile_version": 3 } }
```

|**필드**|**타입**|**설명**|
|---|---|---|
|`cold_start`|bool|`true`면 취향 정보가 부족해 개인화를 끌 상태|
|`profile_version`|int|추천 순위에 영향을 주는 값이 바뀔 때만 +1. 피드의 커서에 실려 어느 프로필 기준이었는지 기록|

#### **처리(참고)**

```python
centroid = 가중평균( liked 책 문서벡터 ∪ memories(type:author) 작가벡터
                   ∪ 카테고리·태그 사전임베딩 벡터 ∪ memories[].vector )
태그 가중치 = 온보딩 태그 + 기억 type 집계
→ {centroid, tag_weights, cold_start} 를 취향 프로필 테이블에 upsert
```

|**취향 조각**|**벡터 출처**|**언제**|
|---|---|---|
|좋아한 책 (`liked_book_ids`)|책 적재 때 만든 벡터 재사용|이미 있음|
|관심 작가 (`memories` `type: author`)|작가 대표 벡터(그 작가 책들의 평균 등)|미리 만들어 둠|
|관심 카테고리·태그|종류가 적어 미리 벡터로|미리 만들어 둠|
|기억 문장|취향 추출 때 벡터로|야간 배치, 문장당 1번|
|`reading_times`·`criteria`|벡터 없음 — 태그 신호로만|—|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|형식 오류, `onboarding` 누락, 배열 상한 초과(`reading_times` 5 · `criteria` 3 · `categories` 3 · `tags` 9), `memories[].dim` 불일치|
|401|`unauthorized`|서비스 토큰 없음·불일치|
|409|`idempotency_conflict`|같은 `idempotency_key`에 다른 본문. 재시도 중단|
|413|`payload_too_large`|요청 본문이 상한 초과|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 헤더(대기 초)를 함께 보냄|
|500|`internal_server_error`|서버 내부 오류|

---

### **⑧ 쇼핑 에이전트 턴 — `POST /agent/act` (V2)**

> 대화 중에 나온 쇼핑 요청(“담아줘”, “빼줘”, “3만원 안에서 골라줘”, “재고 있어?”, “1번이랑 3번 뭐 달라”, “배송 언제?”)을 알아듣고 백엔드 기능(tool)을 대신 실행한다. **서버에 대화를 저장하지 않는다** — 대화 맥락은 요청에 담겨 온다. 주문 생성·결제는 범위 밖이며 결제 화면으로의 이동만 안내한다.
> 
> 다루는 요청: **시키는 대로 실행**(담기·수량 변경·장바구니 조회·주문 요약·재고), **조건 걸고 골라 담기**(예산·권수·무료배송 안에서 조합을 골라 줌 — 가능한 조합을 전부 따져 본다), **비교**, **“이거·1번”이 어느 책인지 찾기 + 애매하면 되묻기**. 제외: ‘제일 취향인 거’, 선물 의도, 단건 Q&A, 취소·환불·결제수단·결제 확정·실시간 배송 추적.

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
|`user_id`|int|✅|사용자 ID. BE 기능을 누구 이름으로 실행할지|
|`conversation_id`|string|—|대화 ID. 로그·중복 대조용. AI는 저장 안 함|
|`message`|string|✅|이번 턴의 사용자 메시지(1–200자)|
|`context_cards`|object[]|—|직전 턴에 보여준 추천 카드. “1번·이거” 같은 지시 표현를 풀고 후보를 고르는 재료. 항목: `book_id` · `rank` · `price` · `match_score` · `in_stock`. 최대 10개, 초과는 400|
|`focused_book_id`|int?|—|상세 화면 등에서 보고 있던 도서 ID. “이거·그 책” 해석에 씀|
|`user_context.logged_in`|bool|✅|로그인 여부. 아니면 로그인 화면으로 안내하고 쓰기 기능은 실행 안 함|
|`user_context.has_default_address`|bool|✅|기본 배송지 여부. 없으면 주문 요약에서 주소 입력으로 안내|
|`allow_tools`|string[]?|—|이번 턴에 허용할 tool 이름. `null`이면 전부 허용. 위 tool 표에 없는 이름은 400|
|`idempotency_key`|string|✅|멱등 키(idempotency key). 재시도로 같은 요청이 두 번 와도 장바구니에 두 번 담기지 않게. 읽기만 하는 턴에서는 무시|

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
|`reply`|string|사용자에게 보여줄 답변. 가격·재고·수량·합계는 tool 결과에서만 가져옴|
|`tool_calls`|object[]|실행한 tool과 결과. 없으면 `[]`. 내부 후보 추천(`recommendations.candidates`)도 기록용으로 포함|
|`tool_calls[].name`|string|tool 이름(위 표) 또는 `recommendations.candidates`|
|`tool_calls[].arguments`|object|tool에 넘긴 인자. 권한·재고는 BE가 다시 확인|
|`tool_calls[].result`|object|tool 실행 결과. 내부 후보 추천은 `{ count, candidates[]: {book_id, match_score} }`. 나머지 형식은 예시이며 BE와 합의해 확정|
|`tool_calls[].grounded`|bool|`false`면 그 결과가 답변 내용을 뒷받침하지 못함. 판정 규칙은 아래|
|`resolved_reference`|object?|“이거·1번”이 가리키는 책을 찾은 결과 `{ ref, book_ids, confidence }`. confidence(0–1, 화면 비노출) 0.6 미만이면 되물음(`tool_calls: []`). 해석할 게 없으면 `null`|
|`selection`|object?|“예산 안에서 N권”처럼 **조건 걸고 골라 담을 때만** `{ goal, constraints, chosen[], total_price, alternatives_considered }`. 아니면 `null`|
|`buttons`|object[]|인라인 버튼. 없으면 `[]`. `action` 값은 문서 끝 버튼 action 표에|

#### **grounding 규칙**

1. 답변에 담긴 **수치·상태**(가격·재고·수량·합계·별점)는 반드시 `tool_calls[].result`에서만 주입한다.
2. 특정 수치를 뒷받침한 tool 결과가 없으면 → 그 tool_call의 `grounded: false`로 기록하고, **가능하면 해당 문장만 축약·제거**해 200으로 응답한다.
3. 줄여도 답변의 핵심 주장(사용자가 요청한 행동의 결과)이 근거 미확보로 남으면 → **답변 전체를 버리고 422 `grounding_failed`**. 클라이언트는 답변을 표시하지 않고 일반 안내로 대체한다.
4. 되물음(1단계 confidence 미달)·범위 밖 안내·BE tool 실패 흡수는 **모두 200**이다(답변으로 안내, `tool_calls`에 실패 기록).

#### **출력 예시 — 유형별**

**시키는 대로 실행 · 담기**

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

**비교** (`book.detail` 읽기 tool 사용)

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
|200|`agent_success`|정상. 되물음·범위 밖 안내·BE tool 실패도 200(답변으로 안내하고 `tool_calls`에 실패 기록)|
|401|`unauthorized`|서비스 토큰 없음·불일치|
|409|`idempotency_conflict`|같은 `idempotency_key`에 다른 본문. 재시도 중단|
|422|`grounding_failed`|답변의 핵심 주장을 tool 결과로 뒷받침하지 못해 답변을 통째로 버림. 클라이언트는 일반 안내로 대체|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 헤더(대기 초)를 함께 보냄|
|503|`upstream_unavailable`|업스트림 LLM 장애·한도. `Retry-After` 뒤 재시도|
|504|`generation_timeout`|생성 30초 초과|
|400 · 500|`invalid_request` · `internal_server_error`|형식 오류 · 서버 내부 오류|

#### **내부 처리 (요청 1건에 끝남)**

1. **“이거·1번”이 어느 책인지 찾기** — `"N번"` → `context_cards[N-1]` · `"이거·그 책"` → `focused_book_id`. `confidence < 0.6` → 되묻는 답변, tool 미실행
2. **요청 분류** — 담기 / 수량 변경 / 장바구니 조회 / 주문 요약 / 재고 / 골라 담기 / 비교
3. **tool 루프** — 상한 3스텝, 독립 호출은 병렬. 쓰기 tool엔 파생 멱등 키(`{idempotency_key}:{tool_call_index}`) 전달
    - 골라 담기 → `recommendations.candidates`(내부) → `inventory.check`/`book.detail`로 가격·재고 재검증 → 예산·재고 필터 후 `match_score` 합이 최대인 조합 → `[담기]` 확인 버튼. `selection.chosen[].price`·`total_price`는 재검증된 값이다(`context_cards[].price`는 직전 턴 스냅샷이라 쓰지 않는다)
4. **grounding** — 위 “grounding 규칙” 적용
5. `reply` + `buttons` + `resolved_reference`(+ `selection`) 조립

---

### **⑨ 서버 상태 점검 — `GET /health`**

> 배포·모니터링용 상태 점검. 요청 본문과 인증이 없으며, 응답 envelope의 유일한 예외다. **인증이 없는 대신 네트워크 레벨에서 내부망에만 노출한다** — 커밋 해시·구성 요소 상태가 밖으로 나가지 않도록.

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
|`status`|enum|`ok` · `degraded`(일부 장애) · `down`(503일 때)|
|`version`|string|배포된 커밋 해시 7자|
|`components`|object|항상 있음. 각 값은 `ok` · `unavailable`|
|`components.gateway` · `.llm` · `.embedding`|enum|모델 게이트웨이 · LLM · 임베딩 백엔드 상태|
|`components.database` · `.vector_index`|enum|DB · 벡터 인덱스 상태|

#### **에러**

|**상태**|**message**|**언제**|
|---|---|---|
|503|(envelope 없이) 본문 `{"status":"down"}`|일부 장애를 넘어 서버 전체가 응답 불능일 때|

인증 예외 엔드포인트라 401은 발생하지 않으며, 요청 본문이 없어 400도 해당 없다.

---

## **3. 서비스 구조에서의 역할과 연동**

**연동 구조 설명**

북적북적은 **책을 파는 커머스**다. 회원·카탈로그·장바구니·주문·결제는 전부 백엔드가 한다. AI 서버는 그 위에 “무엇을 보여줄지”를 얹는다 — 검색 순위, 챗봇이 골라주는 3권, 홈 피드, 도서 상세의 추천 이유, 그 바탕인 취향 프로필. 재고·가격·결제에는 관여하지 않는다.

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
    BE -->|사용자 메시지| F2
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

- **프론트엔드는 AI 서버를 직접 부르지 않는다.** 모든 호출이 백엔드를 거친다. 로그인 확인은 백엔드에서 끝나고, AI 서버는 백엔드가 보낸 요청인지만 확인한다.
- **검색과 홈 피드는 LLM을 쓰지 않는다.** LLM이 멈춰도 책을 찾고 담고 사는 길은 열려 있다. 같이 멈추는 것은 챗봇 추천과 도서 상세의 추천 이유뿐이고, 상세 이유는 그때도 규칙으로 만든 짧은 이유를 낸다.
- **취향 프로필이 개인화의 단일 소스다.** 프로필 API가 만들어 두면 챗봇·피드·상세 이유가 같은 것을 본다. 사용자가 기억을 지우면 프로필을 다시 만들고, 화면들의 추천이 함께 바뀐다.
- **AI 서버는 대화를 저장하지 않는다.** 조건과 최근 대화는 클라이언트가 들고 다니며 요청마다 보낸다. 서버가 사용자별 상태를 갖지 않아 요청이 어느 서버로 가도 같은 대화가 이어진다.
- **V1의 화살표는 백엔드 → AI 한 방향뿐이다.** 반대 방향은 V2 쇼핑 에이전트에만 생긴다. 공유 DB에도 AI 서버가 쓰는 것은 도서 임베딩·취향 프로필·추천 이유 캐시 셋뿐이다.

**화면 ↔︎ 엔드포인트 매핑**

|**화면**|**트리거**|**엔드포인트**|
|---|---|---|
|홈 검색바 → 검색 결과|검색 실행|`/search`|
|검색 결과 0건|응답 필드|`/search`의 `fallback`|
|홈 “이런 책 어때요?” · 추천 도서 더보기|화면 로드|`/recommendations/feed`|
|책 랭킹 더보기|화면 로드|— (BE 카탈로그. 개인화가 없어 AI 범위 밖)|
|AI 추천 탭 진입|새 대화 시작|— (진입할 때마다 새 대화. 상세를 봤다가 돌아오는 것은 진입이 아님)|
|챗봇|메시지 전송|`/recommendations/chat`|
|챗봇 [＋] 사진 전송 (V2)|사진 전송|`/recommendations/chat` — `image_ref` 이미지 턴|
|도서 상세 “짧은 추천 이유” · “긴 추천 이유”|챗봇 카드 또는 홈 추천 카드로 들어왔을 때. 검색·랭킹·직접 진입에는 없음|짧은 이유 = 카드의 `reason_short`, 긴 이유 = `/books/{bookId}/match-reason`의 `reason_long`|
|야간 배치 (V2)|끝난 세션 단위로 자동|`/preferences/extractions`|
|온보딩 완료 · ‘기억’ 변경|자동|`/preferences/profile`|
|챗봇 쇼핑 요청 (V2)|쇼핑 의도 감지|`/agent/act`|

---

## **4. API 호출 예시와 예시 응답**

서버 구현 전이라 응답은 **명세 기준 예상 응답**이다. 구현 직후 고정 질문 30개 × 3회로 실측해 실제 응답으로 교체한다.

### **예시 1: AI 검색 `POST /search`**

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

### **예시 2: 텍스트 임베딩 `POST /embeddings`**

```python
curl -X POST <https://ai.internal.bookjeok.com/embeddings> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"texts":["쓸쓸하고 담담한 위로"],"purpose":"query"}'
```

```python
{ "message": "embed_success",
  "data": { "vectors": [[0.0123, -0.0456, "…"]], "dim": 1024, "model": "bge-m3-2026q3" } }
```

### **예시 3: 챗봇 도서 추천 `POST /recommendations/chat`**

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

### **예시 4: 표지 사진 인식 (V2) — `POST /recommendations/chat` 이미지 턴**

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

응답 — 후보가 여럿이라 확정하지 못한 경우(`spec.anchor_book`은 업데이트하지 않는다):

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

### **예시 5: 개인화 추천 피드 `POST /recommendations/feed`**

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

### **예시 6: 도서 추천 이유 상세 `POST /books/{bookId}/match-reason`**

첫 탭 — 저장된 게 없어 LLM으로 만들고 `reason_ref` 키로 저장한다(`cached: false`):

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

같은 카드를 다시 탭 — 저장된 것을 그대로 반환, LLM 호출 없음:

```python
{ "message": "reason_success",
  "data": { "book_id": 1088, "context": "chat", "rank": 1, "match_score": 87,
            "reason_long": "이별의 감정을 직접 파고들기보다 일상의 감각으로 감싸는 산문이라, 위로가 필요한 지금의 결에 맞아요. 한 편이 짧아 부담 없이 읽힙니다.",
            "match_basis": [ { "label": "분위기", "detail": "잔잔한 위로" }, { "label": "분량", "detail": "짧은 편" } ],
            "cached": true } }
```

`context: feed` — LLM 없이 프로필로 재구성(`match_score`·`reason_ref` 미전송):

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

### **예시 7: 취향 기억 추출 (V2) `POST /preferences/extractions`**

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

### **예시 8: 취향 프로필 생성·재계산 `POST /preferences/profile`**

온보딩 완료 — 응답만으로 프로필을 만들고 200 동기로 즉시 끝난다. 작가 취향은 `memories`(`type: author`)로만 들어온다.

```python
curl -X POST <https://ai.internal.bookjeok.com/preferences/profile> \
  -H "Authorization: Bearer$SERVICE_TOKEN" -H "Content-Type: application/json" \
  -d '{"user_id":123,"idempotency_key":"prof_20260904_a1b2","onboarding":{"reading_times":["밤"],"criteria":["베스트셀러"],"categories":["에세이","한국소설"],"tags":["힐링","성장"],"liked_book_ids":[1088,3310]},"memories":[{"type":"author","value":"김영하의 문장을 좋아함","vector":[0.02,-0.01,"…"],"dim":1024}]}'
```

```python
{ "message": "profile_success",
  "data": { "cold_start": false, "profile_version": 1 } }
```

### **예시 9: 쇼핑 에이전트 턴 (V2) `POST /agent/act`**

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

### **예시 10: 서버 상태 점검 `GET /health`**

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
|응답 envelope|모든 응답은 `{ "message": <상태 문자열>, "data": <내용 또는 null> }`. `/health`만 예외|
|필드 완결성|문서에 적힌 응답 필드는 항상 존재. 빈 값은 `null` · `[]` · `{}`. 조건부 필드도 해당 없을 땐 `null`. 빈 결과(0건·카드 없음·인식 실패·추출 없음)는 오류가 아니라 200|
|오류 본문|성공과 같은 envelope에 `data: null`. 사유는 `message`의 문자열|
|인증|BE→AI는 서비스 토큰(`Authorization: Bearer`). 없거나 틀리면 401. `/health`는 예외이며 내부망에서만 접근|
|인증 · V2 역방향|AI→BE tool 호출도 같은 내부망 안이며 방향 전용 서비스 토큰(BE가 AI에 발급)으로 인증. 사용자 위임 토큰은 따로 쓰지 않음 — 누구 장바구니인지는 BE가 tool 인자의 `user_id`로 다시 확인. 영향 범위가 장바구니 담기·수정·조회 수준이고 주문·결제는 이 시스템 밖이라 이 정도로 둠|
|상관관계 ID|모든 요청에 `X-Request-Id` 헤더 권장. 없으면 서버가 만들어 응답 헤더로 돌려줌. 로그를 이어 붙이는 키|
|상한 초과 처리|개수 상한 초과는 최근 N개만 쓰고 200(`recent_turns` 20 · `conversation` 40 · `liked_book_ids` 50 · `memories` 500). 항목 길이·형식·값 범위 위반과 `size` 50 초과는 400. 예외 — `context_cards`(최대 10)는 초과 시 400(앞을 자르면 “N번” 해석이 어긋남)|
|점수 필드|사용자에게 보이는 점수는 `match_score`(0–100)뿐|
|점수 필드 · 예외|화면에 안 보이고 BE·클라이언트 판정에만 쓰는 0–1 값: 취향 추출 `confidence` · 지시 표현 해석 `confidence` · 표지 후보 `confidence`|
|축소 알림 헤더|`X-Degraded` — 축소 응답일 때만 붙는다. `keyword-only`(검색) · `rule-only`(피드) · `llm-off`(상세 이유). BE가 FE로 전달|
|축소 알림 · 본문|챗봇 추천은 헤더 대신 본문 `data.degraded`로 알림 — 스트리밍이면 200 헤더가 먼저 나가 헤더를 못 붙이기 때문|
|재시도 헤더|`Retry-After` — 429·503에만|
|대화 원문|AI 서버는 저장하지 않고 로그에서도 가림. V1은 세션 안에서만, V2 스레드 보관은 BE 몫|
|식별자|`book_id`·`user_id`는 커머스의 정수 ID|
|이미지 입력|BE가 올리고 Pre-signed URL을 `image_ref`로 넘김. AI 서버는 이미지를 저장하지 않음|
|멱등 키(idempotency key)|`/preferences/profile`·`/agent/act`의 `idempotency_key`는 같은 규약. 같은 키·같은 본문 = 저장 결과 200, 같은 키·다른 본문 = 409. 키·결과 매핑은 최소 24시간 보관|
|멱등 키 · tool 파생|한 턴에 쓰기 tool이 여러 번 나갈 수 있어, BE로 넘기는 tool별 키는 `{idempotency_key}:{tool_call_index}`(그 턴에서의 순번, 0부터). 턴 전체 재시도는 본문 키로, 개별 쓰기 중복은 파생 키로 막음|
|커서 · 방식|목록 API(검색·피드)는 커서 방식. 요청 `cursor` / 응답 `next_cursor`, 마지막은 `null`|
|커서 · 불투명|서버가 서명한 문자열이라 클라이언트는 해석·생성하지 않음. 위조·변조는 410|
|커서 · 만료|발급 후 30분. 만료됐거나 검색어·필터·정렬·축소 모드가 다르면 410|
|커서 · 이어 붙이기|피드만, 커서 발급 이후 생긴 조회·구매 이력은 제외 대상에서 뺌(스크롤이 밀리지 않게)|

### **버튼 action 통합 표**

챗봇·쇼핑 에이전트가 응답 `buttons[].action`에 쓰는 값의 전체 목록이다. 클라이언트는 이 합집합을 처리한다.

|**action**|**쓰는 곳**|**동반 필드**|**의미**|
|---|---|---|---|
|`library_add`|챗봇 (이미지 턴)|`book_id`|나의 도서관에 담기|
|`confirm_book`|챗봇 (이미지 턴, 인식 후보)|`book_id`|인식 후보 중 이 책으로 확정|
|`retake`|챗봇 (이미지 턴)|—|표지 재촬영|
|`confirm_reference`|쇼핑 에이전트|`book_id`|되물음·비교에서 지목한 책 확정|
|`confirm_selection`|쇼핑 에이전트 (골라 담기)|`book_ids`|고른 조합을 장바구니에 담기|
|`reselect`|쇼핑 에이전트 (골라 담기)|—|다른 조합으로 다시 고르기|
|`confirm_order`|쇼핑 에이전트|—|주문 요약 확인 → 결제 화면으로 이동|
|`open_book`|쇼핑 에이전트|`book_id`|도서 상세로 이동|
|`navigate`|챗봇·쇼핑 에이전트|`target`(화면 ID)|지정 화면으로 이동|
|`dismiss`|챗봇·쇼핑 에이전트|—|제안 닫기|

### **공통 에러 (모든 엔드포인트)**

|**상태**|**message**|**언제**|
|---|---|---|
|400|`invalid_request`|입력 형식·길이·범위 위반|
|401|`unauthorized`|서비스 토큰 없음·불일치(`/health` 제외)|
|413|`payload_too_large`|요청 본문이 엔드포인트별 상한을 초과|
|429|`rate_limited`|호출 한도 초과. `Retry-After` 헤더(대기 초)를 함께 보냄|
|500|`internal_server_error`|서버 내부 오류|

### **스트리밍 전송 (SSE)**

챗봇 추천은 `Content-Type: text/event-stream`으로 응답할 수 있다. 이벤트는 셋뿐이다.

|**이벤트**|**`data`**|**언제**|
|---|---|---|
|`delta`|`{"text": "…"}`|`reply`의 글자 조각. 0회 이상|
|`done`|`{message, data}` envelope 전체 — `cards`·`spec`·`buttons`·`degraded` 포함|정상 종료. 반드시 1회|
|`error`|오류 envelope 그대로 (`{message, data: null}`)|실패 종료|

- **V1은 `done`만 보낸다.**
- `error` 이벤트가 따로 있는 이유는 **200 OK 헤더가 나간 뒤에는 상태 코드를 바꿀 수 없기 때문**이다. 상태 코드로 판정하던 클라이언트는 `error` 이벤트의 **`message`** 값을 같은 자리에 쓰면 된다(에러 식별자는 응답 envelope의 `message` 필드 하나로 통일한다 — 별도 `code` 필드는 없다).
- `EventSource`는 끊기면 재연결해 LLM을 다시 부르므로, `fetch` + `ReadableStream`으로 읽는다.