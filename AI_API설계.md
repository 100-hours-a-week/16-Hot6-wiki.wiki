# API의 엔드포인트 목록과 기능 설명
|Endpoint|Method|설명|
|---|--|---------|
|`/generate`|POST|텍스트 프롬프트를 입력받아 이미지를 생성|
|`/upload`|POST|생성된 이미지를 AWS S3에 저장|
|`/healthcheck`|GET|서버 상태를 확인 (GCP 이용하므로 check가 필요하다고 판단됨)|
|`/info`|GET|사용 중인 모델 정보 및 설정 반환 (서버 버전, 해상도 등)|

# `generate` 입⋅출력 명세

`/generate` - POST

```json
{
  "prompt": "Given this desk photo, generate a realistic image by compositing a desk setup that aesthetically matches and complements the existing environment.",
  "negative_prompt": "blurry, low resolution, distorted, deformed, people, human, cartoon, anime, painting, clutter, messy background, bad lighting, duplicate, twin, cloned",
  "num_inference_steps": 50,
  "guidance_scale": 7.5,
  "height": 1024,
  "width": 1024
}
```

### 1. Prompt
**`type`** : string<br/>
<br/>
**생성하고 싶은 이미지에 대한 설명**
<br/>
a realistic image : AI가 실제처럼 보이도록 자연스럽게 합성해달라는 의도전달<br/>
aesthetically matches and complements : 사진 속 데스크의 톤, 조명, 컬러, 스타일에 맞춰 조화롭게 구성해달라는 요청<br/>

### 2. Negative Prompt
**`type`** : string<br/>
<br/>
**피하고 싶은 이미지 특성**
 <br/>
흐릿하거나 왜곡된 이미지 방지 : blurry, low resolution, distorted, deformed <br/>
사람 제거 : people, human <br/>
비현실적 스타일 배제 : cartoon, anime, painting <br/>
배경/노이즈 제어 : clutter, messy background, bad lighting <br/>
동일한 물체가 반복되는 현상 억제 : duplicate, twin, cloned <br/>

### 3. num_inference_steps
**`type`** : int<br/>
<br/>
**디퓨전 과정의 스텝 수**<br/>
defalut: 50

### 4. guidance_scale
**`type`** : float<br/>
<br/>
**텍스트 가이던스 강도**<br/>
defalut: 7.5

### 5. height, width
**`type`** : int<br/>
<br/>
**출력 이미지 크기**<br/>
defalut: 1024, 1024

## 출력(JSON)

```json
{
  "image_base64": "/9j/4AAQSkZJRgABAQEASABIAAD/...",
  "metadata": {
    "model_version": "StableDiffusion-v1.5",
    "seed": 12345678
  }
}
```

### 1. image_base64
**`type`** : string<br/>
<br/>
base64로 인코딩된 이미지 데이터<br/>
- 바이너리 데이터를 텍스트 형식으로 인코딩하는 방식

### 2. metadata
**`type`** : object<br/>
<br/>
이미지의 부가정보 모델버전, 랜덤시드 등(backend와 협의 후 수정 예정)<br/>

# `upload` 입⋅출력 명세

`/upload` - POST<br/>

저장 로직 예시
```python
app = FastAPI()

class ImageRequest(BaseModel):
    image_base64: str

@app.post("/upload")
def upload_image(req: ImageRequest):
    s3_url = save_base64_image_to_s3(req.image_base64, bucket_name="bucket_name")
    return {"url": s3_url}
```
`upload_image` 함수는 클라우드 팀과 협의 후 차후 설계 예정

예시 응답
```json
{
  "url": "https://bucket-name.s3.amazonaws.com/images/0a3e2fdd-b9cf-4f9c-8dcb-2ff671e86e01.png"
}
```