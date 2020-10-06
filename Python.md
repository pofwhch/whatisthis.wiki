파이썬 패키지에 대한 정보와 설치 파일에 대한 링크나 도움말이 필요할 때
> PyPI([http://pypi.python.org](http://pypi.python.org))를 참고


***

## 아나콘다 설치

**리눅스 환경**

1. 설치파일 다운  
> https://www.anaconda.com/distribution/  
> https://repo.anaconda.com/archive/  
2. 설치파일 실행  
> 다운로드한 설치파일을 bash 쉘로 실행  
> 예) $ bash Anaconda3-2019.10-Linux-x86_64.sh  
> 설치 경로(설치 중 변경 가능) : /home/[userid]/anaconda3  
3. PATH 설정  
> 설치시 선택
> ```
> Do you wish the installer to initialize Anaconda3
> in your /home/eduuser/.bashrc ? [yes|no]
> [no] >>> yes
> ```
> bashrc 실행
> ```
> $ source ~/.bashrc
> ```
> path 미인식 시 (command not found 에러가 뜬다면)
>> .bashrc 파일 열기
>> ```
>> $ vi ~/.bashrc
>> ```
>> line 추가
>> ```
>> export PATH="/home/username/anaconda3/bin:$PATH"
>> ```
4. Jupyter 실행
> ```
> $ jupyter notebook
> ```