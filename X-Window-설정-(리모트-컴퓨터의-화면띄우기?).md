현재 하나의 공용 서버(CPU: i7-8700, RAM: 32GB, SSD: 1TB)에 우분투가 깔려있음.
개인용 노트북이나 PC에서 공용 서버에 작업을 돌릴 경우, 일반적으로 SSH를 통해서 접근하여 작업할 수 있으나, 그래픽이나 화면을 볼 수 없다는 문제가 있음. 

[해결책] 
http://ttend.tistory.com/269

http://www.cs.umd.edu/~nelson/classes/utilities/xforwarding.shtml

[상세 설명: 추후 보강 예정]
우분투는 X-Window라는 GUI시스템을 사용하는데 원격에서 화면(GUI)에 접근이 가능

서버에 X-Window Server를 설치와 약간의 환경 설정 및 권한 설정이 필요 

::/etc/ssh/ssh_config::(설정파일 일부)<br>
ForwardAgent yes<br>
ForwardX11 yes<br>
ForwardX11Trusted yes<br>
X11Forwarding yes<br>
::끝<br>

[Ubuntu(로컬) -> Ubuntu(서버)]<br>
ssh -X [hostname]으로 접근하게 되면 일반적으로 X-Window 사용이 가능함. 

[Windows(로컬) -> Ubuntu(서버)]<br>
윈도우즈에 Xwindows를 지원하는 응용프로그램 설치가 필요 <br>
 - https://sourceforge.net/projects/xming/  (Windows 8까지 지원 확인) <br>
 - https://mobaxterm.mobatek.net (설치가 간편하지만 free버전인 경우 광고가 있는듯함) <br>

[Mac(로컬) -> Ubuntu(서버)]<br>
이전 Mac에서는 xwindow를 default로 지원하였으나, 2017년 5월부터 기본 지원을 중단하고, 독립된 프로젝트로 진행<br>
 - https://support.apple.com/en-us/ht201341<br>
 - https://www.xquartz.org<br>

터미널 창에서 ssh -X [hostname]으로 접근하게 되면 일반적으로 X-Window 사용이 가능할 것으로 예상
안될 시에 xquartz app을 설치 후 다시 실행하면 OK