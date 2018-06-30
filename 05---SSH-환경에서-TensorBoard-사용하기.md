아래 링크에서 도움을 얻었습니다.  
[How can I run TensorBoard on a remote server?](https://stackoverflow.com/questions/37987839/how-can-i-run-tensorboard-on-a-remote-server)  

전체적인 내용은 remote(SSH) 서버의 특정 포트를 로컬 서버의 포트로 포트포워딩 해주는 것 입니다.  

## 1. SSH 환경에서 Tensorboard 실행시키기  
> 골빈해커의 3분 딥러닝 Chap05에 나오는 내용입니다.  
> TensorBoard 포트는 기본적으로 6006으로 열립니다.  
> `tensorboard --logdir=./logs`  

## 2. Local 환경에서 SSH 포트포워딩 해주기  
> `ssh -L 16006:127.0.0.1:6006 myID@my_server_ip -p serverPort`  
> 위와 같이 명령어를 입력해주면, SSH 환경에서의 6006 포트를 모두 로컬 환경에서의 16006포트로 포트포워딩을 해주게 됩니다.  

## 3. Local 환경에서 TensorBoard 확인하기  
> (https:localhost:16006)   