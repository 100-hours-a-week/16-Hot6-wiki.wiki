> - [Docker](#docker)
>   - [왜 Docker를 도입했나요?](#왜-docker를-도입했나요)
>   - [왜 Docker가 있어야 포트 단위 Blue-Green을 할 수 있나요?](#왜-docker가-있어야-포트-단위-blue-green을-할-수-있나요)
>   - [왜 docker-compose를 사용했나요?](#왜-docker-compose를-사용했나요)
>   - [왜 secret-manager를 사용하나요?](#왜-secret-manager를-사용하나요)
>   - [왜 prod에서 HTTPS LB와 Nginx를 동시에 사용하나요?](#왜-prod에서-https-lb와-nginx를-동시에-사용하나요)

## Docker

### 왜 Docker를 도입했나요?

Docker는 단순한 실행 환경 이상의 의미를 가집니다.
저희 팀은 특히 **배포 전략의 개선과 인프라 자동화 기반 마련**을 위해 Docker 도입을 결정했고, 이 선택은 이후 **Blue-Green 포트 전환 전략**과 **Terraform 기반 인프라 관리**로까지 자연스럽게 확장되었습니다.

#### 1. Blue-Green 배포 전략의 핵심 기반

기존에는 GCP에서 **인스턴스를 통째로 새로 생성**하고, LB Target Group을 전환하며 배포를 수행했습니다.
그러나 이 방식은 리소스 낭비가 많고, 인프라 레벨의 전환이라 **비용과 복잡도 측면에서 부담**이 컸습니다.

Docker 도입 이후,
- **인스턴스는 유지하고 컨테이너만 포트 단위로 전환**하는 구조가 가능해졌고,
- Blue-Green 전환도 **실행 중인 포트만 바꿔서 트래픽을 전환**하면 되는 구조로 간소화되었습니다.

> 이 전략은 **Terraform으로 인프라를 유지한 채, 실제 서비스만 유연하게 전환할 수 있는 환경**을 마련해 주었고,
> 결과적으로 **테라폼 도입 기반**까지 연결되는 핵심적인 전환점이 되었습니다.

#### 2. "로컬에선 되는데, 서버에선 안 돼요" 현상 해결

프로젝트 초기에 FastAPI 기반의 AI 서버를 배포하던 중,  
개발자마다 Python 환경이 달라서 발생하는 **의존성 충돌 문제**가 빈번하게 발생했습니다.

- Python 버전 차이, pip 패키지 버전 충돌
- 로컬에선 정상 동작하던 코드가 서버에서는 ImportError
- venv 디렉토리 누락, 경로 불일치 등 운영 환경에서의 예외

> Docker를 도입하면서 **동일한 이미지 안에 모든 실행 환경을 캡슐화**했고,  
> 이제는 “로컬 = 서버”인 구조로 안정성이 확보되었습니다.

#### 3. 재현 가능한 테스트 환경 확보

AI 서버는 모델을 로드하고, vector DB를 참조하며, OpenAI/Gemini API와 통신합니다.  
이 과정에서 테스트를 위해 **매번 개발 서버를 직접 띄우는 일은 시간과 비용이 너무 컸습니다.**

- 로컬에서 Docker로 컨테이너를 실행하면,
- 동일한 dependency, 동일한 환경에서,
- 빠르게 테스트 및 디버깅 가능

> 즉, **운영과 동일한 환경에서의 개발 및 테스트가 가능해졌고**,  
> GitHub Actions 등 CI/CD 파이프라인에서도 **동일한 Docker 환경에서 빌드 및 테스트**가 가능해졌습니다.

#### 4. FastAPI와 같은 Python 백엔드는 컨테이너화가 특히 용이

Spring Boot는 `.jar` 파일 하나로 실행되기 때문에 배포가 단순한 반면,  
FastAPI 기반의 AI 서버는 다음과 같은 점에서 **컨테이너화가 매우 효과적**이었습니다.

| 항목 | Docker 없을 때 | Docker 사용 시 |
|------|----------------|----------------|
| Python 설치 | 서버마다 수동 설치 필요 | 이미지에 내장 |
| venv | 로컬/서버 경로 차이 문제 | 컨테이너 내 고정 |
| uvicorn 실행 위치 | 경로 오류 발생 잦음 | WORKDIR로 고정 |
| 모델/파일 디펜던시 | 외부 경로 관리 어려움 | Dockerfile로 직접 정의 |

> 결과적으로 Python 기반 프로젝트는 Docker를 통해 **배포 복잡도를 획기적으로 낮출 수 있었습니다.**

#### 5. CI/CD 통합성과 표준화된 실행 환경 확보

저희 서비스는 다음의 흐름으로 실행됩니다:
- 로컬 개발: Docker Desktop 기반 개발
- GCP 서버: Docker + systemd 기반 실행
- CI/CD: GitHub Actions에서 Docker 기반 빌드 및 배포

Docker는 이 모든 환경에서 **"단일한 기준점"**으로 작동하며,
- 실행 오류 재현
- 테스트 환경 통일
- 컨테이너 이미지 기반 배포 전략
을 가능하게 합니다.

#### 결론

Docker는 "편한 실행 도구"가 아닌, **인프라 수준의 설계와 배포 전략을 바꿔주는 전환점**이었습니다.

- Blue-Green 전환을 컨테이너 단위로 수행 가능
- 포트 단위 전환으로 롤백까지 단순화
- 테라폼 기반 인프라 유지와도 완벽하게 호환
- 환경 이슈 해소, 일관된 테스트 및 배포 환경 구성
- Python 기반 프로젝트에서의 복잡도 감소

> 결과적으로 Docker는 **우리 서비스의 DevOps 전략 전체를 가능하게 만든 기반 인프라**입니다.

[🔝 Top](#cloud-why-문서)

---

### 왜 Docker가 있어야 포트 단위 Blue-Green을 할 수 있나요?

컨테이너 없이 **로컬 환경(호스트 OS)에 직접 서비스 실행**하면서  
포트 단위로 Blue-Green 배포를 구현하려면, 상당히 많은 수작업이 필요합니다.

#### 1. **실행 환경 분리**

| 문제 | 수작업 내용 |
|------|------------|
| 의존성 충돌 | Python → venv 두 개 분리 <br> Node → `nvm use`, PM2 인스턴스 분리 <br> Java → jar 위치 및 JVM 설정 분리 |
| 환경 변수 충돌 | `.env.blue`, `.env.green` 별도 작성 → 런타임에 명시적 `source` |
| 실행 디렉터리 | `~/app-v1.0.0`, `~/app-v1.1.0` 등 별도 복사 후 실행 |

#### 2. **프로세스 관리**

| 문제 | 수작업 내용 |
|------|------------|
| 실행 이름 겹침 | `systemd` → `myapp-blue.service`, `myapp-green.service` 별도 등록 <br> 또는 `nohup`, `screen`, `tmux` 등으로 관리 |
| 로그 구분 | 로그 파일명 분리 (`blue.log`, `green.log`) + logrotate 수동 설정 필요 |

#### 3. **포트 분기**

| 문제 | 수작업 내용 |
|------|------------|
| 포트 할당 | Blue는 8080, Green은 8081 등 수동 지정 필요 |
| 프록시 연동 | nginx 설정 예시:  
  ```nginx
  upstream backend {
    server 127.0.0.1:8080;  # or 8081
  }
  ```
| 적용 | nginx.conf 수정 후 nginx -s reload 필요 |
| 상태 확인 | 각 포트 Health check 수동 수행 (ex: curl) |

#### 4. 버전 관리 및 롤백

| 문제 | 수작업 내용 |
|------|------------|
| 버전 추적 | 디렉터리 이름 또는 README에 수동 기록 |
| 롤백 | nginx 포트만 되돌려선 안 됨, green 프로세스는 `stop` 필요 |
| 프로세스 종료/복원 | `kill`, `ps`, `tmux`, `pm2` 명령어로 직접 컨트롤 |

#### 예상되는 문제점

| 이슈 | 내용 |
|------|------|
| 누수/충돌 | log 디렉터리, temp 파일, PID 공유 문제 |
| 운영 실수 | 포트 잘못 수정, 프록시 reload 누락, `.env` 미적용 |
| 롤백 불가 | 이전 버전 실행 상태가 명확하지 않음 (무중단 어렵다) |
| 구조 확장 불가 | 같은 방식으로 staging, QA 환경 추가가 어려움 |

#### 결론

컨테이너 없이도 이론상 Blue-Green 배포는 가능합니다.  
그러나 **모든 단계를 운영자가 명시적으로 관리해야 하며**,  
**환경이 복잡해질수록 실수와 오류 가능성이 기하급수적으로 증가**합니다.

Docker는 이러한 복잡성을 다음과 같이 줄여줍니다:

| 항목 | 수작업 (Docker 없음) | Docker 기반 |
|------|-----------------------|--------------|
| 실행 환경 격리 | venv, PATH, 복사 | 컨테이너 내부 완전 격리 |
| 포트 분기 | 수동 구성 | `-p 8080:8080` 명령어 1줄 |
| 프로세스 관리 | `nohup`, `pm2`, `systemd` 등 분산 | `docker ps`, `up -d` 단일 |
| 롤백 | 수동 롤백 (명령어 + 포트 + 프록시) | `docker tag`, `up -d`, `nginx reload` |

---

### 왜 docker-compose를 사용했나요?

`Docker`를 사용하는 환경에서 컨테이너를 실행하는 방법은 다양합니다. 그중에서도 `docker run`과 `docker-compose`는 가장 대표적인 두 가지 방식입니다. 저희 팀은 이 중 **`docker-compose`를 채택**했고, 이는 단순한 실행 도구의 차이를 넘어 **배포 전략과 팀 협업, 시크릿 관리까지 포함한 기술 선택**이었습니다.

#### 1. **초심자도 쉽게 이해 가능한 배포 구조 제공**
- `docker run`은 한 줄로 실행할 수 있어 간편하지만, **옵션이 복잡하고 명시성이 떨어집니다.**
- 반면 `docker-compose.yml`은 설정이 **명시적이고 문서화되어 있으며**, 처음 보는 팀원도 쉽게 어떤 환경에서 어떤 컨테이너가 어떻게 실행되는지 이해할 수 있습니다.

> 결과적으로 `docker-compose`는 팀 협업, 온보딩, 유지보수 관점에서 큰 이점을 가집니다.

#### 2. **환경별 구분 및 실행 컨텍스트 관리가 용이**
- `docker-compose.override.yml`과 `.env` 파일 등을 활용하여 **운영/개발 환경을 유연하게 구분**할 수 있습니다.
- `docker run`으로 같은 기능을 구현하려면 **명령어 수준에서 반복적인 오타/누락의 위험**이 존재합니다.

> 예: 개발자 로컬에서는 live-reload 설정을 포함한 볼륨 마운트 버전을, 운영 환경에서는 정적 이미지 기반 컨테이너를 실행

#### 3. **시크릿(Secrets) 관리와의 궁합이 뛰어남**
- `docker run`은 시크릿을 직접 명령어에 넣거나 `.env`로 노출하는 경우가 많아 보안에 취약할 수 있습니다.
- `docker-compose`는 `.env` 파일로 명시하고, 이를 **CI/CD 과정에서 Secret Manager 등 외부에서 생성**하여 복사하는 구조로 통합하기 좋습니다.

<sub>💡 [사이 질문] 왜 Secret Manager를 사용하나요? → [왜 secret-manager를 사용하나요?](#왜-secret-manager를-사용하나요)</sub>

> 저희 팀은 `GCP Secret Manager`를 사용하고 있으며, 추후 `AWS Secrets Manager`로도 **JSON 기반 구조만 통일하면 쉽게 이전 가능**하도록 설계했습니다.

#### 4. **멀티 컨테이너 구성 및 확장성**
- `docker run`은 하나의 컨테이너에 최적화되어 있지만,
- `docker-compose`는 BE + AI + DB 등 **멀티 컨테이너 구조를 정의하고 한 번에 실행**할 수 있습니다.

> 특히, 저희 프로젝트처럼 AI 모델을 따로 분리하거나,
> 추후 Redis, Vector DB 등을 도입할 가능성이 있는 구조에서는 `docker-compose`가 더 유연하게 확장됩니다.

### 결론

> 단일 컨테이너만 실행하더라도, **운영 환경에서의 가독성, 확장성, 협업, 시크릿 관리 등**을 고려하면 `docker-compose`가 더욱 안정적인 선택이었습니다.

- 멀티 컨테이너가 아니어도 **구성 정보가 한눈에 보이는 점**은 유지보수에 유리하며,
- Secret Manager와의 통합도 `docker run`보다 더 쉽게 녹여낼 수 있었고,
- 향후 AWS 이전도 고려할 수 있는 구조이기에 **실질적인 인프라 설계 기반으로서의 도구** 역할을 할 수 있습니다.

[🔝 Top](#cloud-why-문서)

---

### 왜 secret-manager를 사용하나요?

> 클라우드에서 시크릿(Secrets)은 단순한 문자열이 아니라, **보안, 유연성, 운영 효율성**의 문제입니다.  
> 특히 우리처럼 **멀티클라우드(GCP + AWS)** 기반에서 향후 이전이 예상되는 구조에서는 더욱 그렇습니다.

#### 1. GitHub Actions Secrets의 한계

GitHub Actions 자체에도 `secrets` 기능이 존재하지만, 실제 프로젝트 규모가 커질수록 아래와 같은 한계에 봉착했습니다:

| 항목 | GitHub Actions Secrets | Secret Manager |
|------|------------------------|----------------|
| **용도** | CI 도구 내 사용 전용 | 앱 + 인프라 전반 사용 가능 |
| **수정/회수** | GitHub UI에서만 수동 조작 | API 또는 CLI로 동적 관리 가능 |
| **접근 통제** | Repository 레벨 | IAM 기반 세분화된 권한 관리 |
| **버전 관리** | 없음 | **버전 관리 가능 (rollback 포함)** |
| **감사 및 로그 추적** | 제한적 | GCP/AWS AuditLog 연동 가능 |
| **애플리케이션 연동** | 별도 처리 필요 | 런타임 시 자동 fetch 가능 |

> 특히 CI/CD의 실행 흐름뿐만 아니라, **서버 실행 환경(systemd, docker-compose 등)에서도 시크릿을 동적으로 로딩**하고 싶다면 GitHub Actions는 기능적으로 부족합니다.

#### 2. 멀티클라우드 대응: GCP → AWS로의 이전도 고려

우리 팀은 현재 GCP를 주로 사용하고 있지만, 크레딧 만료 이후에는 **AWS로의 이전 가능성**도 고려 중입니다.

이때 Secret Manager를 사용하면 **구성 이식성이 높아집니다.**

- **GCP Secret Manager**와 **AWS Secrets Manager**는 모두  
  JSON 기반의 구조, 버전 관리, IAM 기반 접근 정책 등을 제공합니다.
- export/import도 CLI 또는 API 기반으로 손쉽게 가능합니다.

```bash
# 예시: GCP Secret 내보내기
gcloud secrets versions access latest --secret="DB_PASSWORD" > db_pw.txt

# AWS로 가져오기
aws secretsmanager create-secret \
  --name "DB_PASSWORD" \
  --secret-string file://db_pw.txt
```

> 즉, Secret Manager는 단순 보안 도구를 넘어,  
> **클라우드 이전 시에도 최소한의 수정만으로 시크릿 환경을 그대로 유지할 수 있는 도구**입니다.

#### 3. Docker 기반 배포와의 강력한 궁합

우리 서비스는 Dev/Prod 환경 모두에서 **Docker 기반 배포**를 사용하고 있습니다.  
이때 Secret Manager는 다음과 같이 **docker-compose, systemd 등과 쉽게 연동**됩니다:

- GCP 환경에서는 GitHub Actions에서 Secret을 가져와 `.env`로 렌더링 → docker run 또는 docker-compose에 주입
- AWS 환경에서는 Parameter Store or Secrets Manager에서 ECS, EKS, Lambda 등에 직접 주입

```bash
# GCP에서 GitHub Actions 내에 주입 예시
echo "MYSQL_PASSWORD=$(gcloud secrets versions access latest --secret=MYSQL_PASSWORD)" >> .env
```

> Secret Manager를 통해 환경 변수 파일을 안전하게 동적으로 생성할 수 있으며,  
> 이는 `docker run --env-file`, `docker-compose --env-file` 등의 플래그와 자연스럽게 연결됩니다.

#### 4. 애플리케이션 → 런타임 → GitOps까지 확장 가능

Secret Manager를 사용하면 단순 `.env` 파일을 넘어서 **다양한 계층에 걸쳐 보안 관리를 확장**할 수 있습니다:

| 계층 | 적용 방식 |
|------|------------|
| **애플리케이션** | 런타임 시 API로 시크릿 호출 (e.g., Spring Cloud GCP, boto3) |
| **Docker 환경** | `.env` 파일을 CI/CD 파이프라인에서 Secret Manager로부터 생성 |
| **Terraform** | TF 내 `google_secret_manager_secret` 사용으로 직접 관리 가능 |
| **GitOps** | ArgoCD, Flux 등과 연동 시 외부 시크릿 관리 가능 |

#### 결론

GitHub Actions의 `secrets`는 **CI/CD 전용 시크릿 박스**입니다.  
반면 GCP Secret Manager는 **운영 전반을 아우르는 유연하고 이식 가능한 보안 시스템**입니다.

> 특히 우리의 멀티클라우드 전략(GCP → AWS 전환),  
> Docker 기반 배포, `.env` 자동화, 런타임 시 보안 등  
> **현실적인 운영 요구를 만족시키는 가장 실용적인 선택**이었습니다.

[🔝 Top](#cloud-why-문서)

---

### 왜 prod에서 HTTPS LB와 Nginx를 동시에 사용하나요?

GCP에서 HTTPS Load Balancer와 인스턴스 내부의 Nginx를 함께 사용하는 이유는,  
**책임을 명확히 분리하면서도 안전하고 유연한 배포를 가능하게 하기 위해서**입니다.

#### HTTPS Load Balancer의 역할
- **SSL/TLS 종료 지점 (TLS Termination)**  
  → 인증서 관리를 GCP가 대신 수행하며, 서버에 부하 없이 HTTPS를 처리할 수 있습니다.
- **글로벌 트래픽 처리 및 지역 확장성 확보**
- **IAM, Cloud Armor, CDN, IAP 등 GCP-native 보안 기능 활용**
- **헬스체크 기반 라우팅**  
  → 특정 인스턴스가 unhealthy 상태일 경우 자동으로 트래픽을 차단합니다.

이처럼 Load Balancer는 **“서비스 진입 지점으로서의 역할”**을 담당합니다.

#### Nginx의 역할
- 하나의 인스턴스 내에서 **Blue-Green 배포 전략을 지원**
- **포트 기반으로 실행 중인 컨테이너의 상태를 확인하여** 동적으로 라우팅
- 예를 들어, backend-blue는 8080, backend-green은 8081로 실행되며,
  Nginx는 현재 live 서비스 포트를 upstream으로 지정하고 라우팅합니다.
- 전환 과정 중에도 사용자 요청을 유실 없이 전달할 수 있습니다.

즉, Nginx는 **“인스턴스 내부에서 어떤 컨테이너가 현재 live인지 판단하고 라우팅을 통제하는 도구”**입니다.

### 구조 요약

| 구성 요소 | 담당 역할 | 비고 |
|-----------|------------|------|
| **HTTPS Load Balancer** | SSL 종료, 인스턴스 레벨 라우팅, 글로벌 트래픽 처리 | 클라우드 인프라 상단의 진입점 |
| **Nginx (인스턴스 내부)** | 컨테이너 레벨 라우팅 (8080 vs 8081), Blue-Green 전환 | 인스턴스 내 다중 서비스 포트 제어 |

### 결론

> HTTPS LB와 Nginx는 서로 중복되는 기능을 수행하지 않으며,  
> **인프라 전반에서 보안성과 확장성**,  
> 인스턴스 내부에서는 **서비스 안정성과 유연한 배포 전략**을 동시에 달성할 수 있게 합니다.

이러한 구조는 인스턴스당 복수의 컨테이너가 존재하며,  
각 컨테이너를 포트 단위로 전환해야 하는 저희 서비스 특성에 매우 잘 맞습니다.

→ **Blue-Green 배포를 지원하면서도 GCP의 모든 이점을 누릴 수 있는 이상적인 구성**입니다.

[🔝 Top](#cloud-why-문서)