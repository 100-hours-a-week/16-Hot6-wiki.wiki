# 클라우드 MySQL 세팅

## 설치 필요 명령어

```bash
sudo apt update
sudo apt install -y mysql-server
sudo apt install -y vim
```

## 개발자 계정 생성 명령어

```SQL
CREATE USER 'developer'@'%' IDENTIFIED BY 'your_password_here';

GRANT ALL PRIVILEGES ON *.* TO 'developer'@'%' WITH GRANT OPTION;

FLUSH PRIVILEGES;
```

## 외부 접속 및 InnoDB 세팅

```bash
sudo vi /etc/mysql/mysql.conf.d/mysqld.cnf
```

```
# 외부 접속 허용
bind-address = 0.0.0.0

# 개발 DB의 메모리는 1GB이므로 권장량인 70%를 InnoDB 버퍼 풀에 할당
innodb_buffer_pool_size = 700M
```

이후 아래 명령을 통해 재시작

```
sudo systemctl restart mysql
```