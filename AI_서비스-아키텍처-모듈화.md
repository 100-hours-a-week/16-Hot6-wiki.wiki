상위 문서로 이동 : [AI Wiki](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/AI-Wiki)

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

<br/>
<br/>
## 모듈화 적용 후 새롭게 설계된 서비스 아키텍처 다이어그램(PlantUML)

![image](https://github.com/user-attachments/assets/02516264-cd39-4481-84b6-f153e1eeb20d)

<br/>
<br/>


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

<br/>
<br/>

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

<br/>
<br/>

## 각 모듈의 책임(domain)과 기능에 대한 설명
1. app/main.py
    - 전체 앱을 생성하는 create_app() 함수 내에서, images.py 등에 정의된 라우터 등록
    - 예시코드(app/main.py)
    ```python
    from fastapi import FastAPI
    from app.api.endpoints import images, users

    def create_app() -> FastAPI:
        app = FastAPI(title="My FastAPI Project")

        # 라우터 등록
        app.include_router(images.router)   # 이미지 생성, 업로드 등
        app.include_router(users.router)    # 사용자 관련 API (예시)

        return app

    app = create_app()

    ```
2. app/api/endpoints/images.py
    1. POST /api/v1/images : 이미지 업로드
    2. POST /api/v1/images/generate : 모델 생성 요청
    3. GET /api/v1/images/generate/{requestID} : 생성 결과 조회
    - 실제 비즈니스 로직(예: S3 업로드, DB CRUD, AI 모델 호출)은 core/, crud/, models 등의 필요한 위치에서 가져와서 사용
    - 예시코드(app/api/endpoints/images.py)
    ```python
    from fastapi import APIRouter, UploadFile, File, HTTPException
    from typing import List, Optional
    from app.schemas.image import ImageUploadResponse, ImageGenerateRequest, ImageGenerateResponse
    # 필요한 경우: from app.core.s3 import upload_to_s3, get_s3_url 등
    #             from app.crud.image import create_image, get_image_by_id 등

    router = APIRouter()

    @router.post("/api/v1/images", response_model=ImageUploadResponse)
    async def upload_image(file: UploadFile = File(...)):
        """
        1) 사용자가 업로드한 이미지를 S3(또는 다른 저장소)에 저장 후 imageId, imageUrl을 반환
        """
        if not file:
            raise HTTPException(status_code=400, detail="No file provided")

        # (예) S3 업로드 로직
        # saved_url = upload_to_s3(file)
        saved_url = "https://s3.amazonaws.com/your-bucket/abc123.jpg"
        
        # DB 저장(옵션)
        # image_obj = create_image(...)
        image_id = "abc123"

        return ImageUploadResponse(imageId=image_id, imageUrl=saved_url)

    @router.post("/api/v1/images/generate", response_model=ImageGenerateResponse)
    async def generate_image(payload: ImageGenerateRequest):
        """
        2) 업로드된 원본 이미지(imageId)와 prompt를 받아 AI 모델(DALL·E 3 등)로 생성 요청
        """
        # 유효한 이미지 ID인지 확인
        # image_obj = get_image_by_id(payload.imageId)
        # if not image_obj:
        #     raise HTTPException(status_code=404, detail="Image not found")

        # AI 모델 서버 호출 or 내부 함수 호출
        # requestId = queue_generation_task(payload)
        request_id = "gen-xyz789"
        status = "processing"

        return ImageGenerateResponse(requestId=request_id, status=status)

    @router.get("/api/v1/images/generate/{requestId}")
    async def get_generation_result(requestId: str):
        """
        3) 이미지 생성 작업 결과(완료/실패 여부, 생성된 이미지 URL, 사물 추출 정보 등)를 조회
        """
        # db_result = check_generation_task(requestId)
        # if not db_result:
        #     raise HTTPException(status_code=404, detail="Request ID not found")

        # 예시 결과
        return {
            "requestId": requestId,
            "status": "completed",
            "generatedImageUrl": "https://s3.amazonaws.com/your-bucket/result/gen-xyz789.jpg",
            "objects": [
                {
                    "itemName": "LED 무드등",
                    "naverShoppingUrl": "https://m.shopping.naver.com/.../lamp"
                }
            ]
        }

    ```
<br/>

3. app/schemas/image.py
    - Pydantic 스키마를 통해 Request/Response 구조를 명확히 정의
    - 예시코드(app/schemas/image.py)
    ```python
    from pydantic import BaseModel
    from typing import Optional

    class ImageUploadResponse(BaseModel):
        imageId: str
        imageUrl: str

    class ImageGenerateRequest(BaseModel):
        imageId: str
        prompt: Optional[str] = None
        options: Optional[dict] = None

    class ImageGenerateResponse(BaseModel):
        requestId: str
        status: str
    ```
<br/>

4. app/core/s3.py
    - AWS S3에 업로드/다운로드하는 로직.
    - 프로젝트 환경에 맞게 IAM 역할, region, 버킷 이름등을 설정
    - 예시코드(app/core/s3.py)
    ```python
    import boto3
    from fastapi import UploadFile

    def upload_to_s3(file: UploadFile) -> str:
        """
        S3 업로드 로직
        """
        # s3 = boto3.client('s3')
        # key = generate_file_key(file.filename)
        # s3.upload_fileobj(file.file, "my-bucket", key)
        # return f"https://s3.amazonaws.com/my-bucket/{key}"
        return "S3 URL placeholder"

    def get_s3_url(key: str) -> str:
        """
        S3에 있는 파일의 경로를 반환(필요 시 프리사인 URL 생성)
        """
        return f"https://s3.amazonaws.com/my-bucket/{key}"
    ```
<br/>

5. app/models/images.py(예시)
    - 예시코드(app/models/images.py)
<br/>

    ```python
    from sqlalchemy import Column, String, DateTime
    from app.db.base import Base
    import datetime

    class Image(Base):
        __tablename__ = "images"

        image_id = Column(String, primary_key=True, index=True)
        image_url = Column(String, nullable=False)
        created_at = Column(DateTime, default=datetime.datetime.utcnow)
    ```

6. app/crud/images.py
    - DB 세션을 통해 이미지 정보(image_id, image_url 등)을 저장/조회
    - 예시코드(app/crud/images.py)
    ```python
    from sqlalchemy.orm import Session
    from app.models.image import Image
    # from app.schemas.image import ...

    def create_image(db: Session, image_id: str, image_url: str) -> Image:
        db_image = Image(image_id=image_id, image_url=image_url)
        db.add(db_image)
        db.commit()
        db.refresh(db_image)
        return db_image

    def get_image_by_id(db: Session, image_id: str) -> Image:
        return db.query(Image).filter(Image.image_id == image_id).first()

    ```
<br/>

* 각 모듈의 책임(domain)과 기능에 대한 정리
    1. 위 구조는 FastAPI 표준 패턴(routers, models, schemas, crud)을 따라 작성하였다.
        - 이미지 업로드 -> AI 모델 생성 요청 -> 생성 결과 조회 같은 업무 흐름을 깔끔히 분리했습니다.
    2. app/api/endpoints/ 폴더에서 REST API 라우팅만 책임지고,
        - 비즈니스 로직이나 DB 접근은 crud/, S3 업로드 등의 외부 연동 로직은 core/
        - 데이터 구조(Pydantic)는 schemas/, ORM 모델은 models/로 분리하여 결합도를 낮췄다.
    3. 이런 구조 덕에, 로직 변경(예 : S3에서 다른 스토리지로 교체)가 발생해도, core/s3.py만 수정하면 되고,
        - AI 모델 교체 시에도 images.py 중 생성 로직만 교체하면 되므로, 프로젝트 유지보스가 수월해진다.
    - 이처럼 디렉토리 구조와 역할 분리가 잘 되어 있으면, 팀 협업과 기능 확장 시에도 코드를 쉽게 찾고 수정 할 수 있다. *py 파일은 단일 책임 원칙을 최대한 지키도록 유지하면서 더욱 깔끔한 서비스를 구현할 수 있다.
    * 데이터 로직 관련 이슈를 위한 방법(S3 한정)
        - 팀에서 “우리는 클라우드 부서가 마이크로서비스 형태로 제공하는 API를 쓰도록 정했다”면, FastAPI 내 S3 로직 대신, 해당 API 호출 부분만 구현하면 된다.
        - “우리는 클라우드팀이 S3 생성·권한 설정만 담당하고, 코드는 FastAPI 내부에서 S3로 직접 연결한다”면, 지금처럼 core/s3.py 같은 파일에서 boto3로 연동하면 된다.

<br/>

