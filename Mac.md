***
# system 정보 확인하기
### full system 정보를 확인하려면
> type `system_profiler` on command line
### 특정 system 정보를 확인하려면
> type `system_profiler | grep processor` on command line
***

# port 관리  
### 특정 포트를 사용중인 프로세스 확인/종료  
> ```
> sudo lsof -i :"포트 번호"
> sudo kill -9 "프로세스 번호"
> ```

***
# homebrew
### homebrew란
> Mac OS를 위한 패키지 관리자 (타자만 쳐서 프로그램을 설치하는 앱스토어)

> `brew install "설치하려는 대상의 이름"`

### homebrew 설치하기
> `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"`

### homebrew command
> * brew install [패키지명] : 패키지 설치
> * brew uninstall [패키지명] : 패키지 삭제
> * brew upgrade [패키지명] : 패키지 업그레이드 : 패키지명 미입력시 전체 업데이트가 됨
> * brew search [패키지명] : 패키지 검색하기
> * brew list : 설치된 패키지 목록 보기
> * brew update : homegrew 업데이터

### homebrew cask
> homebrew 확장으로 Mac용 GUI 애플리케이션을 명령어로 설치할 수 있게 함

> brew cask로 설치한 응용프로그램은 기본적으로 Application 폴더에 설치됨

> 주요 명령어
> * brew cask install [패키지명]
> * brew cask list
> * brew cask upgrade

### home

***
