**_# Virustotal API를 이용한 Python 프로그램 보고서_**

* 개발환경:Window 7 ,Python 2.7
* 개발 목표: Virustotal API를 이용한 폴더내 파일 검사 후 보고서 엑셀 자동완성
* 개발 내용: Cmd 창으로 경로를 입력하기 힘들어 tkFileDialog모듈을 이용하여 폴더찾기 GUI를 구현 및 보낼 파일명 색출
            폴더검색 함수 안에서 파일 경러와 파일을 보내고 응답받은 후 응답받은 json 객체로부터 엑셀 차트 작성후 저장.











***

[그림 1]폴더 지정을 하는 실행 첫 화면

![](https://github.com/Dot-Moon/Moon/blob/master/캡처.JPG)

> folder = tkFileDialog.askdirectory() ##GUI폴더설정



***

[그림 2]선택폴더 경로와 검사중인 파일 출력

![](https://github.com/Dot-Moon/Moon/blob/master/1.JPG)

***
[그림 3]실행이 완료된후 실행된 시간 및 날짜로 생성된 엑셀 파일

![](https://github.com/Dot-Moon/Moon/blob/master/2.JPG)

> workbook.save(str(strftime("%y-%m-%d_%H(h)_%M(m)_%S(s).xls",localtime()))) ##실행된 시간,날짜로 저장

***
[그림 4]엑셀에 정리된 virustotal 보고서

![](https://github.com/Dot-Moon/Moon/blob/master/3.JPG)

***
JSON객체를 처음 봐서 안에 값들을 읽어오는것이 너무 힘들었습니다. 파이썬도 많이 해보지않아서 for문 쓰는법도 익숙하지 않아 더 오래걸린것 같습니다. 
## REFERENCE
* http://duongame.tistory.com/282   -폴더찾기 GUI 
* http://pythonstudy.xyz/python/article/205-JSON-%EB%8D%B0%EC%9D%B4%ED%83%80 -JSON객체 
* http://ifyourfriendishacker.tistory.com/2 - Xlwt사용
* https://wikidocs.net/22 -python 조건문
