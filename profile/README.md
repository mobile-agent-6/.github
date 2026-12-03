# 너만의 비서

**온디바이스 AI 기반 물류창고 작업 일정 관리 비서**

한성대학교 컴퓨터공학부  
2026학년도 2학기 모바일시스템응용프로젝트 8분반 6팀

![Release](https://img.shields.io/badge/Release-v1.0.0-238636?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-iOS-000000?style=flat-square&logo=apple)
![On-device AI](https://img.shields.io/badge/On--device-AI-615CED?style=flat-square)
![Orange Pi](https://img.shields.io/badge/Orange_Pi-5_Plus-F15A24?style=flat-square)

---

## 프로젝트 소개

**너만의 비서**는 물류창고 작업자가 텍스트와 음성을 활용하여 업무 일정을 효율적으로 관리할 수 있도록 지원하는 온디바이스 AI 기반 모바일 서비스입니다.

장갑을 착용하거나 물품을 운반하는 상황에서는 음성으로, 주변 소음이 크거나 음성 입력이 어려운 상황에서는 텍스트로 일정을 관리할 수 있습니다.

Orange Pi 5 Plus에서 자연어 해석, 음성 인식(STT), 음성 합성(TTS) 및 일정 데이터 저장을 수행하여 외부 클라우드 AI 서비스에 대한 의존도를 낮췄습니다.

### 프로젝트 목표

- 물류창고 작업 환경에 적합한 텍스트·음성 기반 일정 관리
- 멀티턴 대화를 통한 자연스러운 일정 요청 및 정보 보완
- 사용자 승인과 요청 복구를 통한 안전한 일정 처리
- Orange Pi 기반 온디바이스 AI 시스템 구현

---

## 팀 소개

<table>
  <tr>
    <td align="center" width="180">
      <a href="https://github.com/Park-Youngho">
        <img src="https://github.com/Park-Youngho.png" width="96" height="96" alt="박영호" />
      </a>
      <br />
      <strong>박영호</strong>
      <br />
      <sub>AI / On-device</sub>
      <br />
      <a href="https://github.com/Park-Youngho">@Park-Youngho</a>
    </td>
    <td align="center" width="180">
      <a href="https://github.com/uiuuoq">
        <img src="https://github.com/uiuuoq.png" width="96" height="96" alt="홍보민" />
      </a>
      <br />
      <strong>홍보민</strong>
      <br />
      <sub>Frontend</sub>
      <br />
      <a href="https://github.com/uiuuoq">@uiuuoq</a>
    </td>
    <td align="center" width="180">
      <a href="https://github.com/nYeonG4001">
        <img src="https://github.com/nYeonG4001.png" width="96" height="96" alt="박하영" />
      </a>
      <br />
      <strong>박하영</strong>
      <br />
      <sub>Backend</sub>
      <br />
      <a href="https://github.com/nYeonG4001">@nYeonG4001</a>
    </td>
    <td align="center" width="180">
      <a href="https://github.com/colin718">
        <img src="https://github.com/colin718.png" width="96" height="96" alt="유재훈" />
      </a>
      <br />
      <strong>유재훈</strong>
      <br />
      <sub>AI / LLM</sub>
      <br />
      <a href="https://github.com/colin718">@colin718</a>
    </td>
    <td align="center" width="180">
      <a href="https://github.com/th8172">
        <img src="https://github.com/th8172.png" width="96" height="96" alt="안태환" />
      </a>
      <br />
      <strong>안태환</strong>
      <br />
      <sub>Planning / Docs</sub>
      <br />
      <a href="https://github.com/th8172">@th8172</a>
    </td>
  </tr>
</table>

| 이름 | 담당 분야 | 주요 역할 |
| --- | --- | --- |
| 박영호 | AI / On-device | 학습 데이터셋 구축, STT/TTS 구현, Orange Pi 환경 구성 및 배포 |
| 홍보민 | Frontend | 모바일 앱 개발, UI/UX, 상태 관리, API 연동, 음성 입출력, 요청 복구 및 실기기 검증 |
| 박하영 | Backend | 백엔드 API 개발, DB 설계, 일정 및 대화 처리, 모델 출력 검증 |
| 유재훈 | AI / LLM | 모델 학습, 학습 데이터 구성, 모델 평가, 후처리 최적화 및 RKLLM 변환 |
| 안태환 | Planning / Docs | 프로젝트 기획, 발표자료, 주간 보고서 및 개발문서 작성 |

---

## 주요 기능

<table>
  <tr>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/mobile-agent-6/frontend/main/assets/screenshots/schedule-list.png" width="200" alt="일정 목록" /><br />
      <strong>일정 목록</strong><br />
      <sub>일정 조회, 카테고리 필터 및 완료 상태 변경</sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/mobile-agent-6/frontend/main/assets/screenshots/assistant-text.png" width="200" alt="텍스트 AI 비서" /><br />
      <strong>텍스트 AI 비서</strong><br />
      <sub>자연어 일정 요청 및 추가 질문</sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/mobile-agent-6/frontend/main/assets/screenshots/calendar.png" width="200" alt="캘린더" /><br />
      <strong>캘린더</strong><br />
      <sub>월간 캘린더 및 날짜별 일정 조회</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/mobile-agent-6/frontend/main/assets/screenshots/schedule-create.png" width="200" alt="일정 등록" /><br />
      <strong>일정 등록</strong><br />
      <sub>제목, 날짜, 시간 및 카테고리 입력</sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/mobile-agent-6/frontend/main/assets/screenshots/assistant-voice.png" width="200" alt="음성 AI 비서" /><br />
      <strong>음성 AI 비서</strong><br />
      <sub>음성 녹음, STT 인식 및 TTS 재생</sub>
    </td>
    <td align="center" width="33%">
      <img src="https://raw.githubusercontent.com/mobile-agent-6/frontend/main/assets/screenshots/assistant-confirmation.png" width="200" alt="일정 변경 확인" /><br />
      <strong>일정 변경 확인</strong><br />
      <sub>변경 대상 및 내용 확인, 승인과 거절</sub>
    </td>
  </tr>
</table>

- **일정 관리:** 일정 등록, 조회, 수정, 삭제, 완료 및 미완료 처리
- **업무 분류:** 입고, 재고, 출고, 반품, 기타 카테고리
- **멀티턴 대화:** 정보 보완, 후보 선택 및 변경 승인
- **음성 입출력:** 음성 녹음, STT 결과 표시 및 TTS 응답 재생
- **연결 설정:** Orange Pi 연결 확인, 시스템 시각 동기화 및 연결 정보 저장
- **요청 복구:** 중복 제출 방지, 응답 유실 및 앱 재실행 후 기존 요청 확인
- **데이터 동기화:** 일정 변경 후 목록과 캘린더 갱신
- **공통 UI:** 라이트/다크 모드, 로딩 및 오류 상태 안내

---

## 시스템 구조

```mermaid
flowchart LR
    User[사용자]
    Front[React Native / Expo]

    subgraph Pi[Orange Pi 5 Plus]
        Api[FastAPI / port 8000]
        DB[(SQLite)]
        Model[Qwen3-4B / RKLLM]
        Voice[음성 서버 - STT / TTS]

        Api <--> DB
        Api <--> Model
        Api <--> Voice
    end

    User --> Front
    Front <-->|HTTP / JSON / WAV| Api
```

모바일 앱은 REST API를 통해 백엔드와 통신합니다. 백엔드는 요청 검증, 일정 데이터 및 대화 상태 관리, AI 모델과 음성 서버 연동을 담당합니다.

Qwen3-4B 모델 추론은 Orange Pi의 NPU에서 수행하며, 백엔드와 데이터베이스 및 STT/TTS 처리는 CPU에서 수행합니다.

### 요청 처리 흐름

| 입력 방식 | 처리 흐름 |
| --- | --- |
| 수동 일정 관리 | 앱 → Schedule API → 일정 처리 → SQLite → 화면 갱신 |
| 텍스트 AI 비서 | 앱 → Assistant API → Qwen 자연어 해석 → 백엔드 검증 및 일정 처리 → 결과 표시 |
| 음성 AI 비서 | WAV 녹음 → Voice API → STT → Assistant 처리 → 결과 표시 및 필요 시 TTS 재생 |

---

## 기술 스택

### Frontend

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo_58-000020?style=for-the-badge&logo=expo&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![Zustand](https://img.shields.io/badge/Zustand-433E38?style=for-the-badge)
![Node.js](https://img.shields.io/badge/Node.js_22-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

### Backend

![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)

### AI / On-device

![Qwen3](https://img.shields.io/badge/Qwen3--4B-615CED?style=for-the-badge)
![MLX](https://img.shields.io/badge/MLX-000000?style=for-the-badge&logo=apple&logoColor=white)
![RKLLM](https://img.shields.io/badge/RKLLM-1E4D8F?style=for-the-badge)
![faster-whisper](https://img.shields.io/badge/faster--whisper-412991?style=for-the-badge)
![Piper](https://img.shields.io/badge/Piper_TTS-4A90E2?style=for-the-badge)
![Orange Pi](https://img.shields.io/badge/Orange_Pi_5_Plus-F15A24?style=for-the-badge)
![Ubuntu](https://img.shields.io/badge/Ubuntu_22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)

### Development / Collaboration

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

| 영역 | 세부 기술 |
| --- | --- |
| 모바일 앱 | TypeScript, React Native 0.88, Expo SDK 58, React 19 |
| 라우팅 및 상태 관리 | Expo Router, Zustand, AsyncStorage |
| 모바일 UI 및 오디오 | react-native-calendars, @expo/ui, expo-audio, expo-file-system |
| HTTP 통신 | Fetch, REST API, OpenAPI |
| 백엔드 | Python 3.11, FastAPI, Uvicorn, Pydantic |
| 데이터베이스 | SQLite, SQLAlchemy, Alembic |
| 모델 학습 | Qwen3-4B, MLX, LoRA |
| 모델 추론 | RKLLM, RKNPU, W8A8 Quantization |
| 음성 인식 | faster-whisper, CTranslate2 |
| 음성 합성 | Piper TTS, ONNX Runtime, FFmpeg |
| 배포 환경 | Orange Pi 5 Plus, RK3588, Ubuntu 22.04.5, systemd |
| 테스트 및 CI | Node.js Test Runner, pytest, GitHub Actions |

---

## 개발문서

프로젝트의 요구사항, 설계, 구현, 검증 및 배포 과정에 대한 개발문서 6종의 주요 내용을 정리합니다.

### 1. 요구사항 정의서

물류창고 작업자를 대상으로 하는 일정 관리 및 AI 비서의 기능적·비기능적 요구사항을 정의하였습니다.

| 구분 | 주요 요구사항 |
| --- | --- |
| 기능적 요구사항 | 수동 일정 CRUD, 텍스트·음성 입력, 멀티턴 대화, 업무 분류, 캘린더, 장비 연결 및 화면 동기화 |
| 비기능적 요구사항 | 중복 실행 방지, 승인 기반 일정 변경, 내부망 통신, 데이터 일관성 및 장애 대응 |
| 환경 요구사항 | React Native / Expo 모바일 앱, FastAPI, SQLite, Orange Pi 5 Plus |
| 제약사항 | 내부망 시연 환경, Expo Go 기반 실행, 장비 자원 제한, 음성 처리 지연 |

최종 구현 범위는 수동 일정 관리와 텍스트·음성 기반 일정 비서이며, 알림, 웨이크 워드, 상시 녹음 및 MCP는 제외하였습니다.

### 2. 아키텍처 설계서

모바일 앱과 Orange Pi를 중심으로 클라이언트-서버 구조를 설계하였습니다.

| 계층 | 구성 및 역할 |
| --- | --- |
| 모바일 앱 | 사용자 입력, 일정 및 대화 화면, 음성 녹음과 재생 |
| 백엔드 | 공개 API, 요청 검증, 일정 처리, 대화 상태 및 요청 복구 |
| AI 모델 | Qwen3-4B 기반 자연어 의도와 일정 정보 추출 |
| 음성 서버 | faster-whisper 기반 STT 및 Piper 기반 TTS |
| 데이터 저장 | SQLite 기반 일정 및 Assistant 상태 저장 |
| 하드웨어 | Orange Pi 5 Plus / RK3588 / NPU 3코어 / RAM 16GB |

백엔드, 모델 및 음성 서버를 독립적인 서비스로 구성하였으며, 모바일 앱은 백엔드 공개 API를 통해 통신합니다.

상세 데이터베이스 구조는 [ERD](https://github.com/mobile-agent-6/server/blob/main/docs/erd.md)를 참고하세요.

### 3. 모델 설계 및 최적화

Qwen3-4B 기반 모델을 물류 업무 일정 관리에 적합하도록 학습하고 Orange Pi NPU 환경에 맞게 최적화하였습니다.

| 항목 | 내용 |
| --- | --- |
| 기반 모델 | Qwen3-4B-4bit |
| 학습 방식 | MLX / LoRA |
| 학습 데이터 | 검수된 440개 학습 예시 |
| 후처리 | v37 Python 모델 출력 후처리 |
| 모델 변환 | RK3588용 W8A8 RKLLM |
| 모델 크기 | LoRA 병합본 약 8.04GB → RKLLM 변환본 약 4.84GB |
| 추론 환경 | Orange Pi 5 Plus / NPU 3코어 |
| STT | faster-whisper small / CPU int8 |
| TTS | Piper 한국어 ONNX 모델 |

#### 모델 개발 평가

| 평가 대상 | 정답 일치 결과 |
| --- | ---: |
| v36 후처리 | 117 / 132 |
| v37 후처리 | 132 / 132 |

동일한 멀티턴 개발 자료의 저장 출력을 재평가한 결과이며, 독립 시험 세트에 대한 일반화 정확도를 의미하지 않습니다.

상세 내용은 [모델 인계 및 평가 기록](https://github.com/mobile-agent-6/server/blob/main/docs/qwen_logistics440_v37_handoff.md)을 참고하세요.

### 4. API 및 인터페이스 정의서

모바일 앱과 백엔드 사이의 요청·응답 형식, 통신 규격, 오류 처리 및 복구 정책을 정의하였습니다.

총 12개의 공개 API를 제공합니다.

| API | Method | Endpoint |
| --- | --- | --- |
| System | GET | `/health` |
| System | POST | `/api/v1/system/time-sync` |
| Schedule | GET | `/api/v1/schedules` |
| Schedule | POST | `/api/v1/schedules` |
| Schedule | GET | `/api/v1/schedules/{scheduleId}` |
| Schedule | PATCH | `/api/v1/schedules/{scheduleId}` |
| Schedule | DELETE | `/api/v1/schedules/{scheduleId}` |
| Assistant | POST | `/api/v1/assistant/requests` |
| Assistant | GET | `/api/v1/assistant/requests/{requestId}` |
| Assistant | POST | `/api/v1/assistant/conversations/{conversationId}/cancel` |
| Voice | POST | `/api/v1/voice/requests` |
| Voice | GET | `/api/v1/voice/requests/{requestId}/speech` |

#### 주요 통신 정책

- HTTP 기반 JSON 및 WAV 데이터 통신
- Idempotency-Key 및 requestId 기반 중복 실행 방지
- Polling을 통한 비동기 요청 상태 조회
- conversationId 및 questionId 기반 멀티턴 대화 관리
- 표준 오류 응답 및 기존 요청 복구 정책
- UTC 기반 서버 시각 관리 및 한국 표준시 화면 표시

상세 내용은 [API 명세](https://github.com/mobile-agent-6/server/blob/main/docs/api.md) 및 [OpenAPI](https://github.com/mobile-agent-6/server/blob/main/docs/openapi.json)를 참고하세요.

### 5. 테스트 계획 및 결과

자동화 테스트, 모바일 실기기 테스트, API 및 DB 통합 테스트, Orange Pi 음성 처리 반복 검증을 수행하였습니다.

#### 기능 및 통합 테스트

| 검증 항목 | 결과 |
| --- | --- |
| 백엔드 자동화 테스트 | 1,515건 통과, 1건 건너뜀 |
| 프론트엔드 주요 기능 자동화 테스트 | 2,219 / 2,219 PASS |
| 오류 안내 및 요청 복구 UI 테스트 | 835건 통과 |
| iPhone / Orange Pi 음성 통합 테스트 | 8 / 8 PASS |
| Orange Pi 실제 음성 시나리오 반복 테스트 | 30 / 30 PASS |
| 모델 개발 자료 저장 출력 재평가 | 132 / 132 일치 |

프론트엔드 주요 기능 테스트와 오류 안내 및 요청 복구 UI 테스트는 서로 다른 시험 회차의 결과입니다.

#### 음성 요청 처리 시간

| 측정 구간 | 평균 | p95 / 최대 |
| --- | ---: | ---: |
| 음성 POST 전사 및 접수 | 5.966초 | 7.350초 |
| TTS GET | 0.749초 | 1.796초 |
| 음성 POST부터 완료 조회 및 TTS 수신까지 | 23.124초 | 54.855초 |

2026년 11월 17일 최종 음성 설정에서 성공한 서로 다른 요청 10건을 기준으로 측정하였습니다.

#### 장비 자원 사용량

| 측정 대상 | CPU 최대 관측값 | RSS 최대 관측값 |
| --- | ---: | ---: |
| Backend | 2% | 84.1 MiB |
| RKLLM | 48.9% | 4,639.7 MiB |
| STT/TTS | 45.9% | 1,411.5 MiB |

| 측정 항목 | 결과 |
| --- | ---: |
| 사용 가능 메모리 최저 | 9,318.2 MiB |
| 장비 최고 온도 | 63.769°C |
| 전력 사용량 | 미측정 |

CPU 사용률은 `ps`가 반환한 프로세스 수명 평균을 5초 간격으로 확인한 값입니다.

상세 검증 기록은 [Orange Pi 음성 검증](https://github.com/mobile-agent-6/server/blob/main/docs/orangepi-voice-validation-20261117.md) 및 [최종 통합 검증](https://github.com/mobile-agent-6/server/blob/main/docs/final-integration-validation.md)을 참고하세요.

### 6. 배포 및 통합 가이드

Orange Pi 5 Plus에 백엔드, 모델 및 음성 서비스를 배포하고 모바일 앱과의 통합 환경을 구성하였습니다.

| 구성 요소 | 실행 환경 |
| --- | --- |
| 모바일 앱 | iPhone 14 Pro / Expo Go |
| 백엔드 | FastAPI / Python 3.11 / SQLite |
| 모델 서버 | Qwen3-4B / RKLLM / NPU |
| 음성 서버 | faster-whisper / Piper TTS |
| 운영체제 | Ubuntu 22.04.5 |
| 서비스 관리 | systemd |

#### 통합 절차

1. Orange Pi 실행 환경 및 의존성 구성
2. AI 모델 및 STT/TTS 실행 환경 설치
3. 백엔드 및 SQLite 데이터베이스 설정
4. systemd 서비스 실행 및 상태 확인
5. Expo Go를 통한 모바일 앱 실행
6. Orange Pi IPv4 주소 입력 및 연결 확인
7. 수동 일정 관리, 텍스트 및 음성 비서 통합 검증

서비스 자동 시작, 재부팅 후 데이터 유지, 요청 복구 및 백업·복원 절차를 구성하였습니다.

상세 실행 방법은 [Frontend 실행 가이드](https://github.com/mobile-agent-6/frontend#인-getting-started), [Server 실행 가이드](https://github.com/mobile-agent-6/server#getting-started) 및 [Orange Pi 배포 가이드](https://github.com/mobile-agent-6/server/blob/main/ai/deploy/README.md)를 참고하세요.

---

## 프로젝트 한계 및 개선 방향

- 다양한 자연어 발화 및 복합 요청에 대한 모델 성능 개선
- 실제 물류창고 소음 환경에서의 STT 검증 확대
- 음성 인식, 모델 추론 및 음성 합성 처리 시간 최적화
- Android 실기기 검증 및 독립 설치형 앱 제작
- 사용자 인증 및 암호화 통신 적용
- 장비 주소 자동 탐색 및 전력 사용량 측정

실제 음성 기능은 iPhone, Expo Go 및 Orange Pi 환경에서 검증하였습니다. Android 실기기와 외부 인터넷 없이 앱을 처음 실행하는 과정은 검증하지 않았으며, 별도 설치형 앱 또는 앱스토어 배포는 진행하지 않았습니다.

---

## GitHub Repositories

| 저장소 | 설명 | 제출 Branch | Release |
| --- | --- | --- | --- |
| [frontend](https://github.com/mobile-agent-6/frontend) | 모바일 앱 및 프론트엔드 | `main` | [v1.0.0](https://github.com/mobile-agent-6/frontend/releases/tag/v1.0.0) |
| [server](https://github.com/mobile-agent-6/server) | 백엔드 및 온디바이스 AI | `main` | [v1.0.0](https://github.com/mobile-agent-6/server/releases/tag/v1.0.0) |

두 저장소는 Public으로 운영하며, 각 저장소의 README에서 상세 구현 내용, 프로젝트 구조, 실행 방법 및 테스트 방법을 확인할 수 있습니다.

### 브랜치 전략

| 브랜치 | 용도 |
| --- | --- |
| `main` | 최종 시연 및 제출용 안정 브랜치 |
| `develop` | 개발 통합 브랜치 |
| `feature/<번호>-<이름>` | 기능 개발 및 개선 |
| `fix/<번호>-<이름>` | 버그 수정 |
| `chore/<번호>-<이름>` | 프로젝트 설정 |
| `docs/<번호>-<이름>` | 문서 작업 |
| `refactor/<번호>-<이름>` | 리팩터링 |

Issue 및 Pull Request 기반으로 개발을 진행하며, GitHub Actions를 활용하여 코드 품질과 자동화 테스트를 검증합니다.

---

<div align="center">
  <strong>너만의 비서</strong>
  <br />
  <sub>2026 한성대학교 모바일시스템응용프로젝트 8분반 6팀</sub>
</div>
