# 서비스 아키텍처 모듈화

## 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램
```json
┌───────────────────┐
│   Frontend(사용자)  │
└───────────────────┘
          |  1) 이미지 업로드
          v
┌─────────────────────────┐
│   Backend (REST API)    │
│   - 이미지 수신            │
│   - S3에 업로드           │
└─────────────────────────┘
          | 2) S3에 이미지 저장
          v
┌─────────────────────────┐
│        AWS S3           │
│ (원본 이미지 + AI 결과)     │
└─────────────────────────┘
          ^               \
          | 3) 이미지 URL    \  4) S3에서 이미지 다운
          |                 v
┌─────────────────────────┐
│  AI Model (Image Gen)   │
│  - 이미지 생성             │
│  - 사물 추출               │
└─────────────────────────┘
          | 5) 결과(생성 이미지) + 사물 URL
          v
┌─────────────────────────┐
│    Backend (REST API)   │
│  - S3에 최종 이미지 저장    │
│  - 사물 URL + 최종 URL    │
└─────────────────────────┘
          | 6) Frontend로 최종결과 반환
          v
┌───────────────────┐
│  Frontend(사용자)   │
│  - 생성된 이미지      │
│  - 사물별 링크       │
└───────────────────┘
```

https://uml.planttext.com/plantuml/png/PL9FInj15B_FftXwQ7UfGMfg3nx41689A8ZhqlCqcQRIR2ARzHvhz292D86qwKPYQH4XOlnJoS5FqsFcxNVecycEtTZJilFx-zxCIYtWVh3hbTbCy4bu0hYtNUACyK9GzS6j2Hzu3LpcYqB0AwMoWDbLlre9HAKugv3LN1BAyi9dGi3Qp3bRaDd8svgKpR4Y3_W7NYDEvhq3JbgVE-caE9E7zMfHbC7AUxmau9seJEIPF6CluRKD-6M0tKiyQyAVmrE8mvWBgTGo5O4bpUdTo-iHNjG1EmVoF9Ija16cA5b5mNu33y_1ydRBmVOEpJx_iUfxATKFPEl6Lb4BjZ7NGLGpEt5mqkH0A7vlohjHCgjVnxDVZF1_GK-Wkxa6KVTOjdhAF3rjRgRM4SlgTqbHfjKl0BjjlBq22_TxsBYPKwkGWqTyQED3Q3DIcNPlRFfYfucDyF-Qus4T-oFy-dCy6gekH7xQ-lXsEBvxr5PcX4KxFerZ4qwluWOWB_QYlO4zjI4B6_relqTJQ9biXWcbRcSMHXqMf_TXNfSnrFVwbgn-X_ZZmDGnRdFFQyHNxP9emeNeMrjUtaDq4k9HoDWAUQld_XS0



## 프로젝트 아키텍처
```json

fastapi_project/  # 프로젝트 root 디렉토리
│
├── app/  # FastAPI 관련 주요 로직
│   ├── __init__.py
│   ├── main.py               # 여기서 app = FastAPI() 선언. Web Framework의 시작점
│   ├── api/
│   │   ├── __init__.py
│   │   ├── endpoints/        # endpoint로 CRUD/API 라우팅을 정의
│   │   │   ├── __init__.py
│   │   │   ├── images.py     # 이미지 업로드·생성 관련 REST API
│   │   │   └── users.py      # 예시 (사용자 관련 API)
│   ├── core/                 # 프로젝트 전역 설정, middleware, s3 연동 설정 가능
│   │   ├── __init__.py
│   │   ├── config.py
│   │   └── s3.py             # (예시) S3 업로드/다운로드 로직
│   ├── models/               # ORM 모델 정의
│   │   ├── __init__.py
│   │   ├── image.py          # Image 모델 (예시)
│   │   └── user.py           # User 모델 (예시)
│   ├── crud/                 # DB에 대한 CRUD 함수
│   │   ├── __init__.py
│   │   ├── image.py          # 이미지 관련 CRUD 로직
│   │   └── user.py           # 사용자 관련 CRUD 로직
│   ├── schemas/              # Pydantic 스키마 (Request/Response 모델)
│   │   ├── __init__.py
│   │   ├── image.py          # 이미지 관련 스키마
│   │   └── user.py           # 사용자 관련 스키마
│   ├── db/                   # DB 세션, Base 모델 등
│   │   ├── __init__.py
│   │   ├── base.py
│   │   └── session.py
│   ├── tests/                # 테스트 코드
│       ├── __init__.py
│       ├── test_images.py
│       └── test_users.py
│
├── .env
├── .gitignore
├── requirements.txt          # 의존성 패키지
├── alembic.ini
├── README.md
└── alembic/
    ├── env.py
    ├── script.py.mako
    └── versions/


```

