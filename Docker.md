## 작성자 환경 기준
- Windows 10
- Pycharm IDE 사용

# Docker 개발 환경 초기화

## [Docker documentation](https://docs.docker.com/desktop/windows/install/)
1. Docker Desktop for Windows 설치
2. WSL install 
- powershell 관리자권한으로 실행
```wsl --install```

## Ubuntu
0. wsl2 install 한 후에 ubuntu 사용 가능하게 됨
1. 작성자 이름 설정, 비밀번호 설정

## [Pycharm + Docker](https://www.jetbrains.com/help/pycharm/docker.html)
1. Pycharm Professional 사용
2. Settings - Build, Execution, Deployment - Docker
(여기부터는 공식 documentation에 없는 듯 해서 구글링하여 참조)

# Docker 관련 개념
0. [참고1](https://wooono.tistory.com/123)
1. Docker
2. [Dockerfile](https://wooono.tistory.com/123)
- DockerImage를 생성하기 위한 스크립트 (설정파일)
- 여러가지 명령어를 토대로 dockerfile을 작성하고 빌드하면 docker는 dockerfile에 나열된 명령문을 차례대로 수행하며 dockerimage를 생성해준다.

## Docker 관련 명령어
1. docker documentation(https://docs.docker.com/engine/reference/commandline/docker/)
2. dockerfile documentation(https://docs.docker.com/engine/reference/builder/)
- dockerfile 안에 작성하게 되는 스크립트 명령어
- dockerfile을 담을 디렉토리에서 vi 편집기 등을 사용하여 작성
- 예시    
![image](https://user-images.githubusercontent.com/57309696/158912365-59945037-4a1a-43eb-993c-82056bb0d62a.png)