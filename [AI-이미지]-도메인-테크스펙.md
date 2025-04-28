# **배경 (Background)**

- **프로젝트 목표 (Objective):** 사용자가 자신의 실제 데스크 이미지를 업로드하고, AI로 생성된 추천 데스크 셋업 이미지를 확인하며 최적의 셋업 아이디어를 얻을 수 있도록 한다. 최저가 제품과 추천 제품을 함께 제공하여 데스크 셋업에 필요한 제품을 즉시 구매로 유도하는 것을 목표로 한다.
    - **핵심 결과 (Key Result) 1:** AI 이미지 업로드 및 생성 기능을 3차 스프린트 종료 시점까지 개발 및 테스트 완료
    - **핵심 결과 (Key Result) 2:** 서비스 오픈 후 1개월 이내 AI 이미지 생성 400건 이상 달성
    - **핵심 결과 (Key Result) 3:** AI 이미지 기반 제품 추천 클릭률 10% 이상 달성
- **문제 정의 (Problem):**
    - 사용자가 자신의 데스크 환경을 꾸미는 데 있어 레이아웃, 디자인, 제품 선택에 대한 정보가 부족하다.
    - 직접 검색하거나 경험을 통해 정보를 얻는 기존 방식은 시간과 노력이 많이 소요된다.
    - AI가 추천하는 데스크 셋업과 함께 최저가 및 추천 제품을 바로 제공함으로써, 사용자가 쉽고 빠르게 제품을 비교하고 구매까지 이어질 수 있는 경험을 제공할 필요가 있다.
- **가설 (Hypothesis):** 사용자가 자신의 데스크 이미지를 업로드하고, AI 추천 셋업 및 최저가 제품 정보를 함께 제공받으면, 커뮤니티 참여율과 서비스 내 구매 전환율이 모두 향상될 것이다.

<br>

# **설계 및 기술 자료 (Architecture and Technical Documentation)**
## **개발 및 운영 고려사항**

- AI 이미지 생성 요청은 비동기 처리 고려 (AI 서버 응답 시간에 따라 로딩 처리)
- 업로드되는 사용자의 데스크 이미지는 AI 서버로 전달
- AI 서버는 데스크 사진 여부를 판단하여 생성 실패 시 오류 반환
- 제품 추천은 AI 이미지 분석 결과를 기반으로 하고, 네이버 쇼핑 API를 통해 추천 상품 정보 조회
- 추천 결과는 최저가 제품과 AI가 추천하는 베스트 제품을 함께 제공하여 구매를 자연스럽게 유도
- AI 이미지 및 추천 상품 정보는 캐싱 전략 적용 가능성 고려 (향후 고도화 시)

<br>

## **데이터베이스 스키마 (ERD)**
### 데스크 셋업 이미지
<img width="751" alt="AiImages" src="https://github.com/user-attachments/assets/364348a4-3a26-4eb2-ad00-dabe34af3299" />

### 추천 데스크 셋업 상품
<img width="731" alt="deskProducts" src="https://github.com/user-attachments/assets/8e14e861-9c09-42c4-b25e-b45c5b35f620" />


### 추천 상품 메인 카테고리
<img width="628" alt="mainCategory" src="https://github.com/user-attachments/assets/38d658b9-dfb7-4d3f-9bb1-c36a879ed592" />


### 추천 상품 서브 카테고리
<img width="729" alt="subCategory" src="https://github.com/user-attachments/assets/8026e248-b0b1-4147-be24-1f4434162882" />


<br>


## **API 명세 (API Specifications)**
- **목차:**
    - [AI 이미지 업로드 페이지 조회 API]
    - [AI 이미지 생성 API]
    - [AI 이미지 조회 API]
    - [AI 이미지 추천 특정 제품 조회 API]

---

### **AI 이미지 업로드 페이지 조회 API**

- `GET /api/v1/ai-images/upload`
- **권한:** 로그인한 사용자
- Response Body
    
    ```json
    {
      "status": 200,
      "message": "AI 이미지 생성이 가능합니다.",
      "data": {
        "uploadLimitPerDay": 1
      }
    }
    ```
    
- **처리 로직:**
    - AI 이미지 업로드를 위한 페이지 렌더링
        - 사용자는 일 최대 1회 이미지 생성 가능
        - 이미 이미지 생성 했다면, 요청 실패 처리
    - 사용자는 해당 페이지에서 자신의 데스크 사진을 업로드하고, AI 이미지 생성을 요청할 수 있음

<br>

### **AI 이미지 생성 API**

- `POST /api/v1/ai-images`
- **권한:** 로그인한 사용자
- **Request Body:** (multipart/form-data)
    
    ```bash
    ------WebKitFormBoundary7MA4YWxkTrZu0gW  
    Content-Disposition: form-data; name="prompt"
    
    미니멀하고 화이톤의 셋업
    ------WebKitFormBoundary7MA4YWxkTrZu0gW  
    Content-Disposition: form-data; name="attachment"; filename="faq_example.jpg"  
    Content-Type: image/jpeg
    
    (binary file contents of faq_example.jpg)
    ------WebKitFormBoundary7MA4YWxkTrZu0gW--
    
    ```
    
- **처리 로직:**
    1. 사용자 데스크 이미지를 업로드
    2. 업로드 이미지를 AI 서버로 전달하여 생성 요청
    3. AI 서버는 데스크 이미지 여부를 판별
        - 정상 데스크 이미지면 `prompt`(ex. 미니멀하고 화이톤의 셋업
        )를 기반으로 After 이미지 생성 및 반환
        - 데스크 이미지가 아니면 실패 응답 반환 (`422 Unprocessable Entity`)
    4. 생성된 After/Before 이미지 S3에 저장
    5. `ai_images` 테이블에 Before/After 경로 저장

<br>

### **AI 이미지 조회 API**

- `GET /api/v1/ai-images/{imageId}`
- **권한:** 로그인한 사용자
- **Response Body:**
    
    ```json
    {
      "status": 200,
      "message": "데스크 이미지 및 추천 제품 조회 성공",
      "data": {
        "image": {
          "imageId": 3101,
          "imageUrl": "https://cdn.yourapp.com/ai/3101.jpg",
          "createdAt": "2025-04-23T14:00:00Z"
        },
        "spots": [
          {
            "spotId": 1001,
            "spotName": "마우스",
            "centerX": 450,
            "centerY": 320,
            "product": {
              "productId": 501,
              "productName": "LED 무드등",
              "imageUrl": "https://cdn.yourapp.com/products/501.jpg",
              "price": 10000,
              "purchaseLink": "https://store.com/product/501",
              "isScrapped": true,
              "clickCount": 120,
              "scrapCount": 30,
              "weight": 1.2
            }
          },
          {
            "spotId": 1002,
            "spotName": "기계식 키보드",
            "centerX": 600,
            "centerY": 400,
            "product": {
              "productId": 503,
              "productName": "갈축 키보드",
              "imageUrl": "https://cdn.yourapp.com/products/503.jpg",
              "price": 35000,
              "purchaseLink": "https://store.com/product/503",
              "isScrapped": true,
              "clickCount": 85,
              "scrapCount": 15,
              "weight": 0.8
            }
          }
        ],
        "hasNext": false,
        "nextCursor": null
      }
    }
    
    ```
    
- **처리 로직:**
    - AI 생성 이미지를 조회
    - 이미지에 표시된 객체(spot) 중심 좌표(`centerX`, `centerY`) 기반으로 클릭 이벤트 설정
    - 사용자가 객체(spot)를 클릭하면
        - 서버로 해당 `spotId`를 보내고,
        - 해당 Spot에 맞는 추천 제품 리스트를 별도 조회

<br>

### **AI 이미지 추천 특정 제품 조회 API**

- `GET /api/v1/ai-images/{imageId}/spots/{spotId}`
- **권한:** 전체 사용자
- **Response Body:**
    
    ```json
    {
      "status": 200,
      "message": "추천 제품 상세 정보를 불러왔습니다.",
      "data": {
        "productId": 501,
        "productName": "우드 모니터 받침대",
        "vendor": "무인양품",
        "price": 10000,
        "imageUrl": "https://cdn.yourapp.com/products/501.jpg",
        "purchaseLink": "https://store.com/product/501"
      }
    }
    ```
    
- **처리 로직:**
    - 선택한 스팟(제품)에 대해 최저가 제품 및 추천 제품 목록 제공
    - 실제 구매 가능한 링크와 가격 포함하여 제공

<br>

## **기술 스택 (Technology Stack)**

- **Backend:** Java / Spring Boot
- **Database:** MySQL 8.0
- **Cache:** Redis (향후 추천 결과 캐싱 고려)
- **Storage:** AWS S3 (업로드 이미지 및 생성 이미지 저장)
- **External API:** AI 이미지 생성 서버, 네이버 쇼핑 API
- **Infrastructure:** AWS EC2, RDS, S3, CloudFront

<br>

## **향후 고도화 고려사항**

- AI 이미지 생성 요청 비동기 처리 및 완료 알림 기능 추가
- 사용자 개인 프롬프트를 AI 서버에 함께 전달하여 원하는 스타일, 분위기, 제품군을 반영한 **개인화된 데스크 셋업 이미지 생성** 기능 추가
- 요일별(월~일) 데스크 셋업 테마를 설정하여 사용자에게 다양한 컨셉 제공
    - 예: 월요일 - 미니멀 데스크, 화요일 - 게이밍 데스크, 수요일 - 생산성 데스크 등
- 스팟별 추천 상품 품질 향상을 위해 자체 상품 큐레이션 시스템 구축
- AI 이미지 및 추천 상품 클릭/구매 데이터 수집 → 개인화 추천 강화
- 추천 결과 캐싱 및 주기적 업데이트 전략 수립

<br>

<h1><strong>목표가 아닌 것 (Non-goals) (Optional)</strong></h1>
<aside>
<p>💡 <strong>이 섹션은 왜 필요한가요?</strong></p>
<ul>
<li>프로젝트의 범위를 명확히 합니다. "이번에는 여기까지 한다"를 정의하여, 관련 있지만 이번 범위에 포함되지 않는 내용을 명시합니다.</li>
<li>프로젝트가 불필요하게 커지는 것을 방지하고, 핵심 목표에 집중하도록 돕습니다.</li>
</ul>
</aside>

<h1><strong>사용 기술 (Optional)</strong></h1>
<aside>
<p>💡 <strong>이 섹션은 왜 필요한가요?</strong></p>
<p></p>
<ul>
<li>설계 및 기술자료에서 구현하는데 추가적으로 필요한 기술들을 명시합니다.</li>
</ul>
</aside>

<h1><strong>이외 고려사항들 (Other Considerations) (Optional)</strong></h1>
<p>💡 <strong>이 섹션은 왜 필요한가요?</strong></p>
<ul>
<li>주요 설계 외에 추가적으로 고민했거나, 특별히 주의해야 할 점, 혹은 내린 결정의 배경 등을 기록합니다.</li>
<li>성능, 보안, 확장성, 장애 대응 등 다양한 측면에서의 고려사항을 담을 수 있습니다.</li>
</ul>
</aside>
<h1><strong>함께 논의하고 싶은 내용 (Open Questions) (Optional)</strong></h1>
<aside>
<p>💡 <strong>이 섹션은 왜 필요한가요?</strong></p>
<ul>
<li>설계나 구현 과정에서 아직 결정되지 않았거나, 다른 팀/동료의 의견이 필요한 부분을 명시합니다.</li>
<li>협업을 촉진하고, 기술적인 결정에 대한 합의를 이끌어내는 데 도움을 줍니다.</li>
</ul>
</aside>

<h1><strong>용어 정의 (Glossary) (Optional)</strong></h1>
<aside>
<p>💡 <strong>이 섹션은 왜 필요한가요?</strong</p>
<ul>
<li>프로젝트 내에서 사용되는 특정 용어, 약어, 상태 값 등의 의미를 명확히 정의합니다.</li>
<li>팀원 간의 오해를 줄이고 원활한 의사소통을 돕습니다.</li>
</ul>
</aside>