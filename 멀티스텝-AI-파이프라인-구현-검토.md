<html>
<body>
<!--StartFragment--><hr>
<h2>파이프라인 전체 지도</h2>
<pre><code class="language-mermaid">flowchart TB
    EMB[&quot;② /embeddings — bge-m3-2026q3 (dim 1024)&lt;br/&gt;모든 벡터의 단일 좌표계&quot;]
    V[(&quot;커머스 복제 테이블 · AI Postgres 안&lt;br/&gt;v_books · v_user_purchases · v_user_library&lt;br/&gt;v_user_reviews · v_book_popularity&lt;br/&gt;(원본은 BE MySQL · 단방향 복제 · 역방향 없음)&quot;)]

    subgraph UP[&quot;상류 — 취향 형성 (파이프라인 D)&quot;]
        P5[&quot;⑤ /preferences/extractions (V2)&lt;br/&gt;야간배치: 대화→취향사실 LLM추출→임베딩&quot;]
        P6[&quot;⑥ /preferences/profile (V1)&lt;br/&gt;온보딩·기억변경 트리거&lt;br/&gt;벡터 가중평균 집계 (LLM·임베딩 재호출 없음)&quot;]
        P5 -.-&gt;|memories with vector| P6
        P6 --&gt; PROF[(&quot;user_profiles&lt;br/&gt;centroid + tag_weights + computed_at&lt;br/&gt;개인화 단일 소스&quot;)]
    end

    subgraph LLMFREE[&quot;LLM 비의존 (LLM 장애에도 동작)&quot;]
        P1[&quot;① /search (V1)&lt;br/&gt;BM25/pg_trgm + 벡터 + RRF + 규칙&lt;br/&gt;0건 → fallback 배너&quot;]
        P4[&quot;④ /recommendations/feed (V1)&lt;br/&gt;규칙신호 + centroid 유사도 가중합&lt;br/&gt;목록 비저장, 커서만&quot;]
    end

    subgraph LLMDEP[&quot;LLM 의존&quot;]
        P3[&quot;③ /recommendations/chat&lt;br/&gt;V1 텍스트 / V2 이미지&lt;br/&gt;LLM = spec 델타 + 10 후보 중 3권 선택 + 이유 2종(short+long)&lt;br/&gt;후보 풀·점수는 결정론 / 최종 3권·순위는 LLM&quot;]
        P7[&quot;⑦ /agent/act (V2)&lt;br/&gt;지시어해소 → 의도분류 → tool루프(≤3) → grounding&quot;]
    end

    EMB --&gt;|&quot;쿼리·문서·취향사실 임베딩&quot;| P1
    EMB --&gt; P3
    EMB --&gt; P5
    V -.-&gt;|인기| P1
    V -.-&gt;|이력·인기| P3
    V -.-&gt;|이력·인기| P4
    V -.-&gt;|이력| P6
    PROF -.-&gt;|centroid| P3
    PROF -.-&gt;|centroid| P4
    P6 -.-&gt;|&quot;computed_at 이후 이력은 채점 시 복제 테이블에서 읽어 가산&quot;| P3
    P6 -.-&gt;|&quot;computed_at 이후 이력은 채점 시 복제 테이블에서 읽어 가산&quot;| P4
    P1 -.-&gt;|&quot;0건 배너 → 사용자 클릭&quot;| P3
    P3 --&gt;|&quot;cards + reason_long&quot;| DET[&quot;도서 상세 페이지&lt;br/&gt;BE가 보관한 긴 이유 그대로 표시&lt;br/&gt;(AI 재호출 없음)&quot;]
    P3 -.-&gt;|context_cards| P7
    P7 --&gt;|&quot;cart/order/inventory tool&quot;| BE[&quot;BE 커머스&lt;br/&gt;(V1엔 없는 유일한 역방향 호출.&lt;br/&gt;DB 복제는 BE→AI 단방향뿐)&quot;]
</code></pre>
<p><img src="attachment:b4f833f0-c9b6-45c4-a863-bd9ed1bdde83:image.png" alt="image.png"></p>
<hr>
<h2>파이프라인 A — 검색 (<code>POST /search</code>, V1, LLM 없음)</h2>
<pre><code class="language-mermaid">flowchart LR
    A[질의 + 화면 필터·정렬] --&gt; B[BM25/pg_trgm 키워드 검색]
    A --&gt; C[&quot;② /embeddings 호출&lt;br/&gt;bge-m3-2026q3, purpose:query&quot;]
    C --&gt; D[pgvector ANN 검색]
    B --&gt; E[RRF 결합]
    D --&gt; E
    E --&gt; F[&quot;규칙 스코어링&lt;br/&gt;sort=popular면 v_book_popularity 반영&quot;]
    F --&gt; G{0건?}
    G -- Yes --&gt; H[&quot;results: [], fallback 배너 신호&lt;br/&gt;'AI 추천에게 물어볼까요?'&quot;]
    G -- No --&gt; I[Top-K + next_cursor]
</code></pre>
<ul>
<li><strong>LLM을 쓰지 않는다.</strong></li>
<li><strong>개인화하지 않는다.</strong></li>
<li><strong>0건은 에러가 아니라 200 + 배너 신호</strong>다.</li>
<li><strong>강등</strong>
<ul>
<li>벡터 검색 불가(임베딩 업스트림 장애·벡터 인덱스 이상·초기 적재 중) 시 <code>X-Degraded: keyword-only</code>로 키워드 결과만 200.</li>
<li>키워드·벡터가 둘 다 안 되면(AI Postgres 장애 등) 500. <strong>BE MySQL 장애는 500이 아니다</strong> — 낡은 복제본으로 계속 응답.</li>
</ul>
</li>
<li><strong><code>v_book_popularity</code>에 행이 없으면</strong> 인기 항을 0으로 두고 200.
<ul>
<li>복제 지연·행 부재는 <code>X-Degraded</code>를 붙이지 않는다.</li>
<li>AI Postgres 자체가 응답 불능이면 전면 500.</li>
</ul>
</li>
</ul>
<hr>
<h2>파이프라인 B — 대화형 추천 (<code>POST /recommendations/chat</code>,</h2>
<p>V1 텍스트 턴 / V2 이미지 턴)</p>
<pre><code class="language-mermaid">flowchart TD
    A[발화 + 이전 spec + exclude_book_ids] --&gt; S[&quot;요청 spec 6키 스키마 검증 (LLM 호출 전)&lt;br/&gt;위반 시 422 spec_schema_violation&lt;br/&gt;→ 호출자가 초기 spec으로 1회 재시도&quot;]
    S --&gt; B[&quot;LLM 호출 1: spec 델타 추출&lt;br/&gt;6키 고정 스키마&quot;]
    B --&gt; C[서버가 기존 spec에 델타 병합]
    C --&gt; D[&quot;하이브리드 후보 10권&lt;br/&gt;(①과 같은 BM25+벡터+RRF 재사용,&lt;br/&gt;spec.semantic/filters 적용)&quot;]
    D --&gt; E[&quot;결합 스코어링&lt;br/&gt;질의 유사도 + 취향 유사도&lt;br/&gt;(centroid + computed_at 이후 이력 가산)&quot;]
    E --&gt; F[&quot;후보에서 제외:&lt;br/&gt;구매한 책 · 별점 1~2 책 · exclude&quot;]
    F --&gt; G{후보 있음?}
    G -- Yes --&gt; H[&quot;LLM 호출 2 (1회):&lt;br/&gt;10 후보 중 3권 선택 + 그 3권에&lt;br/&gt;reason_short + reason_long + match_basis&quot;]
    H --&gt; I[&quot;고른 순서 = rank · match_score는 후보 점수 그대로(rank 순 ≠ 내림차순)&lt;br/&gt;reason_short 못 만든 카드는 뺌 (3장 미만 가능)&lt;br/&gt;reason_long만 비면 카드 남기고 reason_long:null&quot;]
    I --&gt; J[&quot;응답: cards + reply + followup:null&lt;br/&gt;+ buttons:[] + degraded:false&quot;]
    G -- No/여전히 모호 --&gt; K[&quot;cards:[], followup에 되묻는 문장&quot;]
</code></pre>
<pre><code class="language-mermaid">flowchart LR
    A2[&quot;(V2) image_ref 도착&lt;br/&gt;BE presigned URL&quot;] --&gt; B2[표지 인식]
    B2 --&gt; C2{단일 확실 매칭?}
    C2 -- Yes --&gt; D2[&quot;recognition.recognized:true + book_id&lt;br/&gt;spec.anchor_book을 그 book_id로 갱신&lt;br/&gt;유사 도서 카드 + library_add 버튼&quot;]
    C2 -- 여럿 --&gt; E2[&quot;recognition.candidates[] 최대3 (confidence 내림차순)&lt;br/&gt;spec.anchor_book은 아직 null 유지&lt;br/&gt;confirm_book/retake 버튼&quot;]
    C2 -- 실패 --&gt; F2[&quot;candidates:[] + 안내 reply (200)&quot;]
    D2 --&gt; G2[&quot;cards는 recognized:true일 때만 채움&quot;]
    E2 --&gt; G2
</code></pre>
<p>핵심 설계 포인트:</p>
<ol>
<li><strong>LLM이 두 번, 목적이 다르게 들어간다.</strong>
<ol>
<li>(1) 발화 해석(spec 델타 추출), (2) 결정론적 스코어링이 만든 <strong>후보 10권 중 3권을 고르고</strong> 그 3권에 <strong>이유 2종을 한 호출로</strong> 생성(<code>reason_short</code> + <code>reason_long</code> + <code>match_basis</code>).</li>
<li>후보 풀(10권)과 각 후보의 <code>match_score</code>, 제외 규칙은 하이브리드 검색 + 유사도 결합 스코어링이 결정론적으로 만든다</li>
<li>LLM은 그 위에서 최종 3권과 순위만 정하고(고른 순서 = <code>rank</code>, 그래서 <code>match_score</code>는 rank 순으로 내림차순이 아닐 수 있다), 그 3권에 자연어 설명을 붙인다.</li>
<li>LLM이 후보를 새로 검색하거나 점수를 다시 매기지 않으므로 근거 없는 추천을 지어낼 여지를 좁힌다.</li>
</ol>
</li>
</ol>
<ul>
<li>
<p><strong><code>reason_long</code>이 여기서 마지막으로 생성된다.</strong></p>
<ol>
<li><code>reason_short</code>와 같은 호출·같은 <code>match_basis</code>에서 나오므로 카드와 상세가 어긋날 수 없고 상세 진입에 LLM 지연이 없으며, 취향 기억을 지웠을 때 옛 취향이 담긴 이유 문장이 AI 서버에 남는 문제가 사라진다.</li>
</ol>
</li>
<li>
<p><strong>긴 이유의 보관은 BE 몫이다.</strong></p>
<ol>
<li>BE가 카드와 함께 <code>reason_long</code>을 받아 두었다가 상세 페이지에서 그대로 쓴다. 같은 책을 다시 열어도 AI를 부르지 않는다. <code>reason_long</code>이 <code>null</code>이면 BE는 상세의 이유 영역을 숨긴다.</li>
</ol>
</li>
<li>
<p><strong>되묻기는 별도 분기가 아니라 이 파이프라인의 기본 출력 형태다.</strong></p>
<ol>
<li>카드를 못 만들면 <code>cards:[]</code> + <code>followup</code>에 되묻는 문장. 새 엔드포인트나 판별자가 없다. 다음 턴에 또 spec 델타를 받아 자연스럽게 다턴 대화가 된다.</li>
</ol>
</li>
<li>
<p><strong>이미지 턴(V2)은 서브플로우이지 별도 엔드포인트가 아니다.</strong></p>
<ol>
<li>단일 매칭이면 AI가 <code>spec.anchor_book</code>을 채우지만, 후보가 여럿이면 채우지 않고 사용자가 고르게 한다(&quot;확정은 사람이 한다&quot;). 표지를 못 읽은 경우와 읽었으나 카탈로그에 없는 경우를 구분하지 않고 같은 안내 reply를 준다.</li>
</ol>
</li>
<li>
<p><strong>이력·인기는 요청에 없다.</strong></p>
<ol>
<li>서버가 <code>user_id</code>로 <code>v_user_purchases</code>·<code>v_user_library</code>·<code>v_user_reviews</code>를, <code>book_id</code>로 <code>v_book_popularity</code>를 복제 테이블에서 직접 읽는다. 프로필 <code>computed_at</code>(= 반영한 이력 행들의 최대 시각) 이후 이력은 이 채점 스텝에서 복제 테이블을 읽어 같은 가중치 표로 더한다. 단 복제 지연(이력 3종 허용 5분) 동안은 방금 산 책이 아직 사본에 없어 카드에 잠깐 다시 뜰 수 있다 — 명세가 수용한 유일한 체감 지연이다.</li>
</ol>
</li>
<li>
<p><strong>LLM 장애 강등</strong>: 델타 추출과 이유 생성(호출 1·2)을 건너뛰고 <strong>요청의 spec으로 후보 검색·채점만</strong> 수행해 상위 3권을 낸다.</p>
<ol>
<li><code>degraded:true</code>, <code>reason_short</code>는 규칙으로, <code>reason_long</code>은 <code>null</code>. 스트리밍이라 헤더를 못 붙여 본문 <code>data.degraded</code>로 알린다.</li>
</ol>
</li>
<li>
<p><strong>스트리밍</strong>:</p>
<p>이벤트 타입은 <code>delta</code>·<code>done</code>·<code>error</code> 셋이지만 <strong>V1은 <code>done</code> 하나만 보낸다</strong>(envelope 전체).</p>
<p><code>error</code>가 따로 있는 이유는 200 헤더가 나간 뒤엔 상태 코드를 못 바꾸기 때문 — 클라이언트는 <code>error</code> 이벤트의 <code>message</code>를 상태 코드 자리에 쓴다.</p>
</li>
</ul>
<hr>
<h2>파이프라인 C — 홈 피드 (<code>POST /recommendations/feed</code>,</h2>
<p>V1, LLM 없음)</p>
<pre><code class="language-mermaid">flowchart LR
    A[&quot;⑥ 취향 프로필 조회&lt;br/&gt;centroid + tag_weights + computed_at&quot;] --&gt; B[&quot;규칙 신호&lt;br/&gt;작가·카테고리·태그·이력·인기&quot;]
    A --&gt; C[centroid 코사인 유사도]
    VW[(&quot;v_user_* (이력) · v_book_popularity (인기)&lt;br/&gt;AI Postgres 복제 테이블&quot;)] -.-&gt;|computed_at 이후 이력 가산| B
    B --&gt; D[가중합 = match_score]
    C --&gt; D
    D --&gt; E{cold_start?}
    E -- Yes --&gt; F[&quot;개인화 신호 끄고&lt;br/&gt;인기·신간만, match_score=0&quot;]
    E -- No --&gt; G[&quot;정렬·필터&lt;br/&gt;(surface=recommend_more일 때만 sort/filters)&quot;]
    G --&gt; H[&quot;next_cursor 발급&lt;br/&gt;(서버는 목록을 저장하지 않음)&quot;]
    H -.-&gt;|다음 요청 cursor| A
</code></pre>
<ul>
<li>
<p><strong>목록을 저장하지 않는다.</strong></p>
<ul>
<li>커서는 &quot;어디까지 봤는지&quot; 이어붙일 위치만 담고, 서버는 그 지점부터 다시 계산한다.</li>
<li>프로필·인기 집계가 스크롤 도중 바뀌면 410 없이 &quot;지금 값 기준&quot;으로 이어붙인다</li>
<li>순서 재현성은 포기하고 가용성을 택했다. <strong>커서 발급 이후 생긴 조회·구매 이력은 제외 대상에서 뺀다</strong>(카드 보고 돌아와 스크롤해도 목록이 밀리지 않게).</li>
</ul>
</li>
<li>
<p><strong>LLM이 없다.</strong> 피드 항목에는 추천 이유 문구가 <strong>아예 없다</strong></p>
<ul>
<li><code>reason_short</code>·<code>reason_long</code>·<code>match_basis</code> 셋 다 안 낸다.</li>
</ul>
</li>
<li>
<p><strong>복제 테이블에 행이 없을 때</strong></p>
<p>이력이 비면 개인화가 약해지고, 인기 행이 없으면 그 항 0점일 뿐 200(복제 지연·행 부재는 <code>X-Degraded</code> 아님).</p>
<p>벡터 인덱스 이상·모델 교체 구간에만 <code>X-Degraded: rule-only</code>로 취향 유사도를 빼고 규칙 점수만으로 정렬. <code>centroid</code>가 없으면 이건 <code>cold_start</code>다. AI Postgres 응답 불능은 전면 500.</p>
</li>
<li>
<p><strong><code>filters</code>로 0건</strong>이면 <code>items:[]</code>·<code>next_cursor:null</code>로 200.</p>
<p>필터를 임의로 풀지 않는다. <code>filters</code> 없이 0건인 경우는 없다.</p>
</li>
</ul>
<hr>
<h2>파이프라인 D — 취향 형성 (⑤ 야간 배치 V2 + ⑥ 프로필 재계산 V1)</h2>
<p>두 단계가 시점이 다르게 이어진다. 무거운 연산(LLM 추출·임베딩)은 ⑤에서 끝나 있고, ⑥은 그 결과와 복제 테이블을 집계하는 단계다.</p>
<pre><code class="language-mermaid">flowchart TD
    subgraph NIGHTLY[&quot;⑤ /preferences/extractions — 야간 배치 (V2)&quot;]
        A[&quot;활동 있던(종료된) 대화 세션&lt;br/&gt;세션 단위 호출&quot;] --&gt; B[&quot;LLM: 세션 전체에서 취향 사실 추출&lt;br/&gt;type/value, confidence 0.5 미만은 반환 안 함&quot;]
        B --&gt; C[&quot;각 사실 임베딩&lt;br/&gt;bge-m3-2026q3&quot;]
        C --&gt; D[&quot;BE가 취향 테이블에 한 행씩 저장&lt;br/&gt;(source_conversation_id로 재처리 시 교체)&quot;]
    end
    subgraph REBUILD[&quot;⑥ /preferences/profile — 재계산 (V1, 동기)&quot;]
        E[&quot;트리거: 온보딩 완료 직후 · 취향 기억 변경 시&lt;br/&gt;(구매·리뷰가 늘었다고 부르지 않음)&quot;] --&gt; F[&quot;입력: onboarding + memories[]&lt;br/&gt;(memories는 이미 vector 포함)&quot;]
        F --&gt; G[&quot;복제 테이블 조회: v_user_purchases ∪ v_user_library ∪ v_user_reviews&lt;br/&gt;(user_id로. 요청 본문에 없음)&quot;]
        G --&gt; H[&quot;가중평균 centroid&lt;br/&gt;좋아한책 ∪ 작가벡터 ∪ 카테고리·태그 사전벡터&lt;br/&gt;∪ 기억벡터 ∪ 이력 책벡터(구매3 / 리뷰4~5점2 / 담기1)&quot;]
        H --&gt; I[&quot;태그 가중치 집계&lt;br/&gt;(리뷰1~2점 −2: centroid엔 빼고 카테고리 점수만 깎음)&quot;]
        I --&gt; J[&quot;user_profiles upsert&lt;br/&gt;computed_at = 반영한 이력 행들의 최대 시각 (계산 시각 아님)&lt;br/&gt;(user_id 단위 직렬, last-writer-wins)&lt;br/&gt;순위 영향값 바뀔 때만 profile_version +1&quot;]
    end
    D -.-&gt;|다음 재계산 트리거 시 memories로 전달| E
    J --&gt; K[&quot;파이프라인 B·C가 참조하는&lt;br/&gt;개인화 단일 소스&quot;]
</code></pre>
<ul>
<li>
<p><strong>⑥은 &quot;AI 파이프라인&quot;이라기보다 가중평균 계산이다.</strong></p>
<p>좋아한 책·이력 책은 적재 시 문서벡터 재사용, 작가/카테고리/태그는 사전 임베딩, 기억은 ⑤가 이미 임베딩.</p>
<p>그래서 ⑥은 LLM도 임베딩 업스트림도 호출하지 않고, <strong>503·504가 없다.</strong></p>
</li>
<li>
<p><strong>매번 처음부터 다시 계산한다.</strong></p>
<p>기억을 지워도 그 몫만 분리해 뺄 수 없기 때문에 남은 것 전체로 재계산.</p>
<p>그래서 온보딩 응답도 기억만 바뀔 때 함께 다시 보낸다.</p>
<p>이게 왜 별도 스텝이 필요한지의 근거: 삭제·추가가 뒤섞인 상태에서 일관된 프로필을 유지하려면 &quot;전량 재계산&quot;이 항상 따라와야 한다.</p>
</li>
<li>
<p><strong><code>computed_at</code>은 응답에 안 나가는 내부값이고, &quot;계산 시각&quot;이 아니라 &quot;프로필이 실제로 반영한 이력 행들의 최대 시각&quot;이다.</strong></p>
<ul>
<li>③·④가 채점할 때 그보다 나중의 이력만 골라 점수에 더한다(같은 가중치 표).</li>
<li>이력을 복제 테이블에서 읽으므로 계산 시점에 아직 복제되지 않은 이력이 있을 수 있는데, 계산 시각을 기준으로 삼으면 그 이력이 프로필에도 가산 대상에도 없어 <strong>영구 누락된다.</strong></li>
<li>반영한 이력이 없으면 값이 비고 그때는 이력 전부를 가산한다.</li>
</ul>
</li>
<li>
<p><strong>멱등</strong>: <code>idempotency_key</code>가 같고 본문이 같으면 재계산을 건너뛰고 저장된 결과를 200으로 반환.</p>
<ul>
<li>그 사이 구매가 생겨 실제 결과가 달라질 수 있어도, 멱등 규약은 &quot;저장된 결과를 그대로 돌려주는 것&quot;이라 응답은 일관된다. 같은 키에 다른 본문이면 409.</li>
</ul>
</li>
<li>
<p><strong>동시성</strong>: <code>user_id</code> 단위 직렬 처리 — 온보딩 완료와 기억 변경이 겹쳐 들어와도 나중에 끝난 요청 결과가 남는다.</p>
</li>
<li>
<p>이 프로필이 파이프라인 B·C의 <strong>개인화 단일 소스</strong>다. 취향이 형성되는 이 파이프라인이 실은 나머지 파이프라인의 입력을 만드는 상류 공정이다.</p>
</li>
</ul>
<hr>
<h2>파이프라인 E — 쇼핑 에이전트 (<code>POST /agent/act</code>, V2)</h2>
<pre><code class="language-mermaid">flowchart TD
    A[발화 + context_cards + focused_book_id] --&gt; B[&quot;지시어 해소&lt;br/&gt;'N번' → context_cards[N-1], '이거' → focused_book_id&quot;]
    B --&gt; C{&quot;confidence 0.6 이상?&quot;}
    C -- No --&gt; D[&quot;되물음 발화, tool 미실행 (200)&quot;]
    C -- Yes --&gt; E[&quot;의도 분류&lt;br/&gt;담기·수량변경·장바구니조회·주문요약·재고·골라담기·비교&quot;]
    E --&gt; F[&quot;tool 루프 (상한 3스텝, 독립 호출 병렬)&lt;br/&gt;골라담기: recommendations.candidates(내부)&lt;br/&gt;→ inventory.check/book.detail로 가격·재고 재검증&lt;br/&gt;→ 조합 전수열거로 결정적 선택&quot;]
    F --&gt; G{grounding 검증}
    G -- &quot;수치 근거 있음&quot; --&gt; H[&quot;reply + buttons + resolved_reference (+selection), 200&quot;]
    G -- &quot;일부 근거 없음&quot; --&gt; I[&quot;해당 문장만 축약, 200 (tool_call.grounded:false 기록)&quot;]
    G -- &quot;핵심 주장 근거 없음&quot; --&gt; J[&quot;발화 전체 폐기, 422 grounding_failed&quot;]
</code></pre>
<ul>
<li><strong>후보 생성(<code>recommendations.candidates</code>)은 엔드포인트가 아니라 내부 모듈</strong>이고, ④(홈 피드)와 같은 채점 로직을 재사용한다 — 검색·피드·에이전트가 하나의 랭킹 로직을 공유한다.</li>
<li><strong>grounding 검증이 이 파이프라인에서 가장 중요한 스텝</strong>이다: 발화에 들어가는 모든 수치(가격·재고·수량·합계·별점)는 반드시 그 턴에 실행한 <code>tool_calls[].result</code>에서만 온다. 근거가 없으면 문장을 축약(부분 실패, 200)하거나 발화 전체를 버린다(핵심 주장이 근거 미확보면 422). <code>context_cards</code>의 스냅샷 가격을 그대로 쓰지 않고 <code>inventory.check</code>로 재검증하는 것도 같은 이유 — 직전 턴 카드가 최신 가격을 보장하지 않는다. <code>selection.chosen[].price</code>·<code>total_price</code>는 재검증된 값이다.</li>
<li>*선택형(&quot;3만원 안에서 2권&quot;)**은 LLM이 조합을 판단하는 게 아니라 <strong>결정적 알고리즘</strong>(조합 전수 열거 → 예산·재고 필터 → <code>match_score</code> 합 최대)이 고른다. 파이프라인 B에서 LLM이 후보 10권 중 3권을 고르는 것과 달리, 여기는 예산·재고 제약이 걸린 조합 최적화라 선택 자체를 코드가 한다.</li>
<li><strong>되물음·범위 밖 안내·BE tool 실패 흡수는 모두 200</strong>이다. 답변으로 안내하고 <code>tool_calls</code>에 실패를 기록한다. 422는 grounding 전체 실패 하나뿐.</li>
<li><strong>멱등키가 tool 단위로 파생된다</strong>(<code>{idempotency_key}:{tool_call_index}</code>) — 한 턴에 쓰기 tool이 여러 번 나갈 수 있어, 턴 전체 재시도 판정(본문 키)과 개별 쓰기 중복 방지(파생 키)를 분리해야 하는 멀티스텝 특유의 문제.</li>
</ul>
<h3>의사코드 — ⑦ 에이전트 턴</h3>
<pre><code class="language-python">def agent_act(req: AgentRequest) -&gt; AgentResponse:
    if cached := get_idempotent_result(req.idempotency_key):   # 같은 키·같은 본문 → 저장된 결과
        return cached

    # 1. 지시어 해소 (&quot;N번&quot; → context_cards[N-1], &quot;이거&quot; → focused_book_id)
    ref = resolve_reference(req.message, req.context_cards, req.focused_book_id)
    if ref.confidence &lt; 0.6:
        return AgentResponse(reply=make_reask(ref), tool_calls=[],           # tool 미실행, 200
                             resolved_reference=ref, selection=None,
                             buttons=[confirm_reference_button(ref)])

    # 2. 의도 분류
    intent = classify_intent(req.message)   # add | qty_edit | cart_view | order_preview | stock | select | compare

    # 3. tool 루프 — 상한 3스텝, 독립 호출은 병렬, 쓰기엔 파생 멱등키
    calls: list[ToolCall] = []
    selection = None
    if intent == &quot;select&quot;:                                      # &quot;3만원 안에서 2권&quot;
        cands = call_tool(&quot;recommendations.candidates&quot;, {&quot;size&quot;: 20}, calls)      # 내부 모듈, 감사 기록
        verified = call_tool(&quot;inventory.check&quot;,                                   # 스냅샷 신뢰 안 함
                             {&quot;book_ids&quot;: [c.book_id for c in cands.candidates]}, calls)
        selection = deterministic_pick(cands, verified, req.constraints)          # 조합 전수열거, LLM 아님
        buttons = [confirm_selection_button(selection.chosen)]
    elif intent == &quot;add&quot;:
        idem = f&quot;{req.idempotency_key}:{len(calls)}&quot;
        call_tool(&quot;cart.add&quot;, {&quot;book_id&quot;: ref.book_ids[0], &quot;qty&quot;: 1, &quot;_idem&quot;: idem}, calls)
        buttons = [navigate_button(&quot;CART-001&quot;)]
    elif intent == &quot;qty_edit&quot;:                                   # 수량 변경 / 삭제
        idem = f&quot;{req.idempotency_key}:{len(calls)}&quot;
        call_tool(&quot;cart.update&quot;,                                  # 수량 0 = 삭제
                  {&quot;book_id&quot;: ref.book_ids[0], &quot;qty&quot;: req.target_qty, &quot;_idem&quot;: idem}, calls)
        buttons = [navigate_button(&quot;CART-001&quot;)]
    elif intent == &quot;compare&quot;:
        for bid in ref.book_ids:
            call_tool(&quot;book.detail&quot;, {&quot;book_id&quot;: bid}, calls)                     # 병렬
        buttons = [confirm_reference_button(ref)]
    else:  # stock / cart_view / order_preview / 범위 밖
        buttons = handle_read_or_out_of_scope(intent, ref, calls)

    # 4. grounding — 발화의 모든 수치·상태는 calls[].result에서만
    draft = llm_compose_reply(intent, ref, calls, selection)
    reply, calls = enforce_grounding(draft, calls)
    if core_claim_ungrounded(reply, intent):                    # 축약해도 핵심 주장이 근거 미확보
        raise GroundingFailed(422)                              # 발화 전체 폐기

    result = AgentResponse(reply=reply, tool_calls=calls, resolved_reference=ref,
                           selection=selection, buttons=buttons)
    save_idempotent_result(req.idempotency_key, result)
    return result

def enforce_grounding(draft: str, calls: list[ToolCall]) -&gt; tuple[str, list[ToolCall]]:
    facts = index_numbers_and_states(calls)     # 가격·재고·수량·합계·별점
    kept = []
    for s in split_sentences(draft):
        needed = extract_claims(s)              # 이 문장이 주장하는 수치·상태
        if all(claim in facts for claim in needed):
            kept.append(s)
        else:
            mark_ungrounded(calls, needed)      # 해당 tool_call.grounded = False, 문장 제거
    return &quot; &quot;.join(kept), calls
</code></pre>
<p>핵심은 <strong>LLM이 마지막 조립(<code>llm_compose_reply</code>)에만 들어가고, 그 출력이 곧바로 <code>enforce_grounding</code>을 통과해야 한다</strong>는 것 — 선택·검증·계산은 전부 결정론적 코드가 하고, LLM은 이미 계산된 사실을 문장으로 옮긴다.</p>
<h4>왜 &quot;추천 이유 상세&quot; 스텝이 파이프라인에서 사라졌나</h4>
<p>v3.1까지 독립 파이프라인이던 <strong>'추천 이유 상세'(<code>/books/{bookId}/match-reason</code> + <code>reason_ref</code> 캐시)</strong> 는 최종 명세에서 통째로 제거됐다(v4에 이 라벨은 없다). 멀티스텝 설계 관점에서 이건 &quot;스텝을 줄이는 것도 설계&quot;라는 사례다.</p>

  | 캐시 있는 별도 엔드포인트 (v3.1) | ③에 병합 (최종)
-- | -- | --
이유 생성 시점 | 카드 생성 시 reason_short, 상세 진입 시 reason_long (2회) | 카드 생성 시 둘 다 (1회)
정합성 | reason_short와 reason_long이 다른 호출 → 어긋날 수 있음 | 같은 호출·같은 match_basis → 못 어긋남
상세 진입 지연 | 캐시 미스면 LLM 지연 | LLM 지연 없음 (BE가 보관한 값 표시)
없어지는 것 | — | 캐시 테이블 · TTL · 권한 규칙 · llm-off 캐시 재조립 로직
대가 | — | 안 열어보는 카드의 reason_long도 생성 → 턴당 출력 토큰 증가
취향 삭제 시 | 옛 취향이 담긴 이유가 AI 캐시에 잔류 | AI는 저장 안 함 → 잔류 문제 없음


<p><strong>고정 선형</strong>, 분기는 &quot;후보 0 → followup&quot; 하나 | 체인이 정적이라 그래프 오케스트레이션 이득 없음.</p>
<p>프롬프트·파서·재시도는 얇은 함수로 충분 | 미채택 |<br>
| ①④·⑥ | LLM이 없거나(①④), 순수 집계(⑥) | 애초에 &quot;체인&quot;이 아님 | 해당 없음 |<br>
| ⑤ 야간 추출 (V2) | 세션당 LLM 1회 + 임베딩 1회 배치 | 선형 2스텝. 배치 스케줄링은 프레임워크 밖 문제 | 미채택 |<br>
| ⑦ 에이전트 (V2) | 지시어해소 → 의도분류 → <strong>tool 루프(≤3스텝)</strong> → grounding → 조립 | 반복 tool 호출·상태 누적·중단조건·부분실패 | <strong>미채택하되 재평가 트리거 명시</strong> |</p>
<ul>
<li>
<p><strong>재평가 트리거 (⑦ 한정)</strong></p>
<p>ⓐ tool 루프 상한이 3스텝을 넘음,</p>
<p>ⓑ tool을 동적으로 선택해야 함(고정 7종 밖),</p>
<p>ⓒ 턴 간 상태를 서버가 들고 있어야 함(현재 무상태),</p>
<p>ⓓ 스텝별 재시도·롤백이 함수로 관리 불가능해짐. 이 중 둘 이상이면 LangGraph류 상태그래프 도입 — 노드=스텝, 엣지=중단조건, 체크포인트=파생 멱등키.</p>
<ul>
<li>
<p><strong>기대 효과</strong>: V1 의존성 트리를 얇게 유지(FastAPI + 임베딩 SDK + LLM SDK)</p>
<p>→ 배포·디버깅·장애 추적이 단순. LLM 호출 지점이 코드에 2곳으로 명시적으로 드러나 grounding·강등 로직을 그 지점에 직접 붙일 수 있다.</p>
<p>프레임워크 추상화 뒤로 숨었다면 &quot;LLM은 정해진 후보 위에서만 고르고 검색·채점은 결정론적 코드가 한다&quot;는 파이프라인 B·E의 역할 경계를 코드로 강제하기 어려웠을 것.</p>
</li>
</ul>
</li>
</ul>
<hr>
<h2>의사코드</h2>
<h3>검색 + 대화 추천 후보 검색 공유 로직</h3>
<pre><code class="language-python">def hybrid_candidates(text_query: str, filters: dict, size: int) -&gt; list[Book]:
    kw_hits = bm25_search(text_query, filters)
    query_vec = call_embeddings_api([text_query], purpose=&quot;query&quot;)[0]  # bge-m3-2026q3
    vec_hits = pgvector_search(query_vec, filters)
    return reciprocal_rank_fusion(kw_hits, vec_hits, k=60)[:size]

def search(query: str, filters: dict, cursor: str | None, size: int = 15) -&gt; SearchResponse:
    fused = hybrid_candidates(query, filters, size)
    ranked = apply_business_rules(fused, popularity=read_replica(&quot;v_book_popularity&quot;))  # 복제 테이블. 행 없으면 인기항 0
    if not ranked:
        return SearchResponse(results=[], next_cursor=None,
                               fallback={&quot;message&quot;: &quot;원하는 책을 못 찾았어요. AI 추천에게 물어볼까요?&quot;})
    return SearchResponse(results=ranked, next_cursor=make_cursor(ranked, query, filters))
</code></pre>
<h3>대화형 추천 (spec 델타 → 결정론적 채점 → LLM이 10 후보 중 3권 선택 + 이유 하나의 호출로)</h3>
<pre><code class="language-python">def recommend_chat(user_id: int, message: str | None, image_ref: str | None,
                    prev_spec: Spec, recent_turns: list, exclude_book_ids: list) -&gt; ChatResponse:
    if image_ref:
        return handle_image_turn(image_ref, prev_spec, user_id)   # 인식, cards는 recognized일 때만

    validate_spec_schema(prev_spec)   # 요청 spec이 6키 스키마 위반 → 422 spec_schema_violation
                                      # (LLM 호출 전. 호출자가 초기 spec으로 1회 재시도)

    # LLM 호출 1 — 발화 해석
    delta = llm_extract_spec_delta(message, prev_spec, recent_turns)   # 6키만
    spec = merge_spec(prev_spec, delta)                                # 서버가 기존 spec에 델타 병합

    # 결정론적 후보 풀 + 채점 — LLM 아님
    profile = load_user_profile(user_id)                              # centroid + computed_at
    hist = read_history_replica(user_id)                              # 복제 테이블 v_user_purchases/library/reviews
    excluded = set(exclude_book_ids) | set(spec[&quot;exclude&quot;]) \
             | hist.purchased | hist.rated_low                        # 산 책·별점 1~2 제외
    cands = hybrid_candidates(spec[&quot;semantic&quot;] or &quot;&quot;, spec[&quot;filters&quot;], size=10)
    cands = [c for c in cands if c.book_id not in excluded]

    scored = {c.book_id: (c, combine_score(
                  query_sim=c.vec_sim,
                  taste_sim=cosine(c.vec, profile.centroid),
                  post_profile_hist=hist.since(profile.computed_at),   # computed_at(반영시각) 이후 이력 가산
                  popularity=read_replica(&quot;v_book_popularity&quot;, c.book_id)))
              for c in cands}
    if not scored:
        return ChatResponse(reply=..., spec=spec, cards=[],
                            followup=make_reclarify_question(spec),
                            buttons=[], degraded=False)

    # LLM 호출 2 (1회) — 10 후보 중 3권 선택 + 그 3권에 이유 2종
    picked = llm_pick_and_write(scored, spec, profile)
    # → [{book_id, reason_short, reason_long, match_basis}] 최대 3개. 배열 순서가 곧 rank
    cards = []
    for rank, r in enumerate(picked, start=1):
        if r.book_id not in scored or r.reason_short is None:   # 후보 밖이거나 한 줄 이유 실패 → 제외
            continue
        book, score = scored[r.book_id]
        cards.append(Card(book_id=book.book_id, rank=rank,
                          match_score=int(score),               # 후보 점수 그대로. rank 순과 무관
                          reason_short=r.reason_short,
                          reason_long=r.reason_long,             # null 가능 → BE가 상세 이유영역 숨김
                          match_basis=r.match_basis))
    return ChatResponse(reply=compose_reply(cards), spec=spec, cards=cards,
                        followup=None, buttons=[], degraded=False)

    # LLM 장애 강등: 위 두 호출을 건너뛰고 요청의 spec으로 채점만 → 점수 상위 3권,
    # degraded=True, reason_short는 규칙, reason_long=null
</code></pre>
<h3>취향 프로필 재계산 (⑥ — 집계이지 생성이 아님)</h3>
<pre><code class="language-python">def rebuild_profile(user_id: int, idempotency_key: str, onboarding: dict, memories: list) -&gt; ProfileResult:
    if cached := get_idempotent_result(idempotency_key):   # 24h 보관, 같은 본문이면 재계산 스킵
        return cached
    if any(m[&quot;dim&quot;] != INDEX_DIM for m in memories):
        raise InvalidRequest(400)                          # 차원 불일치

    hist = read_history_replica(user_id)                   # 요청 본문에 없음 — user_id로 복제 테이블 조회
    liked_vecs  = [book_doc_vector(b) for b in onboarding.get(&quot;liked_book_ids&quot;, [])[:50]]
    author_vecs = [author_vector(m[&quot;value&quot;]) for m in memories if m[&quot;type&quot;] == &quot;author&quot;]
    tag_vecs    = preset_vectors(onboarding.get(&quot;categories&quot;, []) + onboarding.get(&quot;tags&quot;, []))
    mem_vecs    = [m[&quot;vector&quot;] for m in memories[-500:]]   # 이미 ⑤에서 임베딩 — 재호출 없음
    hist_vecs   = hist.weighted_doc_vectors()             # 구매3 / 리뷰4~5점2 / 담기1, 리뷰1~2점 제외

    centroid    = weighted_average(liked_vecs + author_vecs + tag_vecs + mem_vecs + hist_vecs)
    tag_weights = aggregate_tags(onboarding, memories, hist)   # 리뷰1~2점은 여기서 −2

    reflected_at = hist.max_row_ts()   # 실제로 읽어 반영한 이력 행들의 최대 시각. now() 아님 —
                                       # 복제 늦게 온 이력이 프로필·가산 양쪽에서 영구 누락되지 않게.
                                       # 반영한 이력이 없으면 None → ③④가 이력 전부 가산
    version = upsert_user_profile(user_id, centroid, tag_weights, computed_at=reflected_at)  # user_id 직렬
    result = ProfileResult(cold_start=not (liked_vecs or mem_vecs or hist.any()),
                           profile_version=version)
    save_idempotent_result(idempotency_key, result)
    return result
</code></pre>
<hr>
<h2>기대효과 / 불필요 판단</h2>
<ul>
<li><strong>검색·홈 피드</strong>
<ul>
<li><strong>(①④)</strong>: LLM 없이 설계된 것 자체가 &quot;장애 격리&quot;라는 명확한 서비스 요구를 충족한다 — LLM이 죽어도 책을 찾고 살 수 있어야 한다는 원칙이 명세에 그대로 적혀 있다.</li>
<li>멀티스텝(BM25+벡터+RRF, 규칙+centroid 가중합)은 필수이되,</li>
<li><strong>LLM 단계는 의도적으로 배제</strong>한 것이 이 파이프라인의 핵심 설계 결정.</li>
</ul>
</li>
<li><strong>대화 추천</strong>
<ul>
<li><strong>(③)</strong>: 멀티스텝 필수 — &quot;LLM이 검색하고 순위를 매긴다&quot;가 아니라 &quot;결정론적 검색·스코어링이 후보 10권과 점수를 만들고, LLM은 그중 3권과 순서만 고른 뒤 이유를 붙인다&quot;는 역할 분리가 실제 이점.</li>
<li>후보 밖의 책을 LLM이 끌어오거나 점수를 다시 매길 수 없어 환각이 추천 결과를 왜곡할 여지를 구조적으로 줄인다.</li>
<li>선택과 이유 생성을 한 호출로 합친 것은 스텝 수·인프라를 줄인 별도 설계 결정</li>
</ul>
</li>
<li><strong>취향 형성</strong>
<ul>
<li><strong>(⑤+⑥)</strong>: 배치(⑤, 무거운 LLM+임베딩)와 동기 재계산(⑥, 가벼운 집계)을 시점 자체로 분리한 게 핵심 이점</li>
<li>사용자가 온보딩을 마치자마자 기다리는 ⑥ 경로에는 LLM이 아예 없어 빠르고 503·504가 없다.</li>
<li><code>computed_at</code>(반영 시각) 보정으로 &quot;채점 시점에 복제 테이블을 읽어 최신 이력을 더하는&quot; 스텝이 프로필 재계산과 분리돼, 구매·리뷰가 늘 때마다 무거운 재계산을 부를 필요가 없다.</li>
</ul>
</li>
<li><strong>쇼핑 에이전트</strong>
<ul>
<li><strong>(⑦, V2)</strong>: tool loop과 grounding 검증까지 필요한 진짜 멀티스텝</li>
<li>여기서 프레임워크(LangGraph류) 도입 여부는 스텝 수·tool 동적성이 늘어날 때 재평가 대상.</li>
</ul>
</li>
<li><strong>비전 다단계 파이프라인은 불필요</strong>
<ul>
<li>표지 인식은 단일 인식 호출(인코더+OCR+RRF)로 ③에 흡수된다.</li>
</ul>
</li>
</ul>
<h2>남은 열린 질문</h2>
<ul>
<li>표지 인식 인코더의 구체 모델(자체 서빙 이미지 인코더 vs 상용 Vision API)</li>
<li>③의 결합 스코어링(질의 유사도 + centroid 유사도 + 프로필 이후 이력 + 인기) 가중치 계수</li>
<li>⑦ tool loop이 향후 스텝 수·동적 tool 선택으로 복잡해질 경우 프레임워크(LangGraph 등) 도입 재검토</li>
<li>BE MySQL → AI Postgres <strong>복제 수단</strong>(CDC / 논리 복제 등)</li>
<li>회원 탈퇴 시 취향 프로필 삭제 통지</li>
<li>임베딩 벡터 확정 차원</li>
</ul>
<!-- notionvc: b0085c24-c37a-4bc1-a613-7484a369b2c6 --><!--EndFragment-->
</body>
</html>