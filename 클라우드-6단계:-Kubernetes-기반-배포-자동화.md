# Kubernetes 기반 배포 자동화

## 개요

서비스가 성장하고 인프라가 복잡해짐에 따라, 기존 kubeadm 기반의 수동 오케스트레이션은 유지보수와 장애 대응 측면에서 한계를 드러냈습니다. 특히 `etcd` 장애 발생 시 전체 클러스터의 운영이 중단되고, 복구 과정에서 과도한 수작업이 요구되는 점은 실제 운영 안정성에 큰 리스크로 작용하였습니다.

이 문서는 현재 운영 중인 FastAPI 기반 AI 서비스의 인프라 아키텍처를 Kubernetes(EKS) 기반으로 전환하고자 한 배경과 목적을 정리한 자료입니다. 기존 kubeadm 구조에서 발생한 문제점을 기술적으로 분석하고, EKS 전환의 필요성을 비용·확장성·자동화·장애 대응 등 다양한 관점에서 설명합니다.

또한 전환 이후의 아키텍처 구조와 각 계층별 구성 요소를 명확히 설명하고, 실제 Kubernetes 리소스 예시와 자동화 전략(HPA, ArgoCD 등)을 포함하여 운영 가능성을 뒷받침합니다.

<br>

## 목차

> - [1. Kubernetes 도입 필요성 결정](#1-kubernetes-도입-필요성-결정)
> - [2. Kubernetes 아키텍처 다이어그램](#2-kubernetes-아키텍처-다이어그램)
> - [3. 설계 설명 및 타당성 보고서](#3-설계-설명-및-타당성-보고서)
> - [4. Kubernetes 리소스 명세서](#4-kubernetes-리소스-명세서)
> - [5. 아키텍처 구성 요약](#5-아키텍처-구성-요약)

<br>

## 1. Kubernetes 도입 필요성 결정

### 현재 서비스 구조 요약

저희의 서비스는 다음과 같은 구조를 기반으로 운영되고 있습니다:

- **프론트엔드**: React 기반 정적 페이지 (S3 + CloudFront)
- **AI 서버**: FastAPI 기반 LLM Inference 서버 (GCP VM 기반, Node Affinity 적용)
- **데이터베이스**: MySQL (EC2 또는 Cloud SQL 등에서 운영)
- **모니터링**: Prometheus, Grafana, Loki, Alertmanager
- **로그/알람 전달**: Discord Webhook
- **CI/CD**: GitHub Actions + ArgoCD
- **운영환경 분리**: dev, prod 네임스페이스 분리

### kubeadm 기반 오케스트레이션의 한계

| 항목 | 설명 |
|------|------|
| **수동 구성 및 유지보수 부담** | 인증서 갱신, 업그레이드, 컨트롤 플레인 재설정 등 전부 수작업 |
| **장애 복구 어려움** | `etcd` 장애 시 snapshot 및 cert 관리까지 모두 수작업 필요 |
| **무중단 배포 전략 부재** | Blue-Green 등도 수동으로 라우팅 전환 |
| **스토리지 연동 어려움** | EBS/EFS 연동이 까다롭고 CSI 설정 직접 구성 필요 |
| **모니터링/알람 서비스도 클러스터 의존** | 클러스터 장애 발생 시 경보 수신 불가능 |
| **Multi-AZ 구성의 어려움** | 고가용성 구성 위해 모든 구성요소 복제 필요 |
| **스케일링 어려움** | 트래픽 폭증 대응을 위해 수동 증설 필요 (HPA/CA 직접 구성) |

#### 실질적 장애 복구 사례

- `etcd` Pod crash → 클러스터 전체 작동 중단
- 복구를 위해 수동으로 snapshot을 이용한 etcd 복원, 인증서 재배포 필요

```bash
etcdctl snapshot restore /var/lib/etcd/snapshot.db \
  --data-dir /var/lib/etcd-from-backup
```

- `kubeadm init` 재시도 및 CA 키 복원 등 운영자가 모든 구성 책임

## 왜 EKS로 전환하는가?

### 1. **운영 복잡도와 장애 대응의 한계**

- kubeadm 기반 클러스터는 모든 Control Plane 구성 요소를 수동으로 관리해야 합니다. 특히 `etcd` 장애 시, snapshot 복원, CA 인증서 배포, kubeadm 재설정 등 **운영자 수작업 부담이 매우 큽니다.**
- 예를 들어, 단일 Control Plane 노드에서 etcd가 크래시하면 클러스터 전체가 정지되고, 다음과 같은 복구 절차가 필요합니다:

  ```bash
  etcdctl snapshot restore /var/lib/etcd/snapshot.db \
    --data-dir /var/lib/etcd-from-backup
  ```

- 복구에는 여러 단계의 명령어와 설정 파일이 필요하며, **서비스는 일시 중지될 수 있어도 운영자가 복구에 몰입해야 하기 때문에 자원이 잠식되고 복원 시간도 예측하기 어렵습니다.**

- 반면, EKS에서는 Control Plane을 AWS가 관리하며, 장애 발생 시 자동으로 감지 및 복구됩니다.  
  → **Control Plane의 복원 책임이 사라짐으로써, 운영 부담과 위험이 크게 줄어듭니다.**

### 2. **서비스 구성의 복잡도 증가**

- 단순한 단일 서버 아키텍처를 넘어서, 이제는 AI 모델 서버, 프론트엔드 정적 파일, 이미지 업로드 저장소 등 다양한 구성 요소가 클러스터 안팎에서 혼합 운영되고 있습니다.
- Kubernetes의 **네임스페이스 분리, Service Discovery, RBAC, ConfigMap/Secret** 기반 구성은 이런 복잡성을 효과적으로 제어할 수 있는 구조입니다.

### 3. **고급 배포 전략 요구**

- AI 서버는 실험적 기능이 자주 교체되고, 모델도 잦은 테스트가 필요합니다.
- EKS는 ArgoCD + Argo Rollouts를 이용하여 **Canary, Blue-Green, Progressive Delivery** 같은 배포 전략을 쉽게 구현할 수 있으며, 빠른 롤백도 가능합니다.

### 4. **자동화된 복구 및 확장성 확보**

- AI 서버는 특정 시간대에 사용자 요청이 집중되는 패턴이 존재합니다.
- EKS에서는 다음 기능을 통해 트래픽 변화에 유연하게 대응할 수 있습니다:
  - **HPA (Horizontal Pod Autoscaler)**: CPU/메모리 기반 Pod 수 자동 조절
  - **Managed Node Group**: EC2 노드 자동 생성/삭제
  - **Cluster Autoscaler**: 전체 노드 규모 확장
- 모든 확장·복구 기능이 Kubernetes 내부에서 자동으로 수행되며, Control Plane 상태와 무관하게 안정성을 유지할 수 있습니다.

### 5. **스토리지 연동 및 관리 효율화**

- 동적 볼륨 프로비저닝을 통해, PVC가 EBS/EFS와 자동 연결되며, 데이터 저장소나 이미지 업로드에도 효율적입니다.
- StatefulSet + PVC 구성도 완전하게 지원되어 데이터 내구성이 확보됩니다.

### 6. **클라우드 네이티브 통합**

- EKS는 AWS 서비스와의 연동이 용이합니다:
  - IAM 기반의 Pod 권한 제어
  - ACM을 통한 HTTPS 설정 자동화
  - CloudWatch Logs 및 Metrics 연동
  - Route 53 도메인, ALB 자동 생성 등
- 이를 통해 **네트워크, 보안, 로깅, DNS, 인증서, 확장성까지 모두 통합 운영**할 수 있습니다.

## 2. Kubernetes 아키텍처 다이어그램

![image](https://github.com/user-attachments/assets/e120b64f-24b0-4744-82f2-08345ac551fc)

- **EKS (AWS)**: 관리형 Control Plane, EC2 기반 Worker Node
- **GCP**: Compute Engine 기반 AI 서버 3대
- **S3 + CloudFront**: 프론트엔드 정적 자산 및 유저 이미지
- **CI/CD**: GitHub Actions → ArgoCD
- **VPN**: WireGuard
- **모니터링/로깅**: Prometheus, Grafana, Loki
- **알람**: Alertmanager → Discord

## 3. 설계 설명 및 타당성 보고서

### 인프라 계층별 요약

| 계층 | 구성 요소 |
|------|-----------|
| FE | React 정적 자산 (S3 + CloudFront) |
| AI | FastAPI 서버 (GCP GCE) |
| CD | GitHub Actions + ArgoCD |
| 인프라 | EKS, VPC, LoadBalancer, GCE, Route53 |
| 보안 | WireGuard VPN |
| 모니터링 | Prometheus + Grafana + Loki + Alertmanager |

### 장애 대응 흐름 변화

| 항목 | kubeadm (기존) | EKS (전환 후) |
|------|----------------|---------------|
| Control Plane 복구 | 직접 snapshot/인증서 복원 | AWS 자동 복구 |
| Alertmanager | 클러스터 장애 시 함께 다운 | 별도 관리 인프라 또는 MSA 분리 |
| 로그 확인 | 노드 접속 후 수동 확인 | CloudWatch or Loki를 통한 지속 확인 |
| 배포 오류 대응 | rollback 불가 → 재배포 | ArgoCD 및 GitOps 기반 자동 rollback 가능 |

## 4. Kubernetes 리소스 명세서

### AI 서버 Deployment 예시

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ai-server
spec:
  replicas: 2
  selector:
    matchLabels:
      app: ai
  template:
    metadata:
      labels:
        app: ai
    spec:
      containers:
        - name: ai
          image: ghcr.io/yourorg/ai-server:latest
          ports:
            - containerPort: 8000
          env:
            - name: MODEL_PATH
              value: "/models/gemma"
```

### HPA 예시

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: ai-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: ai-server
  minReplicas: 2
  maxReplicas: 8
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
```

## 5. 아키텍처 구성 요약

### EKS (AWS)

- **Control Plane**: AWS 관리형
- **Worker Node**: EC2 기반, 3개 AZ 분산 구성
- **Load Balancer**: ALB (Ingress Controller)
- **DNS**: Route53 + ACM
- **CI/CD**: GitHub Actions → ArgoCD
- **모니터링**: CloudWatch + Prometheus + Grafana
- **로깅**: Loki
- **알람**: Alertmanager → Discord Webhook

### AI 서버 (GCP)

- **Compute Engine**: AI 모델 인퍼런스 서버 3대
- **서비스**: FastAPI 기반
- **연동 방식**: WireGuard VPN + 인증

### 기타 요소

- **정적 자산**: S3 → CloudFront
  - `frontend/prod/blue`, `frontend/prod/green`, `frontend/dev` 구조
- **이미지 업로드**:
  - `/assets/temp/uuid...` → CNN 검증 후 `/assets/images/uuid...` 이동
- **보안**: WireGuard VPN 기반 내부 통신

