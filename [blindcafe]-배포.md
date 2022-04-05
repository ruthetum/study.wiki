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

