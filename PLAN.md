# Mac Mini M4 OCR 서버 기획

## Context

### 왜 만드는가
Mac Mini M4에서 **이미지 → 텍스트 추출 → 정형 JSON 변환** 파이프라인을 돌리는 개인용 OCR 서버를 구축한다.
유입 경로는 2가지:

1. **기존 웹앱 업로드** — Cloudflare Tunnel을 통해 외부에서 접근 가능한 Mac Mini 상의 웹앱("R2"로 구동 중)
2. **iPhone 공유 시트** — 스크린샷을 바로 공유 → Mac Mini로 전송

### 현재 상황
- 로컬/원격 리포지토리(`millionai100/python`) 모두 **비어 있음**. 맨땅에서 시작.
- 기존 웹앱이 Mac Mini에서 이미 돌고 있음 → 같은 호스트에 OCR 서비스를 붙이는 구조가 자연스러움.

### 의도하는 결과
이미지(주로 스크린샷/웹페이지 캡처)를 보내면, Mac Mini가 완전 오프라인으로 OCR + LLM 후처리를 수행해 **지정된 JSON 스키마**로 구조화된 결과를 돌려주거나 저장한다.

---

## 기술 결정 사항

| 항목 | 선택 | 근거 |
|---|---|---|
| OCR 엔진 | **macOS Vision (`VNRecognizeTextRequest` rev3)** | 무료·오프라인·한국어 지원(2022 WWDC 공식). Apple Silicon 네이티브. |
| Vision 호출 방법 | **`ocrmac` (Python 래퍼)** | FastAPI와 통합 쉬움. pyobjc 기반으로 Vision 직접 호출. |
| LLM 후처리 | **Ollama + Llama 3.1 8B** | M4에서 빠름. 한국어 양호. JSON 추출 충분. |
| API 서버 | **FastAPI (Python)** | multipart 업로드·async·JSON 스키마 응답 표준. |
| 전송 경로 1 | 기존 웹앱(Cloudflare Tunnel)에 업로드 폼 추가 | 외부 접근 이미 구축됨. |
| 전송 경로 2 | **iOS Shortcut** → `POST /ocr` | 공유 시트에서 바로 전송. Cloudflare URL 그대로 사용. |
| 이미지 유형 | 스크린샷/웹페이지 캡처 (한국어 + 영어 혼재) | Vision 레시피에 언어 우선순위 `["ko-KR", "en-US"]` 설정. |

---

## 아키텍처

```
[iPhone 공유 시트]                [브라우저/기존 웹앱]
         │ Shortcut                       │ multipart form
         │ (HTTPS POST)                   │
         └──────────┬─────────────────────┘
                    ▼
         [Cloudflare Tunnel]
                    ▼
   ┌────────── Mac Mini M4 ──────────┐
   │                                 │
   │  FastAPI  /ocr  ────────────┐   │
   │     │                       │   │
   │     ▼                       ▼   │
   │  ocrmac (Vision)       Ollama   │
   │  → raw text ──────────► Llama3.1│
   │                             │   │
   │                             ▼   │
   │                   JSON (스키마)  │
   │                             │   │
   │                             ▼   │
   │                       SQLite/파일│
   └─────────────────────────────────┘
                    │
                    ▼
              응답 (JSON)
```

---

## 구현 단계

### 1. 사전 준비 (Mac Mini 상에서)
- 메모리 확인 (`system_profiler SPHardwareDataType | grep Memory`) — 8GB면 Llama 3.1 8B Q4_K_M, 16GB+는 Q8/더 큰 모델 고려.
- **Homebrew → Python 3.12 → uv** 설치 (의존성 관리).
- **Ollama** 설치 후 `ollama pull llama3.1:8b`.

### 2. 프로젝트 스캐폴딩 (빈 레포에 생성)
```
ocr-server/
├── pyproject.toml              # FastAPI, uvicorn, ocrmac, httpx, pydantic
├── app/
│   ├── main.py                 # FastAPI 앱 · 라우터 등록
│   ├── ocr.py                  # ocrmac 래핑 (언어: ko-KR, en-US)
│   ├── llm.py                  # Ollama HTTP 호출 (127.0.0.1:11434)
│   ├── parser.py               # OCR 텍스트 + 스키마 → Ollama → JSON 파싱
│   ├── schemas/                # JSON Schema 파일 (양식 정의)
│   │   ├── generic.json        # 기본: title/body/links/metadata
│   │   └── README.md           # 새 양식 추가 방법
│   ├── storage.py              # SQLite에 원본 텍스트·JSON·이미지 경로 저장
│   └── config.py               # 환경변수 (업로드 경로, 모델명 등)
├── data/
│   ├── uploads/                # 원본 이미지 (일자별)
│   └── ocr.db                  # SQLite
├── shortcuts/
│   └── OCR_Upload.shortcut     # iPhone 공유용 템플릿 (수동 배포)
└── tests/
    └── fixtures/               # 샘플 스크린샷
```

### 3. OCR 모듈 (`app/ocr.py`)
- `ocrmac.OCR(image_path, language_preference=["ko-KR", "en-US"], recognition_level="accurate")` 호출.
- 결과: `[(text, confidence, bbox), ...]` → 한 덩어리 문자열로 합쳐 반환 + 메타데이터 유지.
- 참고 구현: `ocrmac` 라이브러리 README (https://github.com/straussmaximilian/ocrmac).

### 4. LLM 파싱 모듈 (`app/parser.py`)
- 입력: OCR 전체 텍스트 + 선택된 JSON Schema 파일.
- 프롬프트 전략:
  1. System: "다음 JSON Schema에 맞춰 필드를 채워라. 근거 없는 값은 null."
  2. User: `### Schema\n{schema}\n\n### OCR\n{text}`
- Ollama `format: "json"` 파라미터로 JSON 강제 출력.
- `jsonschema` 라이브러리로 결과 검증 → 실패 시 1회 재시도.

### 5. API 설계 (`app/main.py`)
| 메서드 | 경로 | 설명 |
|---|---|---|
| `POST` | `/ocr` | `multipart/form-data`: `image`, `schema=generic`. 응답: `{raw_text, json, schema_used, id}` |
| `GET` | `/schemas` | 등록된 양식 목록 |
| `GET` | `/records/{id}` | 저장된 결과 조회 |
| `GET` | `/healthz` | Ollama·Vision 확인 |

### 6. 양식(스키마) 초기값
- 1차: `generic.json` 하나만 넣고 시작 (제목/본문/링크/날짜). 실사용하며 추가.
- 새 양식 추가 = `app/schemas/*.json` 파일 드롭 → 서버 재시작 없이 리로드.

### 7. 전송 경로 통합
**(a) 기존 웹앱 (Cloudflare R2/Tunnel 경유)**
- 웹앱에 업로드 폼 추가 → 내부적으로 `http://127.0.0.1:8000/ocr` 호출.
- 또는 동일 FastAPI 앱에 정적 페이지 포함해 단일 프로세스로 운영.

**(b) iPhone Shortcut**
- "공유 시트에 나타내기" ON.
- 입력: 이미지 → `Get Contents of URL` (URL: Cloudflare 퍼블릭 도메인/ocr, Method: POST, Request Body: Form, 필드 `image`).
- 응답 JSON을 Shortcut 내에서 보여주거나 클립보드 복사.

### 8. 검증 (Verification)
| 체크 | 방법 |
|---|---|
| Vision OCR 동작 | `python -c "from ocrmac import ocrmac; print(ocrmac.OCR('tests/fixtures/ko_sample.png').recognize())"` |
| Ollama 작동 | `curl http://127.0.0.1:11434/api/generate -d '{"model":"llama3.1:8b","prompt":"hi","stream":false}'` |
| 전체 엔드투엔드 (로컬) | `curl -F "image=@tests/fixtures/ko_sample.png" -F "schema=generic" http://127.0.0.1:8000/ocr` |
| 외부 경로 (Cloudflare) | 같은 curl을 퍼블릭 도메인으로 |
| iPhone 공유 | 사진 앱 → 공유 → "OCR Upload" Shortcut 실행 → JSON 결과 확인 |
| 스키마 검증 | `pytest tests/test_parser.py` (픽스처 텍스트 → 기대 JSON) |
| 성능 목표 | 스크린샷 1장 기준 Vision 0.5–2초 + Llama 3.1 8B 3–15초 → **20초 이내 응답** |

---

## 선결 확인 필요 (착수 전)
1. **Mac Mini M4 RAM 용량** (8/16/24GB) — Llama 모델 크기 결정.
2. **기존 웹앱의 스택/포트** — OCR 엔드포인트를 같은 앱에 얹을지, 별도 포트(8000)로 띄우고 프록시할지.
3. **첫 번째 실사용 양식** — `generic`만으로 충분한지, 특정 용도(예: SNS 게시물, 영수증 스크린샷 등)가 있는지.

## 범위 외 (의도적으로 제외)
- GPU/CUDA 세팅 (M4 Metal만 사용).
- 외부 클라우드 OCR/LLM API (요구사항: 맥미니 로컬 처리).
- 다중 사용자 인증/RBAC (개인 사용).
- 모바일 네이티브 앱 (Shortcut으로 충분).
