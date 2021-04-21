### NGINX 란?
-> 동시 접속 처리에 특화된 웹 서버 프로그램.

-> Apache보다 동작이 단순하고, 전달자 역할만 한다.

-> 비동기 처리방식을 사용하는 웹 서버.

## NGINX 사용 방법

> **선행 사항**
>
>  만약 아직 jar파일이 없다면?
>
> > 로컬에서 프로젝트 jar 파일 생성
> > `./gradlew build jar`
>
> 
>
>
> 아직 jar파일을 인스턴스로 넘기지 않았다면?
>
> ```shell
> scp -i [pem file] [upload file] [user id]@[ec2 public IP]:~/[transfer address]
> ```
>
>
> 인스턴스 내에 자바를 실행시킬 수 있도록 JDK 설치
>
> ```shell
> sudo apt-get update
> sudo apt install openjdk-8-jdk
> ```





1. Java 에서 넘긴 .jar파일을 실행시킨다.

   ```shell
   # 그냥 실행
   java -jar [jar파일 명].jar
   
   # 백그라운드에서 실행
   nohup java -jar [jar파일 명].jar &
   ```

2. Nginx를 설치한다

   ```shell
   sudo apt install nginx
   ```

3. Nginx를 설치 하여, 본격적으로 시작하기 전 EC2 퍼블릭 IP에 접속해, 
   Nginx의 default Welcome 홈페이지를 확인한다.


   Nginx의 실행 방법은 다음과 같다.

   ```sh
   sudo service nginx start
   ```

4. 기본 welcome 페이지가 아닌, 우리가 실제로 사용할 톰캣 서버에 연결하기 위해서는 설정을 변경해 줘야한다.
   설정 파일의 위치는 `/etc/nginx/sites-available` 이며, 이 곳의 default를 변경해 주면 된다.

   ```shell
   sudo vim /etc/nginx/sites-available/default
   ```


   default 의 내용을 다음과 같이 변경해주면 된다.

   ```
   server {
       listen 80;
       listen [::]:80;
   
       server_name localhost;
    
       location / {
            proxy_pass http://localhost:8080;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header Host $http_host;
       }
   }
   ```

   여기서 가장 중요하게  것은, location 부분이므로, 그 부분만 수정해 줘도 된다.

   > listen 80;
   >
   > - 80포트로 요청을 받을 때.
   >
   > listen [::]:80;
   >
   > * 80포트로 IPv6에 대한 요청을 받을 때
   >
   > 
   > location
   >
   > * 특정 url을 처리하는 방법을 정의하는 항목.
   > * '/'로 설정 되면 모든 Request에 대해 적용 된다.
   >
   > 
   > proxy_pass
   >
   > * Request에 대해 어디로 리다이렉트 할것인지 설정.

   

   

5. 설정을 모두 마쳤다면, nginx를 재시작하여 실행한다.

   ```shell
   sudo service nginx restart
   ```

6. http:/[서버 IP]로 접속하여 확인 해본다!



## Error 가 발생한다면...

#### A high performance web server and a reverse proxy server 에러

1. 설정을 마치고 Nginx를 재시작 했더니, 그 전에는 잘 되던 nginx가 실행이 안될 때, 아래의 명령어로 확인할 수 있다.

   ```shell
   sudo service nginx status
   # or
   systemctl status nginx.service
   ```

2. 위 에러는 이미 80 포트가 사용중이라는 의미 이므로, 

   `sudo fuser -k 80/tcp`로 80포트를 사용중인 모든 프로그램을 종료시킨 후 실행해보면 된다.



#### 보안 그룹에도 80 포트를 추가했는데, 서버에 연결할 수 없다는 에러가 나타날 때.

1. 80포트를 열어주는 명령어 (이를 실행하려면, 먼저 firewalld를 설치해야한다.)

   ```shell
   sudo firewall-cmd --permanent --zone=public --add-port=80/tcp
   ```

2. 변경 사항 반영

   ```shell
   sudo firewall-cmd --reload
   ```


   변경사항을 확인하고 싶다면

   ```shell
   sudo firewall-cmd --list-all
   ```

---
> [https 설정법](https://gdtbgl93.tistory.com/97?category=795591)
> [프록시 캐싱](https://www.joinc.co.kr/w/man/12/nginx/static)