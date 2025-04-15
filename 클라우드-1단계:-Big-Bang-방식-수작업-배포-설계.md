상위 문서: [클라우드 위키](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/Cloud-Wiki)

# Big Bang 방식 수작업 배포 설계

<br>

## 목차
> - [도입 배경](#도입-배경)
> - [수작업 배포 아키텍처 다이어그램](#수작업-배포-아키텍처-다이어그램)
> - [배포 절차 설명서](#배포-절차-설명서)
> - [한계 분석](#한계-분석)

<br>

## 도입 배경

#### 1. 현행 배포 방식 분석

현재 프로젝트는 초기 단계로, 자동화된 배포 파이프라인이 구축되지 않은 상태이다.
이에 따라 Big Bang 방식의 수작업 배포를 통해 전체 시스템(FE, BE, AI 등)을 한번에 구축하고 배포하는 접근을 사용하고 있다.

이는 개발 완료 후 전체 결과물을 한 번에 서버에 반영하는 방식으로, 단기적인 배포가 필요한 MVP 또는 초기 서비스에서는 단순하고 빠르게 적용할 수 있는 장점이 있다.

### 선택한 배포 방식

- 빌드와 배포를 **로컬 또는 EC2 내부에서 수동으로 수행**
- 빌드된 산출물(.jar 등)을 직접 복사 또는 압축하여 서버에 배포
- 배포 대상은 FE(React) 빌드 파일, BE(Spring) 서버, AI 서버로 구성됨
- EC2 단일 인스턴스 또는 각 컴포넌트별 수동 접근 방식

---

### 예상되는 장점

| 항목 | 설명 |
|------|------|
| 단순한 구조 | 자동화 툴 없이도 CLI로 바로 배포 가능 |
| 초기 비용 낮음 | 인프라나 자동화 설계 없이 바로 배포 가능 |
| 빠른 실험 가능 | 프로젝트 초기 프로토타입 단계에 적합 |
| 외부 툴 미사용 | GitHub Actions, S3, CodeDeploy 등 불필요 |

---

### 예상되는 단점

| 항목 | 설명 |
|------|------|
| 수동 오류 가능성 | 빌드/배포 시 경로, 파일 누락 가능성 존재 |
| 서비스 중단 위험 | 전체 시스템 교체 방식으로 무중단 배포 어려움 |
| 롤백 어려움 | 이전 상태 복원 불가 (별도 백업 필요) |
| 메모리 한계 | 빌드 중 OOM 발생 가능 (특히 Next.js SSR) |
| 자동화 부재 | CI/CD 파이프라인이 없으므로 확장성 낮음 |

---

### 정리

Big Bang 수작업 배포는 프로젝트 초기에는 유효하지만,
서비스가 커지거나 팀원이 늘어날 경우 **자동화된 CI/CD 파이프라인으로의 전환이 필수적**이다.  
또한 빌드와 배포 과정에서 발생하는 메모리 문제, 사람에 의존한 절차 등은 점차 **리스크로 누적**되므로, 이후 단계에서 **CI 설계**, 그리고 **CD 설계**를 통해 개선할 예정.

---

## 수작업 배포 아키텍처 다이어그램

![image](https://github.com/user-attachments/assets/08139cfc-60ed-4fe4-8f9e-b14635fe4ef6)


## 배포 절차 설명서

### FE

```bash
#!/bin/bash

# 1. 저장소 이동 및 최신 코드 pull
cd ~/onthetop-frontend || exit
git pull origin main

# 2. Node.js 및 의존성 설치 (최초 1회만 필요)
if ! command -v node > /dev/null; then
  echo "Installing Node.js via nvm..."
  curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
  source ~/.bashrc
  nvm install 18
  nvm use 18
fi

# 3. 의존성 설치
npm install

# 4. 환경 변수 파일 설정
cp .env.production .env

# 5. 정적 빌드
npm run build

# 6. Nginx 대상 디렉터리에 빌드 파일 복사
sudo cp -r build/* /var/www/onthetop

```

### BE

```bash
#!/bin/bash

# 1. 저장소 이동 및 최신 코드 pull
cd ~/onthetop-backend || exit
git pull origin main

# 2. JDK 확인
if ! command -v java > /dev/null; then
  echo "⚠️  Java 설치 필요"
  exit 1
fi

# 3. 빌드 실행
chmod +x ./gradlew
./gradlew clean build

# 4. 실행 중이던 프로세스 중지 (예: 기존 백엔드)
pkill -f 'onthetop-backend'

# 5. 새 JAR 실행
nohup java -jar build/libs/*.jar --spring.profiles.active=prod > app.log 2>&1 &

```

### AI

```bash
#!/bin/bash

# 1. 저장소 이동 및 최신 코드 pull
cd ~/onthetop-ai || exit
git pull origin main

# 2. Python 환경 설정
if ! command -v python3 > /dev/null; then
  echo "⚠️  Python3 설치 필요"
  exit 1
fi

# 3. 가상환경 생성 및 활성화 (최초 1회)
if [ ! -d "venv" ]; then
  python3 -m venv venv
fi
source venv/bin/activate

# 4. 의존성 설치
pip install --upgrade pip
pip install -r requirements.txt

# 5. FastAPI 실행 (백그라운드 실행 예시)
pkill -f 'uvicorn'
nohup uvicorn app.main:app --host 0.0.0.0 --port 8000 > ai.log 2>&1 &

```

## 결과 및 한계 분석

![image](https://github.com/user-attachments/assets/0584171e-0ced-495b-a805-afcab376f4ba)


### 장점
---

| 항목 | 설명 |
|------|------|
|빠르고 간단한 배포 가능|별도의 자동화 도구 없이 바로 배포 가능하여 초기 단계 실험 및 서비스 오픈 속도 향상|
|전체 시스템을 한번에 배포|FE, BE, AI 등 모든 서비스 버전을 동시에 관리 가능|
|학습 비용 없음|Docker, Github Actions, S3 등 외부 기술 도입 없이 바로 적용 가능|
|최소한의 비용|추가 리소스나 별도 서버 필요 없음|

### 단점

#### 1. **빌드 시 메모리**

기존 서버가 서비스를 안정적으로 운영하는 데는 약 **300~500MB**의 메모리면 충분하다. 그러나 `next build`와 같은 SSR 프레임워크의 빌드 과정에서는 내부적으로 페이지 사전 렌더링, 번들링, 최적화 작업이 이뤄지면서 **최소 2~4GB** 이상의 메모리를 요구.  

만약 EC2 t2.micro 같은 저사양 인스턴스에서 직접 빌드를 수행하게 되면, 메모리 부족(OOM)으로 인해 빌드가 실패하거나, 서버가 다운되는 위험이 있음.

실제로 간이 빅뱅 배포를 진행하는 와중에 메모리 부족 문제가 생겨서 메모리 swap으로 문제 해결.

이러한 이유로 **빌드 서버와 운영 서버를 분리** 해야 할것 같음.  
GitHub Actions와 같은 CI 툴을 통해 외부에서 빌드를 수행하고, 빌드 결과물만 EC2 운영 서버에 배포하는 방식으로 빅뱅 배포의 메모리 문제를 효과적으로 해결하는 방안.

이러한 구조를 도입하면 운영 서버는 최소 자원만 사용하여 서비스를 유지할 수 있고, 빌드로 인한 리스크 없이 안정적인 배포가 가능해짐.

---

#### 2. 서비스 중단 가능성

Big Bang 방식 특성상 서버를 직접 내려서 빌드 및 배포를 수행하기 때문에 서비스 이용 중인 사용자 입장에서 갑작스러운 서비스 중단이 발생할 수 있음.

또한 배포 과정 중 문제가 발생하면 빠른 롤백이 어렵고, 재배포까지 서비스 불안정이 지속될 수 있음.

---

#### 3. 수작업 배포로 인한 실수 가능성

- 파일 누락
- 잘못된 환경변수 설정
- 빌드 누락
- 의존성 미설치 등  
사람에 의존한 배포 방식의 한계로 인해 운영 리스크가 존재.

---

#### 4. 자동화 부재로 인한 관리 어려움

- 반복되는 배포 작업 발생
- 배포자 숙련도에 따라 배포 품질 편차 발생
- 배포 이력 관리 미흡
- 협업 확장성 저하

---

## 최종 결론 및 향후 계획

Big Bang 방식 수작업 배포는 프로젝트 초기 단계에서는 빠르게 결과를 낼 수 있었고, 운영 리소스와 별도의 자동화 인프라가 필요 없다는 장점이 있음.  

하지만 실제 배포 과정에서 예상했던 여러 한계점들이 명확하게 드러남.

특히,
- Next.js 빌드 과정에서 메모리 부족(OOM) 발생
- 서비스 중단 위험
- 반복적인 수작업 배포의 비효율
- 운영 안정성 저하
등의 문제가 반복적으로 발생함.

이를 해결하기 위해 팀 내부 토론을 진행한 결과,  
*운영 서버는 서비스 실행만 담당하고, 빌드 및 배포 작업은 외부 빌드 서버 또는 자동화 파이프라인에서 처리하는 구조*로 전환하는 것이 필요하다는 결론에 도달.

---

## 결정 사항

| 내용 | 비고 |
|------|------|
|CI 파이프라인 도입|GitHub Actions를 활용하여 빌드, 테스트, 산출물 생성 자동화|
|CD 파이프라인 도입|빌드 산출물(.next, dist 등)을 운영 서버로 자동 전송 및 배포|
|운영 서버 역할 최소화|운영 EC2는 빌드 수행 금지, 실행 전용|
|수동 배포 → 자동화 전환|Big Bang 수작업 배포 방식은 초기 대응용으로만 유지|

---

## 향후 계획

1. CI 파이프라인 설계
   - Github Actions Workflow 구성
   - 빌드 / 테스트 자동화
   - 빌드 산출물 압축 및 관리

2. CD 파이프라인 설계


3. 파이프라인 구축 후 테스트 및 개선
   - 초기 단순 배포 → 점진적 무중단 배포 고도화 예정
