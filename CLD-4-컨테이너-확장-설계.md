> 🚧 작성중 · 담당 미정 · 수정 2026-09-21 · 하위 문서 6개 (사이드바) · 원본 [4단계.-컨테이너-기반-서비스-확장-및-운영-자동화-설계](https://github.com/100-hours-a-week/KTB4-13th-wiki/wiki/4%EB%8B%A8%EA%B3%84.-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88-%EA%B8%B0%EB%B0%98-%EC%84%9C%EB%B9%84%EC%8A%A4-%ED%99%95%EC%9E%A5-%EB%B0%8F-%EC%9A%B4%EC%98%81-%EC%9E%90%EB%8F%99%ED%99%94-%EC%84%A4%EA%B3%84)


**요약** 컨테이너 기반 서비스 확장 및 운영 자동화 설계의 상위 구조를 정리한다.

## 4단계 - 컨테이너 기반 서비스 확장 및 운영 자동화 설계

북적북적 V2는 자연어 추천, 이미지 도서 인식, 리뷰와 나의 도서관 기능이 추가된 상황을 기준으로 설계한다.



### 설계 문서

#### 1. 현재 서비스의 성장 상황과 기존 인프라 한계

V2의 사용자 흐름과 요청량을 바탕으로 장기적인 사용자 및 트래픽 증가를 산정한다.

현재 App EC2와 AI EC2가 각각 한 대인 구조에서 발생할 수 있는 자원 경합, 배포 중단, 장애 복구와 다중 서버 운영의 한계를 정의한다.

AWS·GCP·Azure의 확장 기능, 비용과 마이그레이션 지원을 비교하고, 기존 운영 구조와 이전 비용을 고려하여 AWS를 유지한다.

- [1-1. 현재 서비스의 성장 상황](CLD-4-현재-서비스의-성장-상황)
  - [북적북적 V2 예상 매출](https://github.com/100-hours-a-week/KTB4-13th-wiki/wiki/%EB%B6%81%EC%A0%81%EB%B6%81%EC%A0%81-V2-%EC%98%88%EC%83%81-%EB%A7%A4%EC%B6%9C)
- [1-2. 기존 인프라 한계](CLD-4-기존-인프라-한계)

---
> ✏️ 이 페이지는 레포 [docs/cld/4-container-expansion/overview.md](https://github.com/100-hours-a-week/KTB4-13th-wiki/blob/main/docs/cld/4-container-expansion/overview.md)에서 수정한다. 위키에서 직접 고치면 다음 반영 때 덮어써진다.
