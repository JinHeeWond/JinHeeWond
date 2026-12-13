<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark-v4.svg">
  <img alt="Jin Hee Won" src="assets/banner-light-v4.svg" width="100%">
</picture>

[![Typing SVG](https://readme-typing-svg.demolab.com/?font=Fira+Code&size=18&pause=1200&color=F0883E&center=true&vCenter=true&width=640&lines=Computer+Engineering+%40+Handong+Global+University;React+%2F+Next.js+%2F+TypeScript+Frontend;LangChain+%2F+LangGraph+%2F+RAG+AI+Services;3x+Grand+Prize+Winner+%F0%9F%8F%86)](https://github.com/JinHeeWond)

I build services that solve real user problems with data and technology.  
Interested in AI-powered service development and systems designed around real-world workflows.

</div>

### 🚀 Get(it)Done · Research Agent

- **설계** · LangGraph 중앙 라우터로 요청 명확화 → 계획 → 검색 → 초안 → 답변 검토를 연결했습니다. 질문 중복 감지와 재작업 횟수 상한도 구현했습니다.
- **검증** · 외부 API 없이 실행되는 테스트 21개를 추가하고, 발견한 버그 2건을 회귀 테스트로 남겼습니다. 답변 검토 전후의 품질을 비교하는 평가 스크립트도 작성했습니다.

[코드와 설계 기록 보기 →](https://github.com/JinHeeWond/agent)

### 🌙 SleepLab · 수면 자세 분석 대시보드

- **내가 맡은 부분** · Next.js 대시보드에 Supabase 로그인과 Kinect/Python 수면 자세 로그를 연결했습니다. 기록 화면의 무작위 시뮬레이터를 로그인 계정의 새 로그를 3초마다 조회하는 방식으로 교체했습니다.
- **데이터 수신 상태** · 새 로그가 들어오면 자세·집계·이벤트 목록을 갱신하고, 아직 들어온 로그가 없으면 수신 대기 상태를 표시하도록 구현했습니다.
- **검증** · 모의 Supabase 응답으로 계정별 3초 조회, 수신 대기, 자세·집계·이벤트 갱신, 일시 정지 후 응답 무시를 확인했습니다. [기록 화면 테스트 4개 통과 →](https://github.com/JinHeeWond/sleep-dashboard#기록-화면-테스트)

[저장소 보기 →](https://github.com/JinHeeWond/sleep-dashboard) · [기록 화면 연동 변경 보기 →](https://github.com/JinHeeWond/sleep-dashboard/commit/c0ce671b9757dc8d322b4c4ca5ba441abad93437)

<br/>

## 🏆 Awards & Honors

<div align="center">

| | 일자 | 수상 / 선정 | 주관 | 관련 프로젝트 |
|:---:|:---:|:---|:---|:---|
| 🥇 | 2026.06 | **2026-1학기 캡스톤 페스티벌 최우수상** | 한동대학교 | [Get(it)Done](#-getitdone) |
| 🥇 | 2026.05 | **SW중심대학 에세이 공모전 최우수상** | 한동대학교 | — |
| 🥇 | 2025.08 | **멋쟁이사자처럼 13기 중앙해커톤 최우수상** | 멋쟁이사자처럼대학 | [어울림](#-어울림) |
| 🥈 | 2025.11 | **2025 SW창업경진대회 우수상** | 한동대학교 | [Get(it)Done](#-getitdone) |
| 🥉 | 2025.11 | **한동 SW페스티벌 장려상** | 한동대학교 | [Bookgie](#-bookgie) |
| 🎯 | 2026.04 | **2026 Tex-Corps 지원사업 선정** | 이화여자대학교 | [Get(it)Done](#-getitdone) |
| 🎯 | 2026.04 | **이노테크 지원사업 선정** | POSTECH | [Get(it)Done](#-getitdone) |

</div>

<br/>

## ✨ Featured Projects

### 🚀 Get(it)Done
**멀티모델 AI 챗봇 · 생산성 플랫폼** &nbsp; `2025.07 ~ 2026.06` &nbsp; 벤쳐러스 캡스톤(AI Campus)

> 🥇 캡스톤 페스티벌 최우수상 &nbsp;·&nbsp; 🥈 SW창업경진대회 우수상 &nbsp;·&nbsp; 🎯 Tex-Corps / 이노테크 지원사업 선정

Claude·GPT·Gemini 등 여러 AI 모델을 하나의 인터페이스에서 전환해 쓰는 멀티모델 AI 플랫폼입니다.
대화를 넘어 코드·문서·스프레드시트·이미지까지 생성·편집할 수 있는 생산성 서비스로 설계했습니다.

- **[AI Agent 아키텍처 설계](https://github.com/JinHeeWond/agent)** — LangGraph Central Router 에이전트(명확화 질문 → 계획 → 한/영 검색 → 초안 → 자기 비평) 직접 설계, 루프 상한·질문 중복 감지·컨텍스트 요약으로 무한 루프와 토큰 초과 해결, 테스트 21개·리플렉션 전후 품질 평가 구축
- **AI 응답 품질 평가 프레임워크 구축** — 모델별 응답을 정확도·일관성·맥락 유지 기준으로 비교 평가, 품질 기준 수립
- **인증·DB 설계** — Firebase·Supabase 기반 인증 및 벡터 검색 데이터 흐름 설계

`Next.js` `FastAPI` `LangChain` `LangGraph` `RAG` `Supabase`

[🤖 AI Agent 코드 · 설계 기록 보기 →](https://github.com/JinHeeWond/agent)

---

### 🐟 어울림
**수산물 온라인 경매 플랫폼** &nbsp; `2025.08` &nbsp; 멋쟁이사자처럼 13기 중앙해커톤

> 🥇 멋쟁이사자처럼 대학 중앙해커톤 최우수상

수산물 거래 과정을 효율적으로 연결하기 위한 온라인 경매 서비스입니다.
실시간 경매 화면 UI와 입찰 인터페이스를 구현하며, 복잡한 인터랙션에서도 가독성과 편의성을 유지하는 화면 설계에 집중했습니다.

`React` `JavaScript` `Frontend`

[Repository →](https://github.com/LikeLionHGU/TaxiDriver_Front)

---

### 📚 Bookgie
**독서 몰입력 향상 서비스** &nbsp; 멋쟁이사자처럼 홀리데이 해커톤

> 🥉 한동 SW페스티벌 장려상

독서 몰입력 저하 문제를 해결하기 위한 서비스의 프론트엔드를 담당했습니다.
독서 진행률 시각화와 몰입도 향상 기능을 설계하며 실제 사용자 흐름을 고려한 UI/UX를 구현했습니다.

`React` `JavaScript` `Frontend`

[Repository →](https://github.com/LikeLionHGU/GIGGAL_Front)

---

### 🛌 SleepLab
**AI 기반 수면 자세 분석 대시보드**

Azure Kinect로 수집한 수면 자세 데이터를 사용자별로 조회하고 시각화하는 웹 대시보드입니다.

`Next.js` `TypeScript` `Supabase` `Azure Kinect`

[Repository →](https://github.com/JinHeeWond/sleep-dashboard)

---

### ✅ Task API
**Task Management REST API**

할 일 등록·조회·수정·삭제와 입력 검증, 완료 여부 필터를 구현하고 Docker와 Render로 배포했습니다.

`Java` `Spring Boot` `Docker` `Render`

[Repository →](https://github.com/JinHeeWond/task-api)

<br/>

## 🧭 Activities

| 기간 | 활동 | 역할 |
|:---|:---|:---|
| 2026.07 ~ 2026.12 | **IWL 파트너스 · JOG Foot Care Project** | Physical AI Researcher & 3D Modeling Engineer — 보행 데이터와 3D 발 모델링 데이터 연계 연구 |
| 2025.09 ~ 2025.11 | **2025 DATA VENTURE 문제해결 Challenge** (서울대 빅데이터 혁신융합대학사업단) | 기업 데이터 기반 개발 프로젝트, AWS AI & Cloud 과정 이수 |
| 2025.07 ~ 2026.06 | **벤쳐러스 IT창업학회** | Get(it)Done 캡스톤 — AI Agent 설계, 응답 품질 평가 |
| 2024.12 ~ 2025.09 | **멋쟁이사자처럼 13기 프론트엔드** | 중앙해커톤·홀리데이 해커톤·아이디어톤 참여 |

<br/>

## 🛠 Tech Stack

<div align="center">

**Frontend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)

**AI · LLM**

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-4F8EF7?style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)

**Backend · Data**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

**Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)

</div>

<br/>

## 📊 GitHub Stats

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=JinHeeWond&show_icons=true&hide=stars&hide_rank=true&theme=github_dark&hide_border=true&title_color=F0883E&icon_color=F0883E">
  <img alt="GitHub Stats" src="https://github-readme-stats.vercel.app/api?username=JinHeeWond&show_icons=true&hide=stars&hide_rank=true&hide_border=true&title_color=F0883E&icon_color=F0883E">
</picture>

</div>

<br/>

<div align="center"><sub>Thanks for visiting 🙂</sub></div>
