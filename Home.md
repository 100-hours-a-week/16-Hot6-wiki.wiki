# On The Top(OTT)

### 프로젝트 기간: 2025.03.31 - 2025.08.01 <br>
### [서비스 바로가기](https://onthe-top.com/)

<br>

##  목차
> - [프로젝트 소개](#프로젝트-소개)
> - [주요 기능](#주요-기능)
> - [팀원 소개](#팀원-소개)
> - [기술 스택](#기술-스택)
> - [개발 일정](#개발-일정)
> - [아키텍처 구조](#아키텍처-구조)
> - [API 명세서](#api-명세서)
> - [위키 보기](#위키-보기)

<br>

## 프로젝트 소개
- **이름**: On The Top(OTT)
- **목표**: 데스크테리어에 관심있는 사람들을 위해 생성형 AI 기반으로 퍼스널 데스크 특가 정보를 제공합니다.
   - 내 책상 이미지를 분석해 어울리는 아이템 이미지를 생성하고, 클릭하면 바로 구매할 수 있는 쇼핑 링크를 연결합니다.

<br>

## 주요 기능
본 서비스는 사용자의 데스크 환경을 분석하고, 어울리는 제품을 추천 및 구매할 수 있는 AI 기반 데스크테리어 플랫폼입니다. 사용자의 참여와 상호작용을 통해 개인화된 경험을 제공하며, 다음과 같은 주요 기능을 중심으로 서비스가 구성됩니다.

### 1. AI 기반 데스크 이미지 분석 및 추천
- 사용자가 업로드한 책상 이미지를 AI가 분석하여 데스크 환경을 인식하고, 어울리는 데스크 아이템을 자동 생성합니다.
- 생성된 추천 이미지는 Before/After 형식으로 제공되며, 사용자는 추천된 스타일을 시각적으로 비교하며 선택할 수 있습니다.
- 생성된 아이템에는 관련 태그(예: #LED조명, #게이밍의자 등)가 부여되어 검색 및 탐색이 용이합니다.
- 각 태그에는 최저가 상품 링크가 연결되어 있어, 즉시 구매가 가능합니다.

### 2. 데스크 셋업 커뮤니티 기능
- 사용자는 AI로 생성한 Before/After 이미지 또는 본인의 실제 데스크 셋업을 커뮤니티 게시글로 공유할 수 있습니다.
- 게시글에는 사용된 아이템 목록이 함께 작성되며, 다른 사용자들과 데스크 구성을 공유하고 피드백을 주고받을 수 있습니다.

### 3. 스크랩 기능 및 개인 콘텐츠 저장
- 커뮤니티 게시글 또는 추천된 아이템은 스크랩 기능을 통해 저장할 수 있으며, 마이페이지에서 다시 확인 가능합니다.
- 관심 있는 아이템이나 셋업 구성을 따로 모아보며 추후 구매 또는 참고가 가능합니다.

### 4. 특가 이벤트 및 포인트 기반 구매 시스템
- 특정 시간대(매일 오전 10시 등)에 한정된 수량의 특가 상품을 제공하는 정기 이벤트를 운영합니다.
- 커뮤니티 활동, AI 이미지 생성, 스크랩 등의 서비스 이용에 따라 포인트가 적립됩니다.
- 적립된 포인트를 활용하여 서비스 내에서 데스크 아이템을 직접 구매할 수 있으며, 현금 결제가 필요 없는 순환 구조를 유도합니다.

<br>

## 팀원 소개

| teddy.hwang<br>황준식 | ethan.park<br>박유찬 | guinness.park<br>박용준 | evan.an<br>안상운 | woody.lee<br>이동재 | brix.kim<br>김부영 |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="https://avatars.githubusercontent.com/u/139421149?v=4" width="120" /> | <img src="https://avatars.githubusercontent.com/u/109130875?v=4" width="120" /> | <img src="https://avatars.githubusercontent.com/u/50614833?v=4" width="120" /> | <img src="https://avatars.githubusercontent.com/u/170624032?v=4" width="120" /> | <img src="https://avatars.githubusercontent.com/u/62865217?v=4" width="120" /> | <img src="https://avatars.githubusercontent.com/u/195835914?v=4" width="120" /> |
| **풀스택** | **풀스택** | **클라우드** | **클라우드** | **인공지능** | **인공지능** |
| [@junsikhhh](https://github.com/junsikhhh) | [@Parkyuchan](https://github.com/Parkyuchan) | [@flydog98](https://github.com/flydog98) |                    [@luckyPrice](https://github.com/luckyPrice)                     |                   [@ehdwo0427](https://github.com/ehdwo0427)                   |                [@thplus](https://github.com/thplus)                |


<br>

## 기술 스택

| 분류 | 기술 |
|------|------|
| Frontend | Ex) React, TypeScript |
| Backend | Ex) Spring Boot |
| DevOps | AWS, GCP, GitHub Actions, Docker, Kubernetes, Nginx |
| AI | Ex) YOLOv8, CLIP, DALL-E |

<br>

## 개발 일정

| 기간 | 주요 작업 |
|------|-----------|
| 03/31 ~ 04/11 | 기획 |
| 04/14 ~ 04/25 | 디자인 |
| 04/28 ~ 05/09 | 개발 |
| MM/DD ~ MM/DD | 테스팅 및 1차 배포 |

<br>

## 아키텍처 구조
> (이미지 혹은 도식 첨부)

<br>

## API 명세서
- [Google Sheet](https://docs.google.com/spreadsheets/d/1ODmOVP8RF3Lk_BRo6_s3jGucKLqFuXCuI9iDw80vDJ0/edit?gid=1878554884#gid=1878554884)

<br>

## 위키 보기
- [Frontend Wiki](https://github.com/100-hours-a-week/16-sample-wiki/wiki/Frontend-Wiki)
- [Backend Wiki](https://github.com/100-hours-a-week/16-sample-wiki/wiki/Backend-Wiki)
- [AI Wiki](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/AI-Wiki)
- [Cloud Wiki](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/Cloud-Wiki)