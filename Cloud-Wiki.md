# ☁️ On The Top Cloud Wiki


## 🚨 트러블슈팅 (Troubleshooting)

> 장애 발생 시 가장 먼저 확인하는 곳입니다. 문제 해결 과정을 기록합니다.

* [오류 코드 및 메시지별 해결 사례](./troubleshooting/by-error-code.md)
* [서비스/플랫폼별 문제 해결](./troubleshooting/by-service.md)
* [성능 저하 관련 문제](./troubleshooting/performance.md)
* [네트워크 연결 문제](./troubleshooting/network.md)
* [배포 관련 문제](./troubleshooting/deployment.md)


## 📚 주제별 문서 (Documents by Topic)

### ☁️ 클라우드 플랫폼 (Cloud Platforms)
* [AWS (Amazon Web Services)](./aws/index.md)
* [Azure (Microsoft Azure)](./azure/index.md)
* [GCP (Google Cloud Platform)](./gcp/index.md)
* [NCP (Naver Cloud Platform)](./ncp/index.md)

### 💡 핵심 기술 (Core Technologies)
* **컨테이너 (Containers)**: [Docker](./tech/docker.md) | [Kubernetes](./tech/kubernetes.md)
* **IaC (Infrastructure as Code)**: [Terraform](./tech/terraform.md) | [CloudFormation](./tech/cloudformation.md)
* **CI/CD**: [GitHub Actions](./tech/github-actions.md) | [Jenkins](./tech/jenkins.md)
* **데이터베이스 (Databases)**: [RDS / Aurora](./tech/rds.md) | [MongoDB](./tech/mongodb.md)
* **모니터링 & 로깅**: [Prometheus / Grafana](./tech/monitoring.md) | [ELK Stack](./tech/elk.md)
* **서버리스 (Serverless)**: [Lambda / Functions](./tech/serverless.md)

### 📘 가이드 및 아키텍처 (Guides & Architecture)
* [How-To 가이드 모음](./guides/index.md)
* [아키텍처 설계 패턴](./architecture/index.md)
* [보안 모범 사례](./security/index.md)
* [비용 최적화 전략](./cost/index.md)



### [서비스 바로가기](https://onthe-top.com/)

![alt text](image-92.png)


### 클라우드 레포지토리
[![GitHub](https://img.shields.io/badge/GitHub-OnTheTop--Cloud--Repository-blue?logo=github)](https://github.com/your-repo)

<br />

## 목차
> - [클라우드 WHY? 문서](#클라우드-why-문서)
> - [트러블슈팅 위키](#트러블슈팅-위키)
> - [스프린트 별 문서화](#스프린트-별-문서화)
> - [버전 별 아키텍처](#버전-별-아키텍처)
> - [단계 별 설계 문서](#단계-별-설계-문서)
> - [GCP 스펙 정리](#gcp-스펙-정리)
> - [AWS 스펙 정리](#aws-스펙-정리)

<br />

## 클라우드 WHY? 문서

클라우드 프로젝트는 매 순간순간이 선택의 연속이었습니다. 그 선택 속에서 질문하고, 시도하고, 경험했던 사항들을 토대로 우리가 왜 이것을 선택했는가를 정리한 문서입니다.  
[클라우드 WHY? 문서](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C)

## 트러블슈팅 위키

* [Ansible 기반 MySQL Exporter 설정 및 배포 트러블슈팅](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-MySQL-Exporter-Ansible-%EC%84%A4%EC%B9%98-%EA%B3%BC%EC%A0%95-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)

* [SPA 환경에서 CloudFront 403 오류 해결](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/클라우드-SPA-환경에서-CloudFront-403-오류-해결)

* [GitHub Actions 시크릿 유출 트러블슈팅](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-GitHub-Actions-%EC%8B%9C%ED%81%AC%EB%A6%BF-%EC%9C%A0%EC%B6%9C-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85)

* [GCP 기반 백엔드 Blue‐Green 배포 자동화 설계 및 구현 문서](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-GCP-%EA%B8%B0%EB%B0%98-%EB%B0%B1%EC%97%94%EB%93%9C-Blue%E2%80%90Green-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84-%EB%AC%B8%EC%84%9C)

* [gcp 클라우드 비용 절감](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/클라우드-gcp-비용-절감)


## 스프린트 별 문서화
* [sprint3](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/클라우드-sprint3)
* [sprint4](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/클라우드-sprint4)
* [sprint5](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/클라우드-sprint5)
* [sprint6](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/클라우드-sprint6)

## 버전 별 아키텍처

## 단계 별 설계 문서

### [1. Big Bang 방식 수작업 배포 설계](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-1%EB%8B%A8%EA%B3%84:-Big-Bang-%EB%B0%A9%EC%8B%9D-%EC%88%98%EC%9E%91%EC%97%85-%EB%B0%B0%ED%8F%AC-%EC%84%A4%EA%B3%84)

### [2. CI 파이프라인 구축 설계](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-2%EB%8B%A8%EA%B3%84:-CI(%EC%A7%80%EC%86%8D%EC%A0%81-%ED%86%B5%ED%95%A9)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95-%EC%84%A4%EA%B3%84)

### [3. CD 파이프라인 구축 설계](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-3%EB%8B%A8%EA%B3%84:-CD(%EC%A7%80%EC%86%8D%EC%A0%81-%EB%B0%B0%ED%8F%AC)-%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8-%EA%B5%AC%EC%B6%95)

### [4. Docker 컨테이너화 배포](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-4%EB%8B%A8%EA%B3%84:-Docker-%EC%BB%A8%ED%85%8C%EC%9D%B4%EB%84%88%ED%99%94-%EB%B0%B0%ED%8F%AC)

### [5. Kubeadm 오케스트레이션](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-5%EB%8B%A8%EA%B3%84:-Kubeadm-%EC%98%A4%EC%BC%80%EC%8A%A4%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%85%98)

### [6. Kubernetes 기반 배포 자동화](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-6%EB%8B%A8%EA%B3%84:-Kubernetes-%EA%B8%B0%EB%B0%98-%EB%B0%B0%ED%8F%AC-%EC%9E%90%EB%8F%99%ED%99%94)


## 단계 별 결과 문서
### [1. Big Bang 방식 수작업 배포 결과](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/클라우드-빅뱅배포결과)
---

## GCP 스펙 정리

### 서브넷

서브넷 숫자는 다음과 같은 의미를 가집니다. 아래 예시를 참고하세요.
```text
10.[환경].[공개 정도].[범위]
```

#### 환경
```
0: shared  
10: dev  
20: prod  
```
#### 공개 정도
```
0: public
10: private
20: database
```

#### 적용

| CIDR | 설명 |
|------|------|
| 10.0.0.0/24 | Shared Public 환경 |
| 10.0.10.0/24 | Shared Private 환경 |
| 10.10.0.0/24 | dev Public 환경 |
| 10.10.10.0/24 | dev Private 환경 |
| 10.10.20.0/28 | dev Database 환경 |
| 10.20.0.0/24 | prod Public 환경 |
| 10.20.10.0/24 | prod Private 환경 1 |
| 10.20.11.0/24 | prod Private 환경 2 |
| 10.20.20.0/28 | prod Database Primary 환경 |
| 10.20.20.16/28 | prod Database Secondary 환경 |
| 10.50.0.0/28 |  dev ai 서버 환경 |
| 10.60.0.0/28 |  prod ai 서버 환경 |

### 인스턴스

| 환경 | 이름 | 목적 | 공개 여부 | 포트 |
|------|------|------|--------|------|
| shared | onthetop-compute-shared-public | Shared 영역(VPN, 점프서버 등) | Public | 22(SSH), 51820(VPN) |
| dev | onthetop-compute-dev-private-db | Dev 영역 MySQL | Private | 22(SSH), 3306(MySQL) |
| dev | onthetop-compute-dev-public | Dev 영역 Public 서버 | Public | 22(SSH), 80(HTTP), 443(HTTPS) |

### NAT

* Cloud NAT
  * Private 서버가 바깥과 통신할 수 있도록 선언
  * TLS 연결 시간을 기본값(20분, 1200초)에서 35분(2100초)로 상향. HikariCP의 Connection Lifecycle에 맞추어서 선제적 변경

* Cloud Router
  * Cloud NAT가 기본적으로 사용할 라우터
  * 선언만 된 기본 상태로 생성됨

### [Wireguard VPN](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-Shared-%EC%98%81%EC%97%AD-Wireguard-VPN)

### [MySQL 설정](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-MySQL-%EC%84%B8%ED%8C%85)

### [Nginx 기본 설정](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%EA%B8%B0%EB%B3%B8-Nginx-%EC%84%B8%ED%8C%85)

## AWS 스펙 정리

### [AWS 권한 분배](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-aws-permission)
### [AWS 호스팅 설정](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-%ED%98%B8%EC%8A%A4%ED%8C%85%20%EC%84%A4%EC%A0%95)
### [S3가이드](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-S3%EA%B0%80%EC%9D%B4%EB%93%9C)
### [S3, CloudFront 이미지 및 배포 전략](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-S3,-CloudFront-%EC%9D%B4%EB%AF%B8%EC%A7%80-%EB%B0%8F-%EB%B0%B0%ED%8F%AC-%EC%A0%84%EB%9E%B5)
