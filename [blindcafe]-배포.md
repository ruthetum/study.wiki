# Blindcafe 배포 과정

## 로직 
1. Github에 코드 푸시
2. Main branch에 커밋되었을 때 Webhook으로 Jenkins에 알림
3. Github의 코드를 받아 빌드, 테스트를 진행
4. Dockerfile을 이용해서 이미지를 빌드하고 DockerHub에 푸시
5. deploy.sh 실행
    - deploy.sh에는 DockeHub에서 이미지를 받아오고 실행시키는 코드 포함
6. deploy.sh 실행을 통해서 docker로 spring project 실행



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


deploy.sh
```
# 가동중인 awsstudy 도커 중단 및 삭제
sudo docker ps -a -q --filter "name=blindcafe" | grep -q . && docker stop blindcafe && docker rm blindcafe | true

# 기존 이미지 삭제
sudo docker rmi ruthetum/blindcafe:1.1.0

# 도커허브 이미지 pull
sudo docker pull ruthetum/blindcafe:1.1.0

# 도커 run
docker run -d -p 8000:8000 /home/ec2-user:/config --name blindcafe ruthetum/blindcafe:1.1.0

# 사용하지 않는 불필요한 이미지 삭제
docker rmi -f $(docker images -f "dangling=true" -q) || true
```