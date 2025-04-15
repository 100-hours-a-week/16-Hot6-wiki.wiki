상위 문서: [클라우드 위키](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/Cloud-Wiki)

# CI 파이프라인 구축 설계

<br>

## 목차
> - [개요](#개요)
> - [CI 파이프라인 아키텍처 다이어그램](#ci-파이프라인-아키텍처-다이어그램)
> - [파이프라인 구성 명세](#파이프라인-구성-명세)
> - [설정 및 스크립트 명세](#설정-및-스크립트-명세)

<br>

## 개요

## CI도구 선택 및 필요성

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

### 아키텍처 다이어그램

![image](https://github.com/user-attachments/assets/1952daea-a200-4824-acce-f2d2a8b7dc49)

## 파이프라인 구성 명세

### Frontend

### Backend

### AI

## 설정 및 스크립트 명세

### Frontend

### Backend

### AI

## (옵션) 추가 자료