> [!NOTE]
> **2025.04 원본 코드 보관용 폴더입니다.** Azure 리소스가 종료되어 지금은 실행되지 않습니다.
> 현재 버전은 저장소 루트의 Flask 재구축판입니다. 원본 시점의 저장소 전체는 브랜치 [`legacy-2025`](../../../tree/legacy-2025)에서 볼 수 있습니다.
> 배포 워크플로는 동작하지 않도록 `github-workflows/`로 옮겨 두었습니다.

## 🛠️ 기술 스택

### Backend & AI
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0089D0?style=flat-square&logo=microsoft-azure&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

---

## 🚀 시작하기

### 1. 환경 변수 설정

프로젝트 루트 디렉토리에 `.env` 파일을 생성하고 아래 내용을 참고하여 Azure 서비스 및 데이터베이스 연결 정보를 입력합니다.

```bash
# .env.example

# Database
DB_HOST=your_db_host
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=your_db_name
DB_PORT=3306

# Azure OpenAI
AZURE_OPENAI_API_KEY=your_openai_api_key
AZURE_OPENAI_ENDPOINT=your_openai_endpoint

# Azure Speech Service
AZURE_SPEECH_KEY=your_speech_key
AZURE_SPEECH_REGION=your_speech_region

# Azure Storage
AZURE_STORAGE_CONNECTION_STRING="your_storage_connection_string"
AZURE_STORAGE_CONTAINER_NAME=your_container_name

# Azure AI Search
AZURE_SEARCH_ENDPOINT=your_search_endpoint
AZURE_SEARCH_KEY=your_search_key
AZURE_SEARCH_INDEX_NAME=your_search_index
```

### 2. 설치 및 실행

```bash
# 1. 리포지토리 클론
git clone https://github.com/ms-project2nd/korean_history_api.git
cd korean_history_api

# 2. 가상 환경 생성 및 활성화
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 3. 의존성 패키지 설치
pip install -r requirements.txt

# 4. FastAPI 서버 실행
uvicorn main:app --reload
```

서버가 정상적으로 실행되면 `http://127.0.0.1:8000/docs`에서 API 문서를 확인할 수 있습니다.

---

## 📋 API 엔드포인트

| Method | Endpoint | 설명 |
|:-------|:---------|:-----|
| `POST` | `/summary/image` | 필기 이미지 업로드 및 AI 요약/TTS 생성 |
| `POST` | `/quiz` | 선택한 시대에 맞는 AI 문제 생성 |
| `POST` | `/quiz/submit` | 생성된 문제에 대한 사용자 답안 제출 |
| `GET` | `/wrong-notes` | 사용자의 전체 오답 노트 목록 조회 |
| `GET` | `/wrong-notes/{note_id}` | 특정 오답 문제 상세 정보 조회 |
| `GET` | `/great-man` | '오늘의 위인' 정보 랜덤 조회 |

---

## 📄 라이선스

This project is licensed under the MIT License.
