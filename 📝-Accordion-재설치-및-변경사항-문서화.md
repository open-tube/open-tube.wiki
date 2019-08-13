# 변경사항


## 데이터베이스
1. PostgresDB는 local -> docker image, PV는 /mnt/postgresql-open-tube 입니다.

2. 포트번호는 32352 입니다..

3. 암호는 슬랙에 올렸습니다.

![image-20190813234259171](http://ww3.sinaimg.cn/large/006tNc79gy1g5yflh4qtnj30dc033wes.jpg)

## 포트
Node Port가 30000~ 이후 부터 지원을 해서 부득이 하게 변경을 했습니다. ( DB 및 flask)

![image](https://user-images.githubusercontent.com/12870549/62960452-a1e20880-be35-11e9-878b-bfffafc63b63.png)

## 리소스 제한

1. flask-server - cpu는 최대 4개, 메모리는 10GB

2. postgresql - cpu 최대 2개, 메모리 2GB


## 해야 하지만 하지 못한 것

- [ ] DB 암호 현재 환경변수로 그냥 넣었음 암호화X

- [ ] flask server 실행 도커 커맨드임 K8s 커맨드로 바꿀 것


## 앱 현황

![image](https://user-images.githubusercontent.com/12870549/62960481-b0c8bb00-be35-11e9-8896-0f9d7a708475.png)

## 템플릿 
![image](https://user-images.githubusercontent.com/12870549/62960567-de156900-be35-11e9-9643-32fae9f6cb9b.png)

## (선택) tensor-serving health check
![image-20190813234533823](http://ww2.sinaimg.cn/large/006tNc79gy1g5yfo2ntzkj30vq0bwq3r.jpg)