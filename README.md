# Jin Hee Won

**Frontend & AI Developer** · 한동대학교 컴퓨터공학

AI가 찾은 자료나 센서가 수집한 데이터를 사용자가 이해하고 활용할 수 있는 웹 서비스를 만듭니다.  
React와 Next.js로 화면을 만들고, Python과 LangGraph로 AI 에이전트를 설계합니다.

## 대표 프로젝트

### [Get(it)Done](https://github.com/JinHeeWond/agent) · AI 리서치 에이전트

여러 AI 모델을 한곳에서 사용하는 생산성 플랫폼에서 **자료 검색부터 답변 검토까지 담당하는 에이전트**를 설계했습니다.

- **대화 흐름** — 요청이 모호하면 먼저 질문하고, 검색 계획을 세워 한국어와 영어로 자료를 찾도록 구현했습니다.
- **반복 제어** — 이미 했던 질문을 감지하고 초안 수정 횟수를 제한해 같은 작업이 반복되는 문제를 줄였습니다.
- **품질 검증** — 외부 API 없이 실행되는 테스트 21개를 작성하고, 에이전트가 초안을 검토하기 전후의 답변 품질을 비교하는 평가 도구를 만들었습니다.

`Python` `LangGraph` `LangChain` · [코드와 설계 기록 ↗](https://github.com/JinHeeWond/agent)

### [SleepLab](https://github.com/JinHeeWond/sleep-dashboard) · 수면 자세 분석 대시보드

Azure Kinect로 측정한 수면 자세를 확인하는 대시보드에서 **로그인과 사용자별 기록 화면**을 구현했습니다.

- **데이터 연동** — 무작위로 자세를 보여주던 시뮬레이터를 교체해 로그인한 사용자의 실제 측정 기록을 3초마다 조회하도록 했습니다.
- **화면 설계** — 첫 기록이 도착하기 전에는 수신 대기 상태를 표시하고, 새 기록이 들어오면 자세·통계·이벤트 목록을 함께 갱신합니다.
- **동작 검증** — 계정별 조회와 일시 정지 후 도착한 응답 처리 등 네 가지 시나리오를 테스트했습니다.

`Next.js` `TypeScript` `Supabase` · [구현 내역 ↗](https://github.com/JinHeeWond/sleep-dashboard/commit/c0ce671b9757dc8d322b4c4ca5ba441abad93437) · [테스트 ↗](https://github.com/JinHeeWond/sleep-dashboard#기록-화면-테스트)

## 그 밖의 프로젝트

| 프로젝트 | 맡은 작업 | 주요 기술 |
| --- | --- | --- |
| [어울림](https://github.com/LikeLionHGU/TaxiDriver_Front) | 수산물 실시간 경매 현황과 입찰 화면 구현 | React, JavaScript |
| [Bookgie](https://github.com/LikeLionHGU/GIGGAL_Front) | 독서 진행률 시각화와 독서 몰입을 돕는 화면 설계 | React, JavaScript |
| [Task API](https://github.com/JinHeeWond/task-api) | 할 일 관리 API와 완료 여부 필터 구현, Render 배포 | Spring Boot, Docker |

## 수상 및 선정

| 일자 | 수상 및 선정 내역 | 프로젝트 |
| --- | --- | --- |
| 2026.06 | 한동대학교 캡스톤 페스티벌 **최우수상** | Get(it)Done |
| 2026.05 | 한동대학교 SW중심대학 에세이 공모전 **최우수상** | — |
| 2026.04 | 이화여자대학교 Tex-Corps · POSTECH 이노테크 지원사업 선정 | Get(it)Done |
| 2025.11 | 한동대학교 SW창업경진대회 **우수상** | Get(it)Done |
| 2025.11 | 한동 SW페스티벌 **장려상** | Bookgie |
| 2025.08 | 멋쟁이사자처럼 13기 중앙해커톤 **최우수상** | 어울림 |

## 연구 및 활동

- **IWL 파트너스 · JOG Foot Care Project** (2026.07–2026.12)  
  보행 데이터와 3D 발 모델링 데이터를 연결하는 연구에 참여했습니다.
- **벤쳐러스 IT창업학회** (2025.07–2026.06)  
  Get(it)Done의 AI 에이전트를 설계하고 모델별 응답 품질을 평가했습니다.
- **DATA VENTURE 문제해결 Challenge** (2025.09–2025.11)  
  기업 데이터를 활용한 개발 프로젝트에 참여하고 AWS AI & Cloud 과정을 이수했습니다.
- **멋쟁이사자처럼 13기 프론트엔드** (2024.12–2025.09)  
  중앙해커톤과 홀리데이 해커톤에서 어울림과 Bookgie의 프론트엔드를 개발했습니다.
