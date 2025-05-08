# MySQL Exporter 운영 및 트러블슈팅 기록 (Ansible + systemd 기반)

## 개요

본 문서는 Ansible 기반으로 MySQL Exporter를 배포 및 운영하는 과정에서 발생한 문제와 이를 해결한 내용을 정리한 기록이다.

주요 이슈는 systemd 서비스 구동, MySQL 접속 정보 관리 방식, 사용자 권한 설정과 관련되어 있었으며, 운영 중 발생할 수 있는 상황을 기준으로 정리했다.

### 목표

* Ansible Role 기반으로 exporter 설치, 설정, 서비스화
* MySQL Exporter가 정상적으로 메트릭을 Prometheus에 제공하도록 구성
* 운영 중 발생 가능한 오류와 해결법 정리

## Ansible Role 구성

```plaintext
roles/
└── mysql_exporter/
    ├── tasks/
    │   └── main.yml
    ├── templates/
    │   └── mysql_exporter.service.j2
    └── handlers/
        └── main.yml
```

### 주요 처리 흐름

* binary 설치 (GitHub Release에서 다운로드)
* MySQL 접속 config 구성 (초기 env 파일 → 최종 my.cnf 전환)
* systemd 서비스 등록
* 서비스 재시작과 활성화

## 트러블슈팅 기록

### 환경변수 기반 구성 (실패)

#### 시도

```ini
[Service]
Environment="DATA_SOURCE_NAME=exporter:password@(localhost:3306)/"
ExecStart=/usr/local/bin/mysqld_exporter
Restart=always
```

또는

```ini
[Service]
ExecStart=/bin/bash -c 'export DATA_SOURCE_NAME=...; exec /usr/local/bin/mysqld_exporter'
Restart=always
```

#### 결과

* 서비스는 실행되었으나 mysqld\_exporter가 `.my.cnf`를 기본으로 찾으려 하여 접속 실패
* 환경변수를 통한 설정 전달이 적절하지 않았고, 안정적이지 않음

### EnvironmentFile 방식 구성 (중간 단계 → 실패)

#### 시도

```ini
[Service]
EnvironmentFile=/etc/mysql_exporter/env
ExecStart=/usr/local/bin/mysqld_exporter
Restart=always
```

```bash
# /etc/mysql_exporter/env
DATA_SOURCE_NAME=exporter:password@(localhost:3306)/
```

#### 결과

* 서비스는 정상 시작되었으나 MySQL 접속이 되지 않고 `.my.cnf`를 찾으려는 동작이 지속됨
* 결국 config 파일 기반 접근이 필요함을 확인

---

### config.my-cnf 옵션 + my.cnf 기반 구성 (성공)

#### 최종 적용

```ini
[Service]
ExecStart=/usr/local/bin/mysqld_exporter --config.my-cnf=/etc/mysql_exporter/my.cnf
Restart=always
```

```ini
# /etc/mysql_exporter/my.cnf
[mysqld_exporter]
user=exporter
password=비밀번호
```

#### 결과

* 명확하게 mysqld\_exporter 인자로 config를 전달하여 안정적인 접속 가능
* systemd와의 궁합도 문제 없음

---

### MySQL 권한 부족으로 인한 mysql\_up = 0 문제

#### 증상

* Exporter가 정상적으로 실행되었지만 메트릭에서 mysql\_up 값이 0으로 출력됨

#### 원인

* exporter 계정 권한 부족

#### 해결

```sql
ALTER USER 'exporter'@'localhost' IDENTIFIED BY '비밀번호';
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'exporter'@'localhost';
FLUSH PRIVILEGES;
```

* 권한 부여 후 메트릭 정상 수집 시작됨

## 정리 및 운영 가이드

* 환경변수 방식은 불안정하고 추천되지 않음
* my.cnf를 별도 경로(`/etc/mysql_exporter/my.cnf`)로 관리하고 실행 인자로 넘기는 방식이 가장 안정적
* MySQL 유저는 PROCESS, REPLICATION CLIENT, SELECT 권한이 필수
* Ansible Role을 통해 설치부터 서비스 등록, config 구성까지 모두 자동화 가능

실제 운영 시에는 config.my-cnf 옵션을 통한 my.cnf 방식 + 명확한 유저 권한 조합이 가장 재현성과 안정성이 높다.
