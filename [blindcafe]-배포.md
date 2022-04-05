# Blindcafe 배포 과정




### Jenkins 컨테이너 설정
```shell
# Jenkins 이미지 다운
$ docker pull jenkins/jenkins:lts

# Jenkins 컨테이너 실행
$ docker run -d -p 9090:8080 -v /jenkins:/var/jenkins_home --name jenkins -u root jenkins/jenkins:lts

# Jenkins 컨테이너로 접속해서 initialAdminPassword 읽기
$ docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### Jenkins Build script
```shell
# 도커파일에 -t로 태그명을 주고 이미지를 빌드
$ docker build -t ruthetum/blindcafe:1.1.0 blindcafe

# 도커 로그인
$ echo $PASSWORD | docker login -u $USERNAME --password-stdin

# 도커허브에 빌드된 이미지를 푸시
$ docker push ruthetum/blindcafe:1.1.0

# 푸시한 이미지를 삭제
$ docker rmi ruthetum/blindcafe:1.1.0

참고사항 
docker build -t <dockerUserName>/<repository>:<tag> .
docker push <dockerUserName>/<repository>
```