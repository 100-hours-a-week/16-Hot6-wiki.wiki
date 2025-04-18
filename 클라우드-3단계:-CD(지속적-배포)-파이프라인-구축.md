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

### prod

![image](https://github.com/user-attachments/assets/77179ff9-fecd-4cbd-9972-7d7a4d7a7fec)

0. Github Actions 아티펙트 준비 완료
1. BE/AI 서버 인스턴스 준비 (v2) 
2. FE 정적 자산 업로드 (S3에 /v2/)
3. v1 BE 서버가 특정 HTTP 응답(배포 중인 걸 나타내는 상태 코드가 있다면 그걸로 등)
4. CloudFront 오리진 전환 → /v2/
5. CloudFront 캐시 무효화
6. LB 타겟 그룹에 v2만 남도록
7. 테스트 후 문제 없으면 롤백 조건 설정하고 완료
8. 만약 문제 발생 시 v1으로 다시 전환하고 v1은 정상 응답함

### dev

## CD 설계 설명서

## 설정 및 스크립트 명세

## MVP 버전 아키텍처

### 아키텍처 다이어그램

![image](https://github.com/user-attachments/assets/01ed4cab-b8ef-4808-bb7b-e12ea8afd1f4)

[왜 CloudFront를 사용했나요?](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/%ED%81%B4%EB%9D%BC%EC%9A%B0%EB%93%9C-WHY%3F-%EB%AC%B8%EC%84%9C#%EC%99%9C-cloudfront%EB%A5%BC-%EB%8F%84%EC%9E%85%ED%96%88%EB%82%98%EC%9A%94)

## (옵션) 추가 자료