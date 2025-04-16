상위 문서로 이동 : [AI Wiki](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/AI-Wiki)

# API의 엔드포인트 목록과 기능 설명
|Endpoint|Method|설명|
|---|--|---------|
|`/generate`|POST|텍스트 프롬프트를 입력받아 이미지를 생성|
|`/healthcheck`|GET|서버 상태를 확인 (GCP 이용하므로 check가 필요하다고 판단됨)|
|`/info`|GET|사용 중인 모델 정보 및 설정 반환 (서버 버전, 해상도 등)|

# 흐름도
```text
POST /generate ──▶ [FastAPI 서버]
                     └── Stable Diffusion으로 이미지 생성
                     └── 이미지 → S3 업로드
                     └── S3 URL 생성
         ◀──────── 응답: { "image_url": "https://bucket.s3.amazonaws.com/..." }
```
# `generate` 입⋅출력 명세

`/generate` - POST

```json
{
  "image_url": "https://bucket.s3.amazonaws.com/images/12.png",
  "prompt": "Given this desk photo, generate a realistic image by compositing a desk setup that aesthetically matches and complements the existing environment.",
  "negative_prompt": "blurry, low resolution, distorted, deformed, people, human, cartoon, anime, painting, clutter, messy background, bad lighting, duplicate, twin, cloned",
  "num_inference_steps": 50,
  "guidance_scale": 7.5,
  "height": 1024,
  "width": 1024
}
```
### 1. image_url
**`type`** : string<br/>
<br/>
**S3에 저장된 원본 이미지의 URL**
<br/>

### 2. prompt
**`type`** : string<br/>
<br/>
**생성하고 싶은 이미지에 대한 설명**
<br/>
a realistic image : AI가 실제처럼 보이도록 자연스럽게 합성해달라는 의도전달<br/>
aesthetically matches and complements : 사진 속 데스크의 톤, 조명, 컬러, 스타일에 맞춰 조화롭게 구성해달라는 요청<br/>

### 3. negative Prompt
**`type`** : string<br/>
<br/>
**피하고 싶은 이미지 특성**
 <br/>
흐릿하거나 왜곡된 이미지 방지 : blurry, low resolution, distorted, deformed <br/>
사람 제거 : people, human <br/>
비현실적 스타일 배제 : cartoon, anime, painting <br/>
배경/노이즈 제어 : clutter, messy background, bad lighting <br/>
동일한 물체가 반복되는 현상 억제 : duplicate, twin, cloned <br/>

### 4. num_inference_steps
**`type`** : int<br/>
<br/>
**디퓨전 과정의 스텝 수**<br/>
defalut: 50

### 5. guidance_scale
**`type`** : float<br/>
<br/>
**텍스트 가이던스 강도**<br/>
defalut: 7.5

### 6. height, width
**`type`** : int<br/>
<br/>
**출력 이미지 크기**<br/>
defalut: 1024, 1024

## FastAPI 설계 예시

```python
@app.post("/generate")
async def generate_image(req: PromptRequest):
    image = run_diffusion(req.prompt)
    buffer = BytesIO()
    image.save(buffer, format="PNG")
    buffer.seek(0)
    
    image_url = upload_to_s3(buffer, bucket_name="bucket")
    
    return {"image_url": image_url}
```

## `/generate` 응답 예시
```json
{
  "image_url": "https://bucket.s3.amazonaws.com/images/123.png"
}

```


## 오류 처리 방안 및 예외 사항
- 유효성 검사(Validation)
  - `prompt`가 비어 있거나(`""`), `height`와 `width`값이 비정상적으로 큰 경우(예: 8192 이상의 크기)
  - 반환 코드 및 메세지: 400(Bad Request), 422(Unprocessable Entity), 500(Internal Server Error)

  ### 400(Bad Request))
  ```python
  { 
    "detail" : "Prompt must not be empty."
  }
  ```
  <br/>

  ### 422(Unprocessable Entity))
  ```python
  {
    "error_code" : "INVALID_INPUT"
    "message" : "Guidance scale cannot be negative."
  }
  ```
  <br/>

  ### 500(Internal Server Error)
  ```python
  {
    "error_code": "S3_UPLOAD_FAILED",
    "message": "Failed to upload image to S3."
  }
  ```

  ## API 버전 관리(Versioning)
  - 변경 가능성: 추후 API 응답 구조 또는 파라미터가 변경될 가능성이 있다면, 버전 관리를 고려해볼 수 있다.
    - 예: `/v1/generate`, `/v2/generate`와 같이 엔드포인트 버전 표기
  - 이때 명세서에도 **버전별 변경점(Change Log)**과 마이그레이션 가이드를 첨부하면 사용자에게 도움이 된다.

  ## 고려사항
  1. 이미지 파일명 규칙
      - 예) UUID 등을 사용해 난수화
      - 타임스탬프, 혹은 “유저ID_날짜_랜덤” 형태로 정하는 방안
      - 문서에 예시로 들어두면 협업 시 편리
