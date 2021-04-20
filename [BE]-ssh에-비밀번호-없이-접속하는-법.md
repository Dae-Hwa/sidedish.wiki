## AWS에 비밀번호 없이 접속하기

1. 로컬에 키를 생성한다 ->`ssh-keygen`

   비밀번호를 설정할 수 있는데, 비밀 번호 없이 접속하고 싶다면 그냥 엔터를 눌러주면 된다.

   

2. 키 파일 생성 기본 경로는 $HOME/.ssh

   이 때, `.ssh` 디렉토리 내에는 `id_rsa`와 `id_rsa.pub`이 있으면 된다.

   > * id_rsa : private key. 타인에게 노출되면안된다.
   >
   > * id_rsa.pub : public  key, 접속하려는 리모트내에 있는 `autjorized_keys`에 입력해야한다.
   >
   > * authorized_keys: 리모트에 `.ssh`디렉토리 아래에 위치하며 `id_rsa.pub` 키 값을 저장한다.



3. 리모트에 파일을 이동시킨다 >
   `scp -i "pem 파일 명.pem" $HOME/.ssh/id_rsa.pub ubuntu@[dns 서버]:~/`



4. 서버 내에서 파일이 이동 된 것을 `ls` 명령으로 확인 후,

   보내둔 public  key를 `.ssh`의 `authorized_keys`에 넣어줘야 한다.
   쉽게 할 수 있는 명령어는
    `cat id_rsa.pub >> .ssh/authorized_keys`

   `authorized_keys`에 덮어쓰는 것이 아닌, 내용을 추가하겠다는 의미이다.

> .ssh 디렉토리는 중요한 보안정보가 담겨있으므로, 아래의 퍼미션을 추천한다.
>
> ```shell
> chmod 700 ~/.ssh
> chmod 600 ~/.ssh/id_rsa
> chmod 644 ~/.ssh/id_rsa.pub  
> chmod 644 ~/.ssh/authorized_keys
> chmod 644 ~/.ssh/known_hosts
> ```



5. 접속을 하기 위해서는,
   `ssh 리모트 ID@리모트 IP` 를 입력해주면 된다.

   > 예시: `ssh ubuntu@13.456.743.23` 





---

만약 남에게 내 Public key를 보내고 싶다면?

`cat id_rsa.pub` 명령어를 사용하면 나오는 코드를 상대에게 전송하면 된다.



다른 사람의 Public key를 등록해야한다면?
`sudo vim .ssh/authorized_keys` 을 사용해, 내 키의 밑에 붙여넣기 해주면 된다. 