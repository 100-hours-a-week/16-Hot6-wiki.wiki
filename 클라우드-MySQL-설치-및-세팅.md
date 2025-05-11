# MySQL 설치 및 세팅

아래는 \*\*리눅스(Ubuntu 기준)\*\*에서 새 서버에 **MySQL을 설치하고 실행하는 간단한 메뉴얼**입니다.

---

##  MySQL 설치 및 실행 메뉴얼 (Ubuntu)

### 1. 시스템 패키지 업데이트

```bash
sudo apt update
sudo apt upgrade -y
```

### 2. MySQL 서버 설치

```bash
sudo apt install mysql-server -y
```

### 3. MySQL 서비스 시작 및 부팅 시 자동 실행 설정

```bash
sudo systemctl start mysql
sudo systemctl enable mysql
```

### 4. MySQL 상태 확인

```bash
sudo systemctl status mysql
```

### 5. 보안 설정 (기본 root 비밀번호 설정 등)

```bash
sudo mysql_secure_installation
```

* root 비밀번호 설정 여부 확인
* 익명 사용자 제거
* 원격 root 로그인 비활성화
* 테스트 DB 삭제
* 권한 재적용

### 6. MySQL 접속

```bash
sudo mysql
```

> 기본적으로 Unix socket을 통해 root로 바로 접속 가능 (비밀번호 없이)

### 7. (선택) root 비밀번호 로그인 방식으로 변경 시

```sql
ALTER USER 'root'@'localhost' IDENTIFIED WITH mysql_native_password BY '새비밀번호';
FLUSH PRIVILEGES;
```

---



## MySQL 사용자 생성 및 권한 부여 메뉴얼

### 1. MySQL 접속

```bash
sudo mysql
```

### 2. 사용자 생성 (예: `onthetop`, 비밀번호: `xxxxxxx`)

```sql
CREATE USER 'onthetop'@'%' IDENTIFIED BY 'xxxxxxx';
```

> `'%'`는 모든 호스트에서 접속 가능하게 함. 보안상 IP 제한 (`'192.168.1.10'`) 등을 줄 수 있음.

### 3. 권한 부여 (예: 모든 DB에 대해 전체 권한)

```sql
GRANT ALL PRIVILEGES ON *.* TO 'onthetop'@'%' WITH GRANT OPTION;
```

> 특정 DB에만 권한 주고 싶다면:

```sql
GRANT ALL PRIVILEGES ON mydatabase.* TO 'onthetop'@'%';
```

### 4. 권한 적용

```sql
FLUSH PRIVILEGES;
```

### 5. 사용자 확인 (옵션)

```sql
SELECT User, Host FROM mysql.user;
```

---

이제 `onthetop`은 아래처럼 접속 가능합니다:

```bash
mysql -u onthetop -p -h [서버IP]
```
