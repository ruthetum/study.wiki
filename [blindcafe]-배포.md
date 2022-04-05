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
도커파일에 -t로 태그명을 주고 이미지를 빌드합니다.
docker build -t backtony/awsstudy:1.0 .

도커 로그인을 시도합니다. $변수명 을 이용하면 위에서 작성한 변수명으로 값을 사용할 수 있습니다.
echo $PASSWORD | docker login -u $USERNAME --password-stdin

도커허브에 빌드된 이미지를 푸시합니다.
docker push backtony/awsstudy:1.0

푸시한 이미지를 삭제합니다.
docker rmi backtony/awsstudy:1.0

참고사항 
docker build -t <dockerUserName>/<repository>:<tag> .
docker push <dockerUserName>/<repository>
```