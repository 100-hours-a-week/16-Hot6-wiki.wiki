# Naver Shopping API

Naver에서 제공하는 검색 API를 통해 추천 아이템 가격, 링크, 이미지를 return 할 수 있다.

예시 코드
```python
import requests
import json

# 네이버 API 인증 정보
client_id = "..."          # ← 여기에 본인의 Client ID
client_secret = "..."  # ← 여기에 본인의 Client Secret

# 테스트용 추천 아이템 리스트
recommended_items = [
    "마우스",
    "데스크 매트",
    "기계식 키보드",
    "무선 충전기",
    "탁상용 미니 식물"
]

def search_naver_shop(query, display=3):
    url = f"https://openapi.naver.com/v1/search/shop.json"
    headers = {
        "X-Naver-Client-Id": client_id,
        "X-Naver-Client-Secret": client_secret
    }
    params = {
        "query": query,
        "display": display
    }
    response = requests.get(url, headers=headers, params=params)
    if response.status_code == 200:
        return response.json()["items"]
    else:
        print(f"Error {response.status_code}: {response.text}")
        return []

# 결과 수집
search_results = {}

for item in recommended_items:
    print(f"\n🔍 Searching for: {item}")
    results = search_naver_shop(item)
    search_results[item] = results
    for i, product in enumerate(results):
        print(f"{i+1}. {product['title']} - {product['lprice']}원")
        print(f"   링크: {product['link']}")
        print(f"   이미지: {product['image']}\n")

# Optional: 전체 JSON 결과를 파일로 저장하고 싶다면
# with open("naver_search_results.json", "w") as f:
#     json.dump(search_results, f, indent=2, ensure_ascii=False)
```

출력 결과

```
🔍 Searching for: 마우스
1. 로지텍 로지텍G G102 2세대 LIGHTSYNC 블랙 - 21990원
   링크: https://search.shopping.naver.com/catalog/52821285480
   이미지: https://shopping-phinf.pstatic.net/main_5282128/52821285480.20250219134240.jpg

2. 로지텍 MX MASTER 3S 그래파이트 - 129890원
   링크: https://search.shopping.naver.com/catalog/52648750882
   이미지: https://shopping-phinf.pstatic.net/main_5264875/52648750882.20250124152551.jpg

3. 로지텍 시그니처 M650 그래파이트 - 38670원
   링크: https://search.shopping.naver.com/catalog/52649429437
   이미지: https://shopping-phinf.pstatic.net/main_5264942/52649429437.20250124164326.jpg


🔍 Searching for: 데스크 매트
1. 카이젠스 데스커 호환 <b>책상매트</b> 보호커버 DSK-6(1100x590) - 19960원
   링크: https://smartstore.naver.com/main/products/6195178550
   이미지: https://shopping-phinf.pstatic.net/main_8373967/83739678127.2.jpg

2. 국내산 <b>데스크 매트</b> 가죽 데스크 패드 책상 덮개 깔판 맞춤 제작 - 15900원
   링크: https://smartstore.naver.com/main/products/10529609411
   이미지: https://shopping-phinf.pstatic.net/main_8807411/88074114771.jpg

3. 와이드 <b>데스크매트</b> 논슬립 책상 패드 커버 덮개 보호 깔판 깔개 베이직데이 - 11900원
   링크: https://smartstore.naver.com/main/products/2456322230
   이미지: https://shopping-phinf.pstatic.net/main_1336082/13360829096.2.jpg


🔍 Searching for: 기계식 키보드
1. 키크론 K10 PRO SE2 레트로 무선 <b>기계식 키보드</b> 애플 맥 블루투스 저소음 바나나축 - 119000원
   링크: https://smartstore.naver.com/main/products/10310833443
   이미지: https://shopping-phinf.pstatic.net/main_8785533/87855337549.17.jpg

2. AULA F87Pro 유무선 독거미 한글 <b>기계식 키보드</b> 펀키스 국내 정품 올리비아 화이트, 회목축 V4 - 62000원
   링크: https://smartstore.naver.com/main/products/10533419896
   이미지: https://shopping-phinf.pstatic.net/main_8807792/88077925257.jpg

3. 그루브스톤 GV10 수제풀윤활 104키 유선 <b>기계식키보드</b> 클라리온P GA 저소음밀키축 38g - 164000원
   링크: https://smartstore.naver.com/main/products/10392743950
   이미지: https://shopping-phinf.pstatic.net/main_8793724/87937248809.10.jpg


🔍 Searching for: 무선 충전기
1. QI2 갤럭시 워치 아이폰 고속 <b>무선 충전기</b> 애플 맥세이프 충전 3IN1 거치대 - 46900원
   링크: https://smartstore.naver.com/main/products/10765675747
   이미지: https://shopping-phinf.pstatic.net/main_8831018/88310181737.1.jpg

2. 삼성 스마트 싱스 스테이션 (25W 초고속 충전기+1.8M케이블+갤럭시 고속 <b>무선충전기</b>) - 49900원
   링크: https://smartstore.naver.com/main/products/7933047617
   이미지: https://shopping-phinf.pstatic.net/main_8547754/85477547940.9.jpg

3. 만렙 맥세이프 충전기 애플워치 3in1 <b>무선충전기</b> 아이폰16 호환 - 32900원
   링크: https://smartstore.naver.com/main/products/6207554973
   이미지: https://shopping-phinf.pstatic.net/main_8375205/83752054550.13.jpg


🔍 Searching for: 탁상용 미니 식물
1. 핑크싱고니움 공기정화<b>식물</b> <b>탁상용 미니</b>화분 - 17000원
   링크: https://smartstore.naver.com/main/products/5922645777
   이미지: https://shopping-phinf.pstatic.net/main_8346714/83467145265.jpg


2. 푸테리스 행잉<b>식물</b> <b>탁상용 미니</b>초음파가습기 대형가습기 병원용 - 26330원
   링크: https://smartstore.naver.com/main/products/10277803462
   이미지: https://shopping-phinf.pstatic.net/main_8782230/87822307286.jpg

3. 꽃다발 정원 인공 스타 장식 웨딩 <b>식물</b> <b>미니</b> <b>탁상</b> 시뮬레이션 Cm blue 1PC - 36000원
   링크: https://smartstore.naver.com/main/products/11691717130
   이미지: https://shopping-phinf.pstatic.net/main_8923622/89236227597.jpg
```