## 한글파일명 접근 못하는 문제 해결
리눅스 시스템 언어를 변경한다 

sudo apt-get install language-pack-ko
으로 한글 패키지 설치후 
sudo vi /etc/default/locale
로 해당 파일을 열어서 
LANG="ko_KR.UTF-8"
으로 변경


## 배쉬 특정 시간동안 재실행 
while true; do ls; sleep 2; done
2초동안 위 명령을 재실행. 