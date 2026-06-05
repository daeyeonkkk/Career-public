# 김대연 Public Career Index

이 저장소는 공개 가능한 프로젝트와 커리어 서사를 한곳에 모은 index repo입니다. 자기소개서 원문, 회사별 지원 전략, 증빙 자료, private feedback, 민감한 개인 정보는 `Career-private`에서 관리합니다.

## 한 줄 소개

AI 기능을 데모에서 끝내지 않고, backend contract, runtime orchestration, 검증 evidence, 운영 문서까지 연결해 실제 제품 흐름으로 만드는 개발자입니다.

제가 반복해서 다뤄온 문제는 다음과 같습니다.

- 모델이나 API를 "호출"하는 것에서 멈추지 않고, 실패/검수/재시도/운영 경계를 설계하기
- 사용자가 이해하는 product model과 내부 engine model을 분리하기
- 빠른 프로토타입 이후에도 이어받을 수 있는 문서, 테스트, release gate 남기기
- FE/BE/AI runtime/infra 사이의 계약을 작게 나누고 검증 가능하게 만들기

## 핵심 포지션

| 축 | 설명 |
| --- | --- |
| 기본 직무 | AI 에이전트 백엔드, AI 응용 백엔드, 백엔드/서비스 엔지니어링 |
| 강점 | 모델 호출을 권한, 상태, 스트리밍, 원격 실행, 실패 복구 기준 안에서 끝까지 이어지게 만드는 일 |
| 주력 기술 | Python/FastAPI, TypeScript/React, Java/Spring Boot, Django REST Framework, Kafka, Redis, SSE, Docker |
| 보조 강점 | 제품 화면과 backend contract를 함께 이해하고, public/private 경계를 관리하는 문서화 역량 |

## repo를 읽는 순서

1. **Theseus**: AI agent backend와 비동기 상태 흐름의 대표 근거입니다.
2. **DreamCatcher**: AI workflow를 제품/runtime/release gate로 묶은 개인 프로젝트입니다.
3. **GigaStudy**: 음악 도메인 이벤트 모델링과 AI 기능 검증 기준의 근거입니다.
4. **SARVIS / MonET / FINAI**: SSAFY 팀 프로젝트에서 맡은 역할, 협업, 운영, 풀스택 기여를 보여주는 보조 근거입니다.

## 공개 프로젝트 맵

| 프로젝트 | 공개 repo | 공개 범위 | 핵심 키워드 |
| --- | --- | --- | --- |
| DreamCatcher | https://github.com/daeyeonkkk/DreamCatcher | 공개 가능한 full-stack source snapshot | AI photo studio, ComfyUI, RunPod, quality gate |
| GigaStudy | https://github.com/daeyeonkkk/GigaStudy | 공개 가능한 full-stack source snapshot | a cappella studio, timeline, pitch/rhythm scoring |
| SARVIS | https://github.com/daeyeonkkk/SARVIS | README + 실제 파일명 skeleton | AIoT, React Native, Django, Jetson, WebSocket |
| FINAI | https://github.com/daeyeonkkk/FINAI | 공개 가능한 source snapshot | 금융상품 추천, Django REST, Vue, AI recommendation |
| MonET | https://github.com/daeyeonkkk/MonET | README + 실제 파일명 skeleton | Unity Web game, Spring Boot, financial education |
| Theseus | https://github.com/daeyeonkkk/Theseus | README + 실제 파일명 skeleton | agentic platform, Spring, FastAPI, Kafka, RAG |

## 프로젝트별 포지셔닝

### DreamCatcher

개인용 프로 사진 편집 Studio입니다. ComfyUI를 직접 노출하지 않고, Studio UI와 FastAPI backend가 RunPod GPU 환경, seed workflow, model readiness, quality evidence, delivery package를 조율합니다.

강조하고 싶은 지점은 AI 이미지 생성 기능 자체보다, 모델 준비 상태와 배포 산출물을 검증 가능한 운영 흐름으로 묶었다는 점입니다.

### GigaStudy

6성부 아카펠라 편곡과 연습을 위한 shared timeline studio입니다. 녹음, 파일 업로드, MIDI/MusicXML/PDF import, AI generation 결과를 모두 `Studio -> Track -> Region -> PitchEvent` 모델로 정리합니다.

강조하고 싶은 지점은 복잡한 음악 데이터를 사용자에게 보이는 하나의 product truth로 통합하고, 연습/채점/report까지 이어지는 흐름을 설계한 점입니다.

### SARVIS

얼굴/음성 인식 기반 AIoT 스마트 모니터링 프로젝트입니다. 모바일 앱, Django/Channels backend, Jetson edge AI, robot arm 제어가 연결된 구조입니다.

SSAFY 정책과 팀 소스 보호를 위해 공개 repo에는 내부 코드 대신 실제 원본 파일명 skeleton과 README만 제공합니다.

### FINAI

금융감독원 공개 데이터를 기반으로 예금/적금/전세자금대출을 비교하고, 사용자 목적과 자산 정보를 반영해 금융상품을 추천하는 서비스입니다. Django REST backend와 Vue frontend로 구현했습니다.

강조하고 싶은 지점은 단순 상품 목록이 아니라 가입 상태, 예상 수령액, 사용자 목적 기반 추천을 함께 다룬 점입니다.

### MonET

Unity Web 기반 금융 교육 러닝 게임입니다. 금융 퀴즈를 별도 학습 화면에 두지 않고, 달리기/전투/보상/성장 루프 안에 넣어 학습 경험을 게임 진행과 연결했습니다.

SSAFY 정책과 팀 소스 보호를 위해 공개 repo에는 내부 코드 대신 실제 원본 파일명 skeleton과 README만 제공합니다.

### Theseus

agentic development platform을 목표로 한 프로젝트입니다. Spring API server, FastAPI AI core, Kafka event flow, Redis/PostgreSQL/pgvector 기반 상태 관리, RAG/tool planning 구조를 분리했습니다.

SSAFY 정책과 팀 소스 보호를 위해 공개 repo에는 내부 코드 대신 실제 원본 파일명 skeleton과 README만 제공합니다.

## 공개하지 않는 자료

다음 자료는 public repo에 올리지 않습니다.

- 자기소개서 원문, 회사별 지원 전략, private coaching note
- 성적, 자격, 개인정보, 증빙 PDF, 제출용 문서
- live secret, token, credential, 배포 key
- 팀 프로젝트의 비공개 구현 코드와 private history

public repo는 검증 가능한 프로젝트 소개와 공개 가능한 source/spec을 중심으로 관리합니다.
