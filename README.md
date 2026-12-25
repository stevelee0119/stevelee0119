# Steve

**법률가 · 법률·국방·한글(HWP) 실무 자동화 오픈소스 개발**  
*Korean Legal Professional building open-source LegalTech, Defense Intelligence & HWP document tools*

법률·국방·공공 분야 실무에서 반복되는 문서 검증, 영문 자료의 한글(HWPX) 변환, 분실 문서 암호 복구, 일일 법령·판례·학술 브리핑을 직접 해결하기 위해 도구를 만들고 공개합니다.

### 설계 원칙

- **공식 출처와 결정론적 검증 우선** — AI에게 막연한 요약을 맡기지 않고 국가법령정보 등 공식 API·파서·규칙 엔진으로 먼저 대조합니다.
- **로컬 처리와 개인정보 보호** — 민감한 서면·문서·암호는 기기 밖으로 보내지 않거나 개인정보를 가린 뒤에만 외부 모델을 호출합니다.
- **서버 유지비 없는 자동화** — 로컬 데스크톱이나 GitHub Actions 예약 실행만으로 매일 무인 동작하도록 구성합니다.

---

## 공개 프로젝트 (Open-Source Projects)

| 프로젝트 | 무엇을 해결하나 | 바로 써보기 / 문서 | 주요 기술 |
|---|---|---|---|
| **[ACASia_LAW](https://github.com/stevelee0119/ACASia_LAW)**<br>법률 서면 검증 작업 공간 | 준비서면·소장·진술서의 **가짜 판례·없는 조문 인용**, 날짜·진술·증거 모순, 문서 내 은닉 AI 지시문(Prompt Injection)을 공식 출처 대조 + 3대 AI 교차검증으로 점검 | [웹 데모](https://verify-acas-law.onrender.com) · [체험 예시](https://github.com/stevelee0119/ACASia_LAW/blob/main/docs/%EC%B2%B4%ED%97%98_%EC%98%88%EC%8B%9C%EA%B2%80%EC%A6%9D.md) · [English](https://github.com/stevelee0119/ACASia_LAW/blob/main/README.en.md) | `Python` · 국가법령정보 API · PII 비식별화 · GPT/Claude/Gemini |
| **[translatepdf_v2](https://github.com/stevelee0119/translatepdf_v2)**<br>영문 PDF → 한글(HWPX) 변환·번역기 | 영문 논문·교범 PDF를 **표 구조까지 살린 편집 가능한 한/글(`hwpx`)·Word(`docx`)**로 변환하고 오프라인 로컬 번역본(영한 병기 지원)까지 생성 | [Windows 설치파일](https://github.com/stevelee0119/translatepdf_v2/releases) · [웹 체험](https://pdf-hwpx-converter.onrender.com) | `Python` · `PySide6` · `PaddleOCR` · `opus-mt` / `NLLB-200` |
| **[newsletter_v2](https://github.com/stevelee0119/newsletter_v2)**<br>국방·법무 일간 뉴스 브리핑 | 171개 키워드 뉴스 수집 → 3단계 중복·과거 기사 제거 → 원문 발행일 이중 검증 → 섹션 분류·조판 → 매일 아침 텔레그램 자동 발송 | [웹 아카이브](https://stevelee0119.github.io/newsletter_v2/) · [RSS 피드](https://stevelee0119.github.io/newsletter_v2/feed.xml) · [3분 시작 템플릿](https://github.com/stevelee0119/newsletter_v2-starter) | `Python` · `GitHub Actions` (`@v1`) · `Gemini` · `Telegram Bot` |
| **[Collecting_resources](https://github.com/stevelee0119/Collecting_resources)**<br>공공·학술 공개자료 자동 리서치 | 정부·사법·연구기관과 오픈액세스 학술 DB(KCI·Crossref·OpenAlex·arXiv 등)를 **공식 API·OAI-PMH·RSS로만** 매일 수집·중복 제거·요약해 메일로 발송 | [사양서(PRD)](https://github.com/stevelee0119/Collecting_resources/blob/main/PRD.md) | `Python` · `OAI-PMH` · `SQLite FTS5` · `Unpaywall` |
| **[hangul_decoder](https://github.com/stevelee0119/hangul_decoder)**<br>HWP / HWPX 분실 열기암호 복구 | 본인 권한 한글 문서(`.hwp`/`.hwpx`)의 분실 암호를 로컬에서 복구 — 단일 HTML 브라우저 도구, 모바일 `.hwp` DES-ECB 역설계, 두벌식 한글 18,000단어 사전 | [웹 도구 바로 실행](https://stevelee0119.github.io/hangul_decoder/web/) · [암호화 알고리즘 분석](https://github.com/stevelee0119/hangul_decoder/blob/main/ALGORITHM.md) | `Python` · `C (AES-NI)` · `JavaScript` (로컬 전용) |

---

## English Overview

I am a legal professional in South Korea building practical open-source software for **legal document verification, defense/legal intelligence, and Korean HWP/HWPX document workflows**:

- **[ACASia_LAW](https://github.com/stevelee0119/ACASia_LAW)** ([English README](https://github.com/stevelee0119/ACASia_LAW/blob/main/README.en.md)) — Legal brief verification workspace that detects hallucinated case/statute citations against official Korean law APIs, flags factual/timeline contradictions across exhibits, strips PII before multi-LLM cross-checking, and inspects documents for hidden prompt injections.
- **[translatepdf_v2](https://github.com/stevelee0119/translatepdf_v2)** — Offline Windows desktop app (`PySide6` + `PaddleOCR` + local `CTranslate2` / `NLLB-200`) that converts English academic/technical PDFs—preserving complex table layouts—into editable Korean **HWPX** and **DOCX** files with bilingual side-by-side translation.
- **[newsletter_v2](https://github.com/stevelee0119/newsletter_v2)** ([Web Archive & RSS](https://stevelee0119.github.io/newsletter_v2/) · [Starter Template](https://github.com/stevelee0119/newsletter_v2-starter)) — Serverless daily Korean defense & legal news briefing pipeline on GitHub Actions (`@v1` reusable workflow) with multi-stage deduplication, strict source-page publication timestamp verification, and Telegram delivery.
- **[Collecting_resources](https://github.com/stevelee0119/Collecting_resources)** — Standards-compliant daily research harvester using official APIs, OAI-PMH, and RSS (Crossref, OpenAlex, arXiv, DOAJ, Zenodo, KCI) with DOI/SHA-256 deduplication and HTML email briefings.
- **[hangul_decoder](https://github.com/stevelee0119/hangul_decoder)** ([Web App](https://stevelee0119.github.io/hangul_decoder/web/)) — Local-only lost password recovery toolkit (CLI, Tkinter GUI with C/AES-NI acceleration, and zero-install single-file browser app) for authorized `.hwp` and `.hwpx` documents, featuring reverse-engineered mobile HWP DES-ECB KDF documentation and an 18k Korean Dubeolsik keystroke dictionary.
