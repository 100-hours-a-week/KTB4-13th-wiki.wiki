- 1단계 - EC2 + Docker Compose 기반 초기 배포 설계
    - 1.1 서비스 규모 정의

<h1>초기 서비스 규모 정의</h1>
<blockquote>
<p>본 문서의 수치는 출시 전 Capacity Planning을 위한 초기 기준입니다.</p>
<p>외부에서 확인된 수치, 계산값, 팀의 Planning Assumption을 구분하였고 서비스 출시 후 실제 로그와 비용 데이터로 갱신할 계획입니다.</p>
</blockquote>
<hr>
<h2>1. 예상 사용자 수</h2>
<h3>초기 사용자: 약 136명</h3>
<p>초기 사용자 수가 공개된 유사 독서 서비스 Goodreads의 초기 성장 사례를 참고했습니다.</p>
<p>Goodreads 창업자 Otis Chandler는 서비스 출시 후 약 한 달 동안 약 800명의 사용자를 확보했다고 밝혔습니다.</p>
<p>출처: <a href="https://mixergy.com/interviews/goodreads-otis-chandler/">Goodreads CEO 인터뷰 - Mixergy</a></p>
<p>이를 당시 미국 인구 대비 비율로 단순 환산하면 다음과 같습니다.</p>
<p>계산식:</p>
<p><code>초기 사용자 수 = 국내 적용 인구 × (Goodreads 첫 달 사용자 ÷ 당시 미국 인구)</code></p>
<p><code>51,088,284 × 800 ÷ 301,621,157 ≈ 135.5</code></p>
<p>따라서 초기 Capacity Planning의 기준값을 약 136명으로 설정했습니다.</p>
<blockquote>
<p><strong>근거 수준: Planning Baseline</strong></p>
<p>Goodreads의 800명은 실제 사례지만, 인구 비례 환산으로 136명이 반드시 가입한다는 의미는 아닙니다. 다만, 유사 서비스의 초기 규모를 참고해 서버 용량 산정에 사용할 기준점을 만들었습니다.</p>
</blockquote>
<h3>MAU: 약 20명</h3>
<p>The StoryGraph는 등록 사용자 중 월간 활성 사용자 비율이 약 25~33% 수준이라고 공개했습니다.</p>
<p>출처: <a href="https://changelog.com/podcast/577">Changelog Podcast - The StoryGraph</a></p>
<p>다만 일정 규모의 사용자 기반이 형성된 서비스와 출시 초기 MVP는 이용 패턴이 다르다고 생각해, 초기에는 이보다 낮은 15%를 월 활성률로 가정했습니다.</p>
<p><code>136 × 15% = 20.4</code></p>
<p>따라서 예상 MAU는 약 20명으로 설정했습니다.</p>
<blockquote>
<p><strong>근거 수준: Planning Assumption</strong></p>
<p>15% 자체는 외부 실측값이 아니므로  실제 MAU가 확보되면 실측값으로 교체할 예정입니다.</p>
</blockquote>
<h3>DAU : 약 5명</h3>
<p>Mixpanel의 2025년 Ecommerce 벤치마크에서 아시아 지역의 <strong>DAU/MAU 비율은 약 23%이었습니</strong>다.</p>
<p>출처: <a href="https://mixpanel.com/blog/mau/">Mixpanel - MAU &amp; Stickiness Benchmark</a></p>
<p>해당 비율을 근거로 DAU를 산정했고</p>
<p><code>20.4 × 23% = 4.69</code></p>
<p>따라서 예상 DAU는 약 5명으로 가정했습니다.</p>

지표 | 초기 기준 | 근거 수준
-- | -- | --
초기 사용자 | 약 136명 | Planning Baseline
월 활성률 | 15% | Planning Assumption
MAU | 약 20명 | 계산값
DAU/MAU | 23% | 외부 벤치마크
DAU | 약 5명 | 계산값


<p>통상적인 커머스 기업들이 채택하는 가용성 목표 및 aws 에서 제시하는 기준을 기반으로 99.95%로 산정</p>
<p>가용성  : 99.95% , 월간 누적 서비스 중단이 21분 36초 이하</p>
<p>RTO : 1시간 미만, 개별 장애 발생 시 1시간 안에 서비스 복구</p>
<p>RPO : 15분 미만, 복구 시 손실 가능한 데이터의 시간 범위가 15분 미만</p>
<p><a href="https://acronis.kdsys.co.kr/resources/blog/rto-rpo-2025-mpnczwfs">https://acronis.kdsys.co.kr/resources/blog/rto-rpo-2025-mpnczwfs</a></p>
<p><a href="https://www.sentinelone.com/ko/cybersecurity-101/cloud-security/rto-vs-rpo/">https://www.sentinelone.com/ko/cybersecurity-101/cloud-security/rto-vs-rpo/</a></p>
<!-- notionvc: 45abbe45-76d1-4d09-8d65-5e2164a29b61 --># 초기 서비스 규모 정의

> 본 문서의 수치는 출시 전 Capacity Planning을 위한 초기 기준입니다.
> 
> 
> 외부에서 확인된 수치, 계산값, 팀의 Planning Assumption을 구분하였고 서비스 출시 후 실제 로그와 비용 데이터로 갱신할 계획입니다.
> 

---

## 1. 예상 사용자 수

### 초기 사용자: 약 136명

초기 사용자 수가 공개된 유사 독서 서비스 Goodreads의 초기 성장 사례를 참고했습니다.

Goodreads 창업자 Otis Chandler는 서비스 출시 후 약 한 달 동안 약 800명의 사용자를 확보했다고 밝혔습니다.

출처: [Goodreads CEO 인터뷰 - Mixergy](https://mixergy.com/interviews/goodreads-otis-chandler/)

이를 당시 미국 인구 대비 비율로 단순 환산하면 다음과 같습니다.

계산식:

`초기 사용자 수 = 국내 적용 인구 × (Goodreads 첫 달 사용자 ÷ 당시 미국 인구)`

`51,088,284 × 800 ÷ 301,621,157 ≈ 135.5`

따라서 초기 Capacity Planning의 기준값을 약 136명으로 설정했습니다. 

> **근거 수준: Planning Baseline**
> 
> 
> Goodreads의 800명은 실제 사례지만, 인구 비례 환산으로 136명이 반드시 가입한다는 의미는 아닙니다. 다만, 유사 서비스의 초기 규모를 참고해 서버 용량 산정에 사용할 기준점을 만들었습니다.
> 

### MAU: 약 20명

The StoryGraph는 등록 사용자 중 월간 활성 사용자 비율이 약 25~33% 수준이라고 공개했습니다.

출처: [Changelog Podcast - The StoryGraph](https://changelog.com/podcast/577)

다만 일정 규모의 사용자 기반이 형성된 서비스와 출시 초기 MVP는 이용 패턴이 다르다고 생각해, 초기에는 이보다 낮은 15%를 월 활성률로 가정했습니다.

`136 × 15% = 20.4`

따라서 예상 MAU는 약 20명으로 설정했습니다.

> **근거 수준: Planning Assumption**
> 
> 
> 15% 자체는 외부 실측값이 아니므로  실제 MAU가 확보되면 실측값으로 교체할 예정입니다.
> 

### DAU : 약 5명

Mixpanel의 2025년 Ecommerce 벤치마크에서 아시아 지역의 **DAU/MAU 비율은 약 23%이었습니**다.

출처: [Mixpanel - MAU & Stickiness Benchmark](https://mixpanel.com/blog/mau/)

해당 비율을 근거로 DAU를 산정했고 

`20.4 × 23% = 4.69`

따라서 예상 DAU는 약 5명으로 가정했습니다. 

| 지표 | 초기 기준 | 근거 수준 |
| --- | --- | --- |
| 초기 사용자 | 약 136명 | Planning Baseline |
| 월 활성률 | 15% | Planning Assumption |
| MAU | 약 20명 | 계산값 |
| DAU/MAU | 23% | 외부 벤치마크 |
| DAU | 약 5명 | 계산값 |

### 설계에 미치는 영향

실제 서버 트래픽은 전체 가입자 136명이 아니라 하루 서비스를 사용하는 DAU 약 5명을 기준으로 계산했습니다.

따라서 가입자 수 자체보다 DAU, 세션 수, 세션당 API 호출량이 초기 서버 용량 결정에 더 직접적인 지표가 된다고 생각했습니다. 

---

## 2. 예상 Peak Traffic

대표 유저 플로우를 기준으로 기존 사용자는 약 8~9회, 신규 사용자는 약 9~10회의 주요 API 호출이 발생한다고가정했습니다.

- 유저 플로우
    
    
    | # | 유형 | 유저 플로우 |
    | --- | --- | --- |
    | 1 | 기존 / 일반 검색 | `카카오 인증 → 로그인 → 홈 → 검색 → 검색결과 → 도서 상세 → 주문/결제 → 결제 완료` |
    | 2 | 기존 / AI 추천 | `카카오 인증 → 로그인 → 홈 → AI 추천 → 추천 도서 선택 → 도서 상세 → 주문/결제 → 결제 완료` |
    | 3 | 기존 / 홈 큐레이션 | `카카오 인증 → 로그인 → 홈 → 랭킹·이런 책 어때요? → 도서 상세 → 주문/결제 → 결제 완료` |
    | 4 | 신규 / 일반 검색 | `카카오 인증 → 로그인/신규회원 생성 → 온보딩 1~5 → 홈 → 검색 → 검색결과 → 도서 상세 → 주문/결제 → 결제 완료` |
    | 5 | 신규 / AI 추천 | `카카오 인증 → 로그인/신규회원 생성 → 온보딩 1~5 → 홈 → AI 추천 → 추천 도서 선택 → 도서 상세 → 주문/결제 → 결제 완료` |
    | 6 | 신규 / 홈 큐레이션 | `카카오 인증 → 로그인/신규회원 생성 → 온보딩 1~5 → 홈 → 랭킹·이런 책 어때요? → 도서 상세 → 주문/결제 → 결제 완료` |
- 주요 API 예시
    
    
    | 사용자 행동 | 예시 API | Method |
    | --- | --- | --- |
    | 카카오 인증 시작 | `/oauth2/authorization/kakao` | GET |
    | 카카오 인증 Callback | `/login/oauth2/code/kakao` | GET |
    | 서비스 로그인 | `/api/auth/login` | POST |
    | 내 정보 조회 | `/api/users/me` | GET |
    | 온보딩 저장 | `/api/users/me/preferences` | POST |
    | 홈 랭킹 | `/api/books/rankings` | GET |
    | 홈 추천 | `/api/books/recommendations` | GET |
    | 도서 검색 | `/api/books?query=...` | GET |
    | AI 추천 | `/api/ai/recommendations` | POST |
    | 도서 상세 | `/api/books/{bookId}` | GET |
    | 장바구니 담기 | `/api/cart/items` | POST |
    | 장바구니 조회 | `/api/cart` | GET |
    | 주문 생성 | `/api/orders` | POST |
    | 결제 | `/api/payments` | POST |
    | 주문 결과 | `/api/orders/{orderId}` | GET |
    
    > 실제 Spring Security OAuth2 구조에서는 Callback 이후 서버가 바로 회원 조회·생성 및 토큰 발급까지 처리할 수 있습니다. 여기서는 RPS와 외부 의존성을 구분하기 위해 **카카오 OAuth와 서비스 로그인 처리를 논리적으로 분리했습니**다.
    > 

실제 사용에서는 검색 재시도, 여러 도서 상세 조회, 장바구니 조회 등이 추가될 수 있으므로 Capacity Planning에서는 세션당 12회의 서비스 API 요청을 가정했습니다. 

### 일일 트래픽

- DAU: 5명
- 1인당 일일 세션: 1회
    - 커머스 관점으로 사용자 1명이 하루에 여러번 구매가 아닌 하루 한 번 구매
- 세션당 API 요청: 12회

`5 DAU × 1 Session × 12 Requests = 60 Requests/day`

일 평균 RPS:

`60 ÷ 86,400 ≈ 0.00069 RPS`

**약 0.0007 RPS**

### 설계에 미치는 영향

평상시 예상 트래픽은 매우 작습니다. 따라서 초기부터 여러 대의 App Server를 운영할 처리량상의 이유는 없었습니다. 

→ 단일 App EC2

---

## 3. 서버 구성

초기에는 트래픽을 처리하기 위한 복잡한 분산 구조보다 App, AI, DB의 역할을 분리하는 데 집중했습니다.

```
Custom VPC

Public Subnet
├─ App EC2
└─ GPU EC2

Private DB Subnets
└─ RDS MySQL
```

| 구성 | 초기 선택 | 선택 이유 |
| --- | --- | --- |
| App Server | EC2 t3.small 1대 | 현재 트래픽은 단일 서버로 처리 가능 |
| AI Server | GPU EC2 1대 — 사양 미정 | AI 추론 부하와 일반 API 부하 격리 |
| Database | RDS MySQL Single-AZ | DB 운영·백업·복구 부담 감소 |
| Storage | EBS + S3 | 영속 파일을 App 인스턴스에서 분리 |
| CDN | CloudFront | 이미지·정적 콘텐츠 전달 |
| DNS / TLS | Route 53 + ACM | 도메인 및 HTTPS |
| Monitoring | CloudWatch | CPU, Memory, 오류, DB 상태 확인 |
| CI/CD | GitHub Actions | 빌드·테스트·배포 자동화 |

### RDS 선정 이유

초기 서비스의 DB는 **EC2 내부 MySQL 또는 Docker Container로 직접 운영하지 않고 RDS MySQL Single-AZ를 사용했습니다.**

현재 예상 트래픽만 보면 App EC2에 MySQL을 함께 설치하거나 별도의 DB Container를 운영하는 것도 가능합니다. 하지만 초기 서비스에서는 서버 비용을 최소화하는 것뿐 아니라 **적은 인원으로 애플리케이션 개발과 DB 운영을 동시에 수행해야 한다는 운영 부담**도 고려해야 한다고 생각했습니다.

#### EC2 / Container DB와 비교

| 방식 | 장점 | 초기 서비스에서의 단점 |
| --- | --- | --- |
| App EC2 내부 MySQL | 추가 인스턴스 비용이 적음 | App 장애가 DB 장애로 이어질 수 있으며 자원도 경쟁함 |
| 별도 EC2 + MySQL | App과 DB 분리 가능 | OS, MySQL 설치·패치·백업·복구를 직접 관리해야 함 |
| Docker MySQL | 구축과 재현이 간단함 | Volume, Backup, 장애 복구 등 영속 DB 운영을 직접 설계해야 함 |
| RDS MySQL | 백업·복구·모니터링 등 관리 기능 제공 | 자체 구축보다 비용이 높음 |

초기에는 팀의 개발 시간을 DB 인프라 관리보다 서비스 기능 개발에 집중하는 것이 중요하다고 생각했고

따라서 다음 이유로 RDS를 선택했습니다.

- App Server와 DB 장애 영역을 분리한다.
- DB가 App EC2의 CPU / Memory와 경쟁하지 않도록 한다.
- 자동 백업과 Point-in-Time Recovery를 활용할 수 있다.
- DB 서버의 OS 및 MySQL 인프라 운영 부담을 줄인다.
- 향후 Scale-up, Multi-AZ 등의 확장 경로를 확보할 수 있다.

특히 회원 정보, 취향, 찜, 장바구니, 주문 내역과 같이 **서버를 다시 배포해도 복구되지 않는 영속 데이터**를 저장하므로 App Server보다 데이터 복구 가능성을 중요하게 판단했습니다.

따라서 초기에는 비용이 가장 낮은 직접 구축 방식보다는 **운영 부담과 데이터 안정성을 줄이는 RDS MySQL Single-AZ**를 선택했습니다.

> **Trade-off**
> 
> 
> RDS는 EC2에 직접 MySQL을 구성하는 것보다 비용이 높습니다. 
> 
> 그러나 초기 팀에서 DB 설치·패치·백업·복구를 직접 운영하는 비용까지 고려하면 Managed Database를 사용하는 것이 적합하다고 판단했습니다.
> 
> 다만 초기 사용자와 가용성 요구가 낮으므로 Multi-AZ까지는 적용하지 않고 Single-AZ로 시작하여 비용을 제한했습니다.
> 

### 네트워크 기준

App EC2와 GPU EC2는 초기에는 Public Subnet에 배치하되 Security Group을 이용해 접근 범위를 제한했습니다.

GPU 서버의 AI API 포트는 인터넷 전체에 개방하지 않고 App Server에서 오는 요청만 허용합니다.

RDS는 Private DB Subnet에 배치하고 외부 인터넷에서 직접 접근할 수 없도록 했습니다.

---

## 4. 배포 빈도

초기 운영에서는 **정해진 주간 횟수보다, 테스트를 통과한 작은 변경을 수시로(일** 1-2회) **배포하는 방식**을 기본으로 했습니다. 

본 프로젝트는 짧은 MVP 개발 기간 동안 기능 개발, 통합, 피드백 반영이 빠르게 반복되고 GitHub Actions 기반 CI/CD를 구성하기 때문에 배포 자체를 수동 일정에 맞춰 모아서 진행할 필요가 적기 때문입니다. 

즉, 변경사항이 준비되면 **하루에도 여러 번 배포할 수 있도록 운영하며, 배포 횟수 자체에는 별도의 상한을 두지 않았습니다.**

또한, 배포는 GitHub Actions와 Docker를 통해 진행했습니다. 

이때 Nginx 기반 Blue/Green 배포를 적용하였고 신규 버전에서 문제가 발생하면 기존 버전으로 다시 전환하여 Rollback하도록 설계했습니다. 

---

## 5. 장애 허용 수준

**전자상거래 및 소매**시스템은 일반적으로 RTO 1시간 미만, RPO 15분 미만이 요구된다는 점을 근거로 우리 서비스 목표치도 동일하게 산정했습니다.

| 기업·플랫폼 | 공개 목표 |
| --- | --- |
| **29CM** | **99.85%** |
| **VTEX** | **월 99.7%** |
| **commercetools Standard** | **월 99.9%** |
| **commercetools Premium** | **월 99.99%** |

가용성 또한 통상적인 커머스 기업들이 채택하는 가용성 목표 및 aws 에서 제시하는 기준을 기반으로 99.95%로 산정했습다. 

따라서,

- **가용성 목표: 99.95%**
    - 월간 허용 중단시간 약 **21분 36초**
- **RTO: 1시간 미만**
    - 장애 발생 후 1시간 이내 서비스 복구 목표
- **RPO: 15분 미만**
    - 복구 시 허용 가능한 데이터 손실 범위를 15분 이내로 제한

또한, 초기에는 하루 1~2회 수준의 수시 배포를 고려했으므로 

평일에만 배포한다고 생각하고 월 20~40회 배포를 가정했습니다. Blue/Green 전환 과정에서는 최대 5초의 중단이 발생한다고 가정하여 

- 월 20회 배포: 약 **1분 40초**
- 월 40회 배포: 약 **3분 20초**

의 중단시간이 발생할 것으로 예상되었습니다. 이를 환산하면 

5초 기준 으로 1분 40초 (**99.99614%) ~**3분 20초(**99.99228%) 가용성이 확보되어** 서버 장애를 대비한 버퍼를 확보하면서 목표 가용성 99.95%를 충족할 수 있었습니다. 

장애별 허용 기준

| 장애 유형 | 사용자 영향 | 초기 허용 수준 | 대응 |
| --- | --- | --- | --- |
| 배포 실패 | 신규 버전 미반영 | 서비스 중단 최소화 | 기존 버전을 유지합니다. |
| 신규 버전 오류 | 일부 기능 오류 | 빠른 복구가 필요합니다. | 이전 버전으로 Rollback합니다. |
| GPU EC2 장애 | AI 추천 불가 | 부분 장애를 허용합니다. | 기본 추천으로 Fallback합니다. |
| App EC2 장애 | 전체 API 중단 | 일시적인 전체 장애를 허용합니다. | 재시작 또는 재배포합니다. |
| RDS 장애 | DB 의존 기능 중단 | 일시적인 전체 장애를 허용합니다. | RDS 복구 절차를 수행합니다. |
| 데이터 손실 | 회원·주문 데이터 유실 | 영구 손실을 최대한 방지합니다. | Backup / PITR을 활용합니다. |
| AZ 장애 | 전체 서비스 중단 가능 | 초기에는 위험을 수용합니다. | 성장 후 Multi-AZ를 적용합니다. |

### 배포 장애

배포는 팀이 직접 통제할 수 있는 영역이므로 **배포 자체로 인한 서비스 중단은 최대한 방지하였습니다.**

Nginx Blue/Green 방식으로 기존 버전을 유지한 상태에서 신규 버전을 실행하고, Health Check 성공 후 트래픽을 전환하였습니다.

또한, 신규 버전에 문제가 있으면 기존 버전으로 다시 전환하여 Rollback하도록 설계했습니다.

### AI 기능 장애

GPU 서버 장애가 전체 서비스 장애로 전파되지 않도록 합니다.

AI 서버가 정상적으로 응답하지 않으면 AI 추천 기능만 중단하거나 기본 랭킹·일반 추천으로 Fallback합니다.

로그인, 검색, 도서 상세, 장바구니, 주문과 같은 일반 기능은 계속 사용할 수 있도록 의존성을 분리합니다.

### App / DB 장애

초기에는 App EC2 1대와 RDS Single-AZ를 사용하므로 SPOF가 존재합니다.

따라서 현재 구조에서는 App EC2 또는 RDS 장애까지 완전한 무중단으로 대응하지는 않습니다.

초기 사용자 규모에서는 다중 App EC2와 RDS Multi-AZ의 비용을 바로 부담하기보다 **일시적인 인프라 장애 위험을 명시적으로 수용합니다.**

서비스 성장 후 가용성 요구가 높아지면 다음과 같이 확장합니다.

`App EC2 1대 → ALB + 다중 App EC2`

`RDS Single-AZ → RDS Multi-AZ`

### 데이터 장애

서비스 중단보다 회원·주문 등 영속 데이터의 손실을 더 엄격하게 관리합니다.

따라서 RDS의 Backup, Snapshot, PITR을 사용하여 복구 가능한 상태를 유지합니다.

또한 실제 복구 테스트를 통해 RTO와 RPO 목표를 충족할 수 있는지 확인합니다.

### 장애 정책 요약

- **가용성 목표:** 99.95%입니다.
- **RTO:** 1시간 미만입니다.
- **RPO:** 15분 미만입니다.
- **배포 장애:** Blue/Green과 Rollback으로 최소화합니다.
- **AI 장애:** 부분 장애로 격리합니다.
- **App / RDS 장애:** 초기에는 일시적인 중단을 허용합니다.
- **데이터 손실:** 최대한 방지합니다.
- **AZ 장애:** 초기에는 수용하고 성장 후 Multi-AZ를 적용합니다.

즉, 초기에는 **배포와 기능 장애의 영향을 최소화하면서 비용이 큰 Infrastructure HA는 제한적으로 적용합니다.**

서비스 규모와 장애 비용이 증가하면 App 다중화와 RDS Multi-AZ를 도입하여 가용성을 강화합니다.

---

## 6. 예상 인프라 비용

| 구성요소 | 초기 사양 | 선택 이유 | 월 예상 비용 |
| --- | --- | --- | --- |
| App EC2 | `t3.small` | Spring Boot, Docker, Nginx 등을 함께 실행할 메모리 여유를 고려합니다. | 약 $19 |
| App EBS | gp3 20GB | 애플리케이션 파일과 로그 저장용으로 사용합니다. | 약 $2~3 |
| GPU EC2 | 사양 미정 | 사용할 AI 모델의 VRAM 요구량과 추론 성능을 확인한 뒤 결정합니다. | 미정 |
| GPU EBS | gp3 30~50GB 예상 | 모델 및 실행 환경 저장용으로 사용합니다. | 약 $3~5 |
| RDS MySQL | `db.t4g.small` Single-AZ | 초기 트래픽에 충분한 성능을 확보하면서 DB 운영 부담을 줄입니다. | 약 $28~35 |
| RDS Storage | gp3 20GB | 초기 사용자 및 주문 데이터 규모를 고려한 최소 용량입니다. | 약 $2~3 |
| Route 53 | Hosted Zone | 도메인 관리에 사용합니다. | 약 $0.50 |
| S3 | 사용량 기반 | 이미지 및 파일을 App 서버와 분리하여 저장합니다. | 소액 예상 |
| CloudFront | 사용량 기반 | 이미지·정적 콘텐츠 전달에 사용합니다. | 소액 예상 |
| CloudWatch | 사용량 기반 | CPU, Memory, Error, DB 상태를 모니터링합니다. | 소액 예상 |

GPU EC2는 전체 비용에서 가장 큰 변수가 될 가능성이 있으므로 모델과 VRAM 요구사항을 확인한 뒤 최소 사양부터 사용합니다.

초기에는 GPU를 무조건 24시간 고사양으로 운영하지 않고 실제 AI 요청량과 운영 방식에 따라 가동 시간을 조절합니다.

초기 인프라 비용은 GPU 제외 월 약 7~9만 원 수준으로 예상합니다. 비용을 더 낮출 수는 있지만, App EC2와 RDS는 Spring Boot 및 MySQL 운영 안정성을 고려해 최소 사양보다 한 단계 여유 있는 사양을 선택합니다. 대신 Storage, 로그, CDN 등 사용량 기반 항목은 실제 사용량에 맞춰 최소화합니다.

---

## 7. 확장 기준

초기 구조를 단순하게 만드는 대신, 언제 다음 구조로 넘어갈지는 미리 정의합니다.

| 관측되는 문제 | 우선 대응 | 이후 확장 |
| --- | --- | --- |
| App CPU / Memory 부족 | 애플리케이션 최적화 | EC2 Scale-up |
| 10~20 RPS Test 실패 | 병목 구간 확인 | 필요 시 App 확장 |
| 단일 App 장애를 더 이상 허용할 수 없음 | 장애 비용 검토 | ALB + 다중 EC2 |
| DB Query 증가 | Query / Index 최적화 | Redis / Read Replica |
| DB 장애 중단을 허용할 수 없음 | 가용성 요구 재정의 | RDS Multi-AZ |
| GPU VRAM 부족 | 모델 최적화 | GPU Scale-up |
| GPU 요청 대기 증가 | Batch / Queue 검토 | GPU 서버 추가 |
| 트래픽 편차 증가 | Peak 패턴 측정 | Auto Scaling |

확장의 기준은 단순히 "사용자가 많아졌다"가 아니라 **CPU, Memory, Latency, Error Rate, DB Query, GPU 대기시간, 장애 비용 등 실제 관측 가능한 지표**로 판단합니다.

---

## 8. 최종 기준

| 항목 | 초기 기준 | 근거 수준 |
| --- | --- | --- |
| 초기 사용자 | 약 136명 | Planning Baseline |
| MAU | 약 20명 | 가정 기반 계산 |
| DAU | 약 5명 | 외부 벤치마크 기반 계산 |
| 운영 Peak | 약 0.02 RPS | Planning Reference |
| Capacity Test | 10~20 RPS | Test Scenario |
| App Server | EC2 `t3.small` 1대 | 초기 실행 환경 및 처리량 기준 |
| AI Server | GPU EC2 1대, 사양 미정 | 모델 VRAM / 추론 성능 확인 후 결정 |
| Database | RDS MySQL `db.t4g.small` Single-AZ | 관리 편의 + 초기 비용 |
| Network | Custom VPC + Public / Private Subnet | App / DB 접근 분리 |
| 배포 빈도 | 검증된 변경사항 수시 배포 | CI/CD 기반 Planning Decision |
| 배포 전략 | Nginx Blue/Green | 배포 중단 최소화 |
| 장애 정책 | 배포 장애 최소화 / AI 부분 장애 격리 / Infrastructure SPOF 일부 수용 | 초기 Trade-off |
| 기본 인프라 비용 | GPU 제외 월 약 7~9만 원 | 현재 선택 사양 기준 |
| GPU 비용 | 미정 | 모델 및 운영시간 확정 후 산정 |
| 전체 예상 비용 | GPU 사양 확정 후 재산정 | 변동비 포함 필요 |

---

## 초기 설계의 핵심 판단

현재 서비스는 사용자와 트래픽이 작은 초기 MVP이므로 **대규모 트래픽 처리를 위한 복잡한 아키텍처보다 단순한 구조와 빠른 운영을 우선합니다.**

그러나 단순하게 구성한다는 것이 장애나 확장을 고려하지 않는다는 의미는 아닙니다.

초기에는:

`단일 App + 단일 GPU + Single-AZ RDS`

로 시작하고,

실제 운영에서 수집한:

`RPS / Latency / Error Rate / CPU / Memory / DB Query / GPU Usage / 장애 빈도`

를 기준으로 병목과 가용성 요구가 확인되는 시점에 필요한 구성요소를 단계적으로 추가합니다.

즉, **현재 문제를 해결하는 데 필요한 만큼만 구성하고 다음 단계로 넘어가는 조건을 미리 정의하는 것**을 초기 클라우드 설계의 기준으로 합니다.

---


