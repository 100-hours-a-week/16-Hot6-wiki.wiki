상위 문서: [클라우드 위키](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/Cloud-Wiki)  
관련 문서: [클라우드 WHY? 문서](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C)

# CI 파이프라인 구축 설계

<br>

## 목차
> - [개요](#개요)
> - [CI 파이프라인 아키텍처 다이어그램](#ci-파이프라인-아키텍처-다이어그램)
> - [파이프라인 구성 명세](#파이프라인-구성-명세)
> - [설정 및 스크립트 명세](#설정-및-스크립트-명세)

<br>

## 개요

이 문서는 본 프로젝트의 CI(Continuous Integration) 파이프라인 설계와 구성에 대한 설명을 제공합니다.

CI는 코드가 GitHub 저장소에 push되었을 때, 자동으로 테스트 및 빌드를 수행하고, 결과물(artifact)을 업로드하여 배포 준비 상태로 만드는 자동화 절차입니다.

본 문서에서는 다음을 다룹니다:

- CI를 도입하게 된 필요성과 효과
- GitHub Actions를 CI 도구로 선택한 이유와 다른 도구와의 비교 분석
- 전체 CI 아키텍처 다이어그램과 흐름도
- Frontend(React), Backend(Spring Boot), AI(FastAPI) 각각에 대해 개별적으로 정의된 CI 구성과 동작 방식
- GitHub Actions 워크플로 스크립트 명세

이 프로젝트는 **CI와 CD를 분리**하여, 빌드 결과물을 GitHub Actions의 artifact로 업로드한 뒤, **Cloud Engineer가 수동 배포**를 수행하는 구조를 채택하고 있습니다.

## CI 필요성 및 도구 선택

### CI 필요성

CI는 코드의 변경 사항을 자동으로 통합하는 과정입니다. 단순히 코드의 형상을 일치시키기 위한 목적이 아니라, 린팅, 테스팅 등을 포함하여 "정말 사용할 수 있는 코드" 상태로 통합하는 것을 말합니다.

#### 1. 빅뱅 배포 실험에서 마주한 문제

프로젝트 초기, 저희 팀은 자동화된 빌드·배포 파이프라인 없이, EC2 인스턴스에 접속하여 `git pull` → `빌드` → `실행`을 직접 수행하는 **수작업(Big Bang) 배포 방식**을 선택했습니다.

이 방식은 학습 부담이 없고, 별도의 도구 없이 빠르게 결과를 확인할 수 있다는 장점이 있었습니다. 그러나 다음과 같은 **실제 실패 경험**을 통해 한계가 명확히 드러났습니다.

- **문제 상황:**
  - 백엔드 서버는 정상 동작 중이었으나, 배포 중 프론트엔드(React) `npm run build` 과정에서 **메모리 부족(OOM)**이 발생해 빌드가 실패함
  - 서비스 운영 자체는 수백 MB로 가능했지만, 빌드에는 2~4GB 이상의 메모리가 필요했던 것
  - EC2 t2.micro 환경에서는 이를 감당할 수 없어, 결국 swap 메모리를 수동 설정해 해결해야 했음

- **그 외 겪었거나 예상되는 어려움:**
  - 로컬(macOS)에서는 문제 없이 빌드되던 코드가, 서버(Ubuntu)에서는 패키지 호환성 문제로 실패
  - 팀원이 늘어나면서 누가, 어떤 환경에서, 어떤 명령어로 배포했는지 이력을 추적하기 어려워짐
  - 실수로 테스트하지 않은 상태에서 배포해, 프로덕션 장애가 발생할 가능성도 높아짐

이러한 경험은 단순히 "수동 배포가 귀찮다"는 수준의 문제가 아니라,
**서비스 안정성과 팀 협업의 리스크**로 이어질 수 있는 구조적 문제임을 보여주었습니다.

#### 2. CI 도입이 왜 해답인가?

CI는 다음과 같은 방식으로 위 문제들을 해소해줍니다.

| 빅뱅 배포에서 겪은 문제 | CI를 통한 해결 |
|----------------------|-----------------------------|
| 빌드 시 서버 메모리 부족 | GitHub Actions에서 외부 빌드 → EC2에는 실행만 |
| 환경 간 패키지 호환 문제 | 통일된 OS/버전에서의 자동 빌드 및 테스트 수행 |
| 테스트 없이 배포되는 문제 | push 시 자동 유닛 테스트 수행, 실패 시 배포 불가 |
| 배포 방식 일관성 부족 | 모든 빌드/테스트 작업이 기록되고 공유됨 |
| 실수 방지 어려움 | Step-by-step으로 검증된 자동화 파이프라인 구성 가능 |

특히, **EC2 인스턴스는 서비스를 실행하는 데 필요한 최소 자원만 확보하면 되며**, 빌드는 GitHub Actions 같은 외부에서 처리되므로 **운영 안정성과 비용 측면** 모두에서 효과적인 구조가 됩니다.

#### 결론

**"CI가 좋아서 도입했다"가 아니라, "CI 없이 실제로 해봤더니 한계가 명확했고, 직접 겪은 문제를 해결하려고 도입했다"** 는 것이 저희 팀의 진짜 이유입니다.

이러한 경험을 바탕으로, 저희는 **서비스 품질과 배포 안정성을 확보하기 위해 CI는 반드시 필요하다고 판단했습니다.**
### CI 도구 비교 표

| 항목                | GitHub Actions                   | Jenkins                                  | CircleCI                                   | Travis CI                               | GitLab CI                            |
|---------------------|----------------------------------|-------------------------------------------|---------------------------------------------|----------------------------------------|--------------------------------------|
| 실행 환경           | GitHub 제공 서버 (Self-hosted 지원) | Self-hosted                             | Self-hosted 기반 (Cloud 지원)             | Self-hosted 기반 (Cloud 지원)         | GitLab.com 또는 Self-hosted 지원     |
| 유연성              | 중간 (Marketplace 확장 활용)     | 매우 높음 (플러그인 수백 개 지원)        | 높음 (Orbs 및 고급 config 지원)            | 낮음                                   | 중간 ~ 높음                          |
| 설치 및 유지보수    | 없음 (GitHub 기반 자동 제공)     | 필요 (운영/보안 포함 유지보수 수반)       | 없음 (Cloud 환경), 있으면 Self-hosted       | 없음 (Cloud 환경 기준)                | 선택적 (Self-hosted 시 유지 필요)   |
| 커스터마이징        | Matrix 빌드, 환경별 조건 분기 등 | 고도 커스터마이징 지원                   | Orbs 기반 확장 및 파라미터화 빌드 지원      | 기본 설정만 허용                       | Stage/Job/Parallel 등 구성 유연      |
| 시크릿 관리         | GitHub Secrets                   | 서버 설정 or OS 환경변수                  | 프로젝트 수준에서 키 관리                   | 제한적                                | GitLab Settings 또는 Vault 활용 가능 |
| 트리거 방식         | Push, PR, CRON, Manual 등 다양   | Webhook, Polling                         | Push, PR, CRON                             | Push, PR                              | Push, PR, Merge Request, Manual 등   |
| UI 및 로그 가시성   | 우수 (GitHub UI 내 확인)         | 부족 (플러그인 필수)                     | 우수 (실시간 로그 제공)                    | 보통 (간단한 로그 제공)               | 우수 (로그 세분화 지원)             |
| 무료 사용 범위      | 무료 (Public은 2,000분/월 제공)   | 없음 (직접 관리 필요)                    | 제한적 (무료 요금제 존재)                   | Public은 무료, Private는 유료         | Public 무료, Private 일부 제한 존재 |

### 도구별 장단점 정리

#### ✅ GitHub Actions

**장점**
- GitHub 생태계에 최적화 (PR/Merge 기반 흐름에 자연스럽게 연결됨)
- 다양한 이벤트 기반 트리거 (Push, PR, Issue, Release 등)
- MarketPlace를 통한 수천 개의 Action 재사용 가능
- macOS, Linux, Windows 등 다양한 실행 환경

**단점**
- GitHub 외 저장소 사용 시 제약이 있음
- Self-hosted runner 관리가 복잡할 수 있음
- 로그 필터링, 세션 내 상태 공유 등에 제약 있음

**정리**
- GitHub 생태계 통합 가능(PR, push, Issue, Branch 등과 유연한 통합)
- 러닝 커브 낮음
- 오픈소스 Actions로 다양한 동작 가능(Marketplace)
- 퍼블릭의 경우 무료 제공 시간
- 도입하기로 결정

---

#### ❌ Jenkins

**장점**
- 플러그인을 통한 무한한 커스터마이징
- 온프레미스 환경에서 자유롭게 구성 가능
- Groovy 기반 Pipeline Script 작성 가능
- 병렬 처리, 멀티 노드, 조건 분기 등 복잡한 로직 가능

**단점**
- 설치/운영에 높은 러닝 커브 존재
- 보안, 백업, 버전 충돌 문제 자주 발생
- 현대 DevOps 흐름에 비해 UI가 부족하고 불편함

**정리**
- 서버 설치 및 유지보수 필요
- Groovy DSL 학습 필요로 러닝 커브 높음
- 플러그인 호환성 관리가 번거롭고 보안 리스크 존재
- 도입하지 않음

---

#### ❌ CircleCI

**장점**
- Docker 기반의 빠른 빌드 처리 및 캐싱 기능
- 병렬 처리/매트릭스 빌드 등 성능 최적화 기능 탑재
- Orbs(재사용 가능한 config) 제공
- 다양한 언어 및 OS 지원

**단점**
- 요금제가 복잡하고 무료 사용에 제약 존재
- 비직관적인 문법과 설정 (초기 진입장벽 있음)
- 비공식 리전의 느린 빌드 속도

**정리**
- 강력한 기능은 유료 요금제에서 제공됨
- 기본 제공 시간이 적어 비용 부담 발생 가능
- 도입하지 않음

---

#### ❌ Travis CI

**장점**
- 단순한 `.travis.yml` 하나로 시작 가능
- GitHub 연동이 간단하며 빠른 셋업
- 오픈소스 프로젝트에 적합 (무료 지원)

**단점**
- 상용 서비스에 적합하지 않음 (기능 제약 많음)
- 최근 사용자 수 및 커뮤니티가 감소 추세
- 일부 기능은 유료 전환 (private repo 기준)

**정리**
- 상업적 변화 이후 무료 플랜 제한적
- 커뮤니티 규모가 줄어들며 유지가 불안정
- 도입하지 않음

---

#### ❌ GitLab CI

**장점**
- GitLab과 완전히 통합된 DevOps 툴체인
- `.gitlab-ci.yml` 하나로 배포까지 연계 가능
- 환경변수/시크릿 관리, 자동화 스크립트 작성 용이
- Auto DevOps와 GitOps 기능 제공

**단점**
- GitHub 사용자에겐 도입 장벽이 있음
- CI/CD 외 GitLab 사용을 전제함 (전체 툴셋 필요)
- Auto DevOps 자동 구성은 일부 제약이 따름

**정리**
- 코드 형상 관리로 GitLab을 사용하지 않음
- 따라서 GitHub 기반 프로젝트와 통합 어려움.
- 도입하지 않음

## CI 파이프라인 아키텍처 다이어그램

### CI 파이프라인 다이어그램

![image](https://github.com/user-attachments/assets/faf8d2c7-a98a-4ec0-a217-458cd43c47bb)

### 아키텍처 다이어그램

![image](https://github.com/user-attachments/assets/6a395c2a-2ed1-4f4a-b99c-b022c24a462a)

## 파이프라인 구성 명세

### Frontend

| 항목            | 내용 |
|------------------|------|
| **빌드 도구**       | `npm` |
| **산출물**         | `build/` 디렉터리 (정적 파일) |
| **CI 단계 작업**   | 의존성 설치, 빌드, artifact 업로드 |
| **테스트 방법**      | `npm test -- --watchAll=false` (Jest 기반 유닛 테스트) |
| **CD 방식**       | 수동 복사 후 GCE에서 Nginx에 연동 |
| **Artifact 위치** | GitHub Actions Artifact |

[Push] → [npm install] 
        → [npm test] 
        → [npm run build] 
        → [build/ 디렉터리 Artifact 업로드]

### Backend

| 항목            | 내용 |
|------------------|------|
| **빌드 도구**       | `Gradle` |
| **산출물**         | `.jar` 파일 |
| **CI 단계 작업**   | Gradle 빌드, 테스트, JAR 생성 및 업로드 |
| **테스트 방법**      | `./gradlew test` (Spring 기반 유닛 및 통합 테스트) |
| **CD 방식**       | 수동으로 JAR 파일을 서버에 전송하여 실행 |
| **환경변수 주입**   | `SPRING_PROFILES_ACTIVE`, DB credentials 등 |
| **Artifact 위치** | GitHub Actions Artifact |

[Push] → [./gradlew test] 
        → [./gradlew build] 
        → [build/libs/*.jar Artifact 업로드]

### AI

| 항목            | 내용 |
|------------------|------|
| **빌드 도구**       | 없음 |
| **산출물**         | `.py` 소스, 모델 파일, `requirements.txt` |
| **CI 단계 작업**   | 소스 코드 패키징, 의존성 확인, artifact 업로드 |
| **테스트 방법**      | `pytest`를 통한 유닛 테스트 |
| **CD 방식**       | 수동 복사 후 서버에서 FastAPI 실행 |
| **Artifact 위치** | GitHub Actions Artifact |

[Push] → [pytest 실행] 
        → [requirements.txt + 소스 패키징] 
        → [artifact/ 디렉터리 업로드]

## 설정 및 스크립트 명세

### Frontend

```yaml
name: Frontend CI

on:
  push:
    branches: [main, dev]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Install dependencies
        run: npm install

      - name: Run unit tests
        run: npm test -- --watchAll=false

      - name: Build React App
        run: npm run build

      - name: Upload build as artifact
        uses: actions/upload-artifact@v3
        with:
          name: frontend-build
          path: build/
```

### Backend

```yaml
name: Backend CI

on:
  push:
    branches: [main, dev]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v3

      - name: Set up JDK
        uses: actions/setup-java@v3
        with:
          distribution: 'temurin'
          java-version: '17'

      - name: Grant execute permission for gradlew
        run: chmod +x ./gradlew

      - name: Run unit tests
        run: ./gradlew test

      - name: Build with Gradle
        run: ./gradlew clean build

      - name: Upload jar as artifact
        uses: actions/upload-artifact@v3
        with:
          name: backend-jar
          path: build/libs/*.jar
```

### AI

```yaml
name: AI Server CI

on:
  push:
    branches: [main, dev]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v3

      - name: Set up Python
        uses: actions/setup-python@v4
        with:
          python-version: '3.10'

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run unit tests
        run: |
          if [ -d "tests" ]; then
            pytest tests
          else
            echo "No test directory found. Skipping tests."
          fi

      - name: Package AI application
        run: |
          mkdir -p artifact
          cp -r ai_app/* artifact/
          cp requirements.txt artifact/

      - name: Upload AI artifact
        uses: actions/upload-artifact@v3
        with:
          name: ai-server
          path: artifact/
```