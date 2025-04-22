상위 문서: [클라우드 위키](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/Cloud-Wiki)  
관련 문서: [클라우드 WHY? 문서](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C)

# Docker 컨테이너화 배포

## 목차

> - [Docker 도입 결정 및 범위](#docker-도입-결정-및-범위)
> - [컨테이너 구조 다이어그램](#컨테이너-구조-다이어그램)
> - [Docker 도입 전략 설명서](#docker-도입-전략-설명서)
> - [기술 구성 명세](#기술-구성-명세)

## 개요

## Docker 도입 결정 및 범위
### Docker 도입 결정 및 범위 요약

#### [왜 Docker를 도입했나요?](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C#%EC%99%9C-docker%EB%A5%BC-%EB%8F%84%EC%9E%85%ED%96%88%EB%82%98%EC%9A%94)
- 개발자마다 환경이 달라 생기던 문제(Python 버전, 경로 불일치 등)를 Docker가 해결해 줌
- 운영 환경과 동일한 컨테이너 기반으로 로컬 테스트 가능 → 재현성과 안정성 확보
- 특히 Python 기반 FastAPI는 의존성 복잡도가 높아 Docker와 궁합이 뛰어났음
- GitHub Actions, 로컬, 서버 등 전 구간에서 동일 환경을 보장하는 기준점 역할
- 🔁 **Blue-Green 배포에서 인스턴스 전체를 교체하지 않고 포트 단위로 컨테이너를 교체**할 수 있어, 비용과 속도 면에서 큰 이점을 가짐. 기존 저희 서비스의 CD 구조를 개선.  
  → 이는 저희 서비스의 CD 구조가 간결하면서도 롤백 가능한 구조가 되도록 만든 핵심 결정이었습니다.

> Docker는 단순한 실행 도구가 아니라, **팀 전체 개발-배포 체계를 안정화**하는 인프라였습니다.

#### [왜 docker-compose를 사용했나요?](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C#%EC%99%9C-docker-compose%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%96%88%EB%82%98%EC%9A%94)
- `docker run`에 비해 구조와 실행 방식을 쉽게 공유 가능 → 처음 보는 개발자도 이해 쉬움
- `.env`와 `Secret Manager` 기반 설정 주입이 용이
- `dev`, `prod` 환경별 설정 분리도 자연스럽게 지원 (e.g. `docker-compose.override.yml`)
- 비록 서버에서는 `systemd`로 직접 실행되더라도, **docker-compose는 배포 정의서로서 유용**

> "운영에서 실행되지 않더라도, docker-compose는 개발자/협업 관점에서 **가독성과 유연성**을 제공합니다."

#### [왜 Secret Manager를 사용했나요?](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C#%EC%99%9C-secret-manager%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EB%82%98%EC%9A%94)
- GitHub Actions `secrets`는 제한적이며 CI 전용, 반면 Secret Manager는 **앱, 인프라, 배포 전반에서 사용 가능**
- GCP/AWS 모두 유사한 구조(버전 관리, IAM, JSON 기반)를 제공 → 멀티클라우드 이식성 우수
- `.env` 렌더링, docker-compose 연동, CI 자동화 등 다양한 환경에서 통합 활용
- Cloud 환경에서도 보안 감사를 통과할 수 있는 **권한 분리·로그 관리·버전 롤백** 기능 내장

> Secret Manager는 단순 보안 도구가 아닌, **인프라 수준에서 신뢰 가능한 보안 구성 요소**였습니다.

## 컨테이너 구조 다이어그램

![image](https://github.com/user-attachments/assets/a2f4a3df-b6ea-49e0-af75-9d85c3324567)

## Docker 도입 전략 설명서

## 기술 구성 명세