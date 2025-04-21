상위 문서: [클라우드 위키](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/Cloud-Wiki)

# CD 파이프라인 구축

<br>

## 목차
> - [설계](#설계)
> - [CD 파이프라인 흐름도](#cd-파이프라인-흐름도)
> - [CD 설계 설명서](#cd-설계-설명서)
> - [설정 및 스크립트 명세](#설정-및-스크립트-명세)
> - [MVP 버전 아키텍처](#-MVP-버전-아키텍처)

<br>

## 설계

1. CD 적용 범위 및 방식 결정

2. CD 파이프라인 설계

3. 파이프라인 구성 명세

## CD 파이프라인 흐름도

<table>
  <tr>
    <th>✅ Dev 환경 CI/CD 흐름도</th>
    <th>✅ Prod 환경 Delivery 시나리오</th>
  </tr>
  <tr>
    <td>
      <img src="https://github.com/user-attachments/assets/dea2c0c5-1c61-4bb0-8872-3e061954ea16" width="400">
    </td>
    <td>
      <img src="https://github.com/user-attachments/assets/bfff5e19-cced-4250-9838-1bb918ebf687" width="400">
    </td>
  </tr>
</table>

### prod

```
0.   Github Actions 아티펙트 준비 완료
1.   Cloud Engineer 배포 시작 트리거  
2-1. FE 정적 자산 S3 업로드 (v2)  
2-2. BE/AI 서버 인스턴스 준비 (v2) 
3.   v1 BE 서버가 특정 HTTP 응답(배포 중인 걸 나타내는 상태 코드가 있다면 그걸로 등)
4.   CloudFront 오리진 전환 v1 → v2
5.   CloudFront 캐시 무효화
6.   LB 타겟 그룹에 v2로 전환
7.   수동 테스트  
8-1. 테스트 통과: v1 제거 및 배포 완료
8-2. 테스트 실패: v1 으로 롤백
```

### dev

#### FE
```
0. Github Actions 아티펙트 준비 완료
1. 정적 파일 S3 업로드
2. CloudFront 캐시 무효화
```

#### BE/AI

```
0. Github Actions 아티펙트 준비 완료
1. Shared 서버 SSH 접속
2. 개발 서버 SSH 접속
3. 아티펙트 다운로드
4. 서버 재시작(Systemctl)
5. 배포 완료 / 실패 시 알람 전송
```

## CD 설계 설명서

## 설정 및 스크립트 명세

### BE / AI systemd 서버 설정 및 배포 명령

#### Spring

```ini
[Unit]
Description=Spring Boot Backend Service
After=network.target

[Service]
User=ec2-user
ExecStart=/usr/bin/java -jar /home/ec2-user/artifacts/backend-latest.jar
SuccessExitStatus=143
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
````

#### FastAPI

```ini
[Unit]
Description=FastAPI AI Service
After=network.target

[Service]
User=ec2-user
WorkingDirectory=/home/ec2-user/onthetop-ai
ExecStart=/home/ec2-user/onthetop-ai/venv/bin/uvicorn app.main:app --host 0.0.0.0 --port 8000
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

#### 배포

```bash
# Spring
sudo systemctl restart backend.service

# FastAPI
sudo systemctl restart ai.service
```

### Github Actions

#### React

#### Spring

#### FastAPI

## MVP 버전 아키텍처

### 아키텍처 다이어그램

![alt text](image-17.png)

[왜 CloudFront를 사용했나요?](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C#%EC%99%9C-cloudfront%EB%A5%BC-%EB%8F%84%EC%9E%85%ED%96%88%EB%82%98%EC%9A%94)

## (옵션) 추가 자료