Jupyter 컨테이너를 더 편리하게 관리할 수 있도록 도와주는 Application

저장소 링크: https://github.com/dlehdgud2380/jupyter_container_management_system

개발상황: [https://github.com/dlehdgud2380/jupyter_container_management_system/wiki/개발상황](https://github.com/dlehdgud2380/jupyter_container_management_system/wiki/%EA%B0%9C%EB%B0%9C%EC%83%81%ED%99%A9)

버전관리: Dev → Main

# 기술스택

## Backend

1. Django == 4.0.1
    - endpoint 형태로 제공한다는 장점, ORM을 이용한 Database 관리 등등의 장점
    - dashboard를 template를 이용하여 개발이 편리한  프론트엔드 개발환경
    - 이 컨테이너에 대한 정보를 DB로 하여금 관리하기 위해 사용하였음 (이를 ORM과 어드민페이지로 쉽게 관리 가능)
    - 비슷한 백엔드 프로임워크로는 flask가 존재하나 이 프레임워크는 처음부터 직접 다 설계를 해야함(하지만 장고는 다 제공)
2. sqlite3
    - 간단하게 설계할 목적으로 사용하였음
    - mysql, postgreSQL이 존재하나 이를 구축하려면 일단 시간이 필요함, 간단하게 구축하려고 목표를 담았기 때문에 사용하지 않았음

## Frontend

1. bootstrap 4.6.1
    - 기본적으로 사전 정의된 디자인 바탕으로 빠르게 웹페이지 설계가 가능
    - 직접적으로 애니메이션이나 디자인 할 필요없이 자동으로 적용되어있음
    - IE11 환경도 염두를 하고 4.x버전을 사용하였음
2. axios 0.25.0
    - 이전 회사에서 사용경험이 있어서 사용하였음
    - ajax의 기능도 담고 있으면서 보다 더 간단하게 구현 할 수 있다는 점에서 사용
    - ajax는 참고로 jquery를 써야만 간단하게 구현 가능 하지만 axios는 그럴 필요가 없음
    - 호환성 이점이 있음 (IE11도 지원한다는 점)
3. *jQuery 3.6.0*
    - bootstrap 4는 jquery에 의존하므로 사용할 수밖에 없었음

## Environment

1. Ubuntu 18.04 LTS from WSL2
    - 윈도우 환경에서 접근하기 쉽고 WSL2는 Hypervisor 기반 가상화 환경에서 사용되므로 Native처럼 사용 가능
    - CentOS나 Ubuntu같은 배포판을 직접 설치해서 테스트 하는 방법이 있음
2. Docker 20.10.12
    - Jupyter 컨테이너를 이용한 프로젝트이기 때문에 Docker를 사용
    - 비슷한 프로그램으로 Potman이 있음
3. Python 3.8
    - 가장 익숙한 언어인 Python언어를 활용하여 작성하였다.
4. VScode
    - Plugin이 많고 많은 언어를 지원하고 가벼운 디버깅정도는 지원하는 가벼운 Editor
    - pycharm이라는 jetbrain사의 IDE가 있고 또는 파이썬의 IDLE이 있음
5. Postfix
    - 도커 로그의 이메일을 보내는 데 사용하였음
6. handmade jupyter 이미지
    - ubuntu 18.04 기반 컨테이너 + jupyter 설치

# 프로젝트 관리

- 버전관리: Dev → Main
- Github에 저장소를 만들어 관리
- 개발 상황을 github wiki page로 하여금 정리중

# 개발 구상

## 1. 개발 계기

여러 jupyter컨테이너의 정보를 가져오고 이를 이메일로 보내고 로그를 저장한다는 점에서 컨테이너를 좀 더 편하게 관리 할 수 있는 프로젝트로 생각하여 구상하였음

## 2. 기능

- jupyter 컨테이너를 관리할 수 있는 모듈
    - 컨테이너 관리 기능
        - 컨테이너 생성 및 연결
        - 컨테이너 시작 및 정지
        - 컨테이너 제거
        - 컨테이너 정보 조회
        - 컨테이너 상태 조회
        - 주피터 토큰 가져오기
        - 주피터 컨테이너 접속 정보 txt로 저장
    - 컨테이너 접속 정보 이메일 전송das
    - 로깅 기능
        - 로그 기록 및 txt 저장
        - 로그 txt 불러오기
- jupyter를 관리할 수 있는 웹 기반 dashboard - frontend, django
    - 위의 컨테이너 관리 기능을 웹으로 컨트룰
    - 로그를 웹에서 조회
    - 컨테이너 정보를 DB로 관리
    - admin과 user간의 대쉬보드 분리 - 미구현

## 3. 핵심 기능 개발에 대한 고찰

### 핵심 주요 기능

1. 로그
    - 컨테이너 이름이 담긴 공유 디렉터리를 만들어서 컨테이너 접속정보와 로그를 담는 구상을 하였음
    - 처음에 파이썬 쓰레드로 활용하여 시도하려고 하였으나 한번 실행된 쓰레드가 끝나지 않으면 django가 그 다음 요청을 처리 하지 못하였음
    - 쓰레드 상속을 해제하고 endpoint로 요청이 들어왔을때 처리하는 방법으로 만들었음
    - socket을 쓰고자 하는 방법을 구상하였으나 socket은 server와 client간의 1:1 통신을 해야하므로 port를 따로 지정해서 해야하는 것으로 알고 있음
    여러개의 컨테이너가 생성된다면 포트 지정수가 많아짐
2. 이메일
    - 우분투 기반 컨테이너를 만들어서 postfix 패키지 구축 후 이메일 보내는 시도를 하였음
    - 호스트로 구축할 수 있으나 하나의 독립된 컨테이너로 구축을 시도 해보고 싶었음
    - 쥬피터 토큰값이 서버 새로 켜질때 마다 초기화 되기 때문에 새로 컨테이너 생성 될 때 마다 보내기 보다는 원할때 보내는 식으로 구현

# 시스템 구조

## Backend

![58359A00-CB05-4588-AD9A-62DAE25AC89A](https://user-images.githubusercontent.com/4518740/159444759-cb496e41-9ffa-4375-8e50-bb1e53d3a999.png)

- 컨테이너 관리, 로그, 이메일 요청 모두  endpoint에  HTTP요청을 통하여 관리하는 식으로 구축하였음
- 컨테이너 정보는 sqlite3를 orm을 통해서 저장하는 식으로 관리
- 컨테이너의 정보는 공유디렉토리 내의 컨테이너 디렉토리에 txt형태로 저장되어있음

### endpoint

1. dashboard/
    - Method: HTTP GET
    - DB에 저장된 컨테이너 리스트들을 불러옴
2. dashboard/{container_id}
    - Method: HTTP GET
    - 특정 컨테이너의 상세정보를 불러옴
3. dashboard/make
    - Method: HTTP POST
    - Param: [컨테이너 이름, 컨테이너 포트, 요청한 클라이언트]
    - 생성한 도커컨테이너의 정보를 sqlite3에 저장
    - 컨테이너의 정보가 담기는 공유디렉터리 생성
    - 도커 컨테이너 생성하는 기능
4. dashboard/remove
    - Method: HTTP POST
    - Param: [컨테이너 이름]
    - jupyter_test1 이라는 컨테이너가 있을 경우
    jupyter_test1의 컨테이너와 공유디렉터리를 삭제
5. dashboard/power
    - Method: HTTP POST
    - Param: [컨테이너 이름]
    - jupyter_test1 이라는 컨테이너가 있을 경우
    jupyter_test1 컨테이너를 docker stop하거나 docker start의 명령을 내림
6. dashboard/email
    - Method: HTTP POST
    - Param: [컨테이너 이름]
    - jupyter_test1 이라는 컨테이너가 있을 경우
    jupyter_test1의 컨테이너의 접속정보를 클라이언트의 이메일로 보냄
7. dashboard/log
    - Method: HTTP GET
    - Param: [컨테이너 이름]
    - jupyter_test1 이라는 컨테이너가 있을 경우
    jupyter_test1의 로그를 5초 간격으로 요청함
    - 컨테이너의 상태가 stop된 상태인 경우 최신 log만 한번 가져옴

## Frontend

### 웹 화면

![모바일 페이지](https://user-images.githubusercontent.com/4518740/159444798-a3452122-d046-4717-bed5-fad8d3650187.png)

모바일 페이지

![컨테이너 리스트](https://user-images.githubusercontent.com/4518740/159444931-2512ee6a-e28f-4dc9-98a4-60c390235d99.png)

컨테이너 리스트

![컨테이너 상세정보](https://user-images.githubusercontent.com/4518740/159444983-33aa3ba0-b042-466b-8dd2-810a86c04e98.png)

컨테이너 상세정보

## 기능

### 컨테이너 리스트 페이지

![컨테이너 리스트](https://user-images.githubusercontent.com/4518740/159445141-ec069cd0-cea3-4c27-a073-195d48521e76.png)

컨테이너 리스트

![컨테이너 생성 Modal](https://user-images.githubusercontent.com/4518740/159445313-de0d07dd-3294-4409-aac0-95365a400feb.png)

컨테이너 생성 Modal

- django template의 for문을 활용하여 데이터를 table에 담아서 표시 하였음
- bootstrap의 modal을 활용하여 컨테이너 생성하는 form 구현

### 컨테이너 정보 상세 페이지

1. **Modal**

![컨테이너 생성 Modal](https://user-images.githubusercontent.com/4518740/159445313-de0d07dd-3294-4409-aac0-95365a400feb.png)

컨테이너 생성 Modal

![이메일 발송 모달](https://user-images.githubusercontent.com/4518740/159445384-619eb736-0265-4602-b950-1f8012ecbb18.png)

이메일 발송 모달

![컨테이너 제거 모달](https://user-images.githubusercontent.com/4518740/159445427-a75cac4e-fc29-4696-8e50-0b17eed7d638.png)

컨테이너 제거 모달

- 모두 Bootstrap의 모달을 활용하여 form으로 구현하였음
- 이메일 발송 및 컨테이너 제거 같은 경우는 django template의 변수를 활용하여  form에 value를 넣고 form은 display:none 으로 하였음

1. **container stop, run button**

![컨테이너 작동중 일때](https://user-images.githubusercontent.com/4518740/159445476-e209838c-124d-4a8b-aab1-9ff4d5e6472d.png)

컨테이너 작동중 일때

![컨테이너 정지 상태일 때](https://user-images.githubusercontent.com/4518740/159445529-a021e679-84a7-46db-a289-005c478785c0.png)

컨테이너 정지 상태일 때

- django template 기능 중 {% if %}를 활용하여 {{ [container.health](http://container.health) }} 의 값에 따라서 버튼 활성, 비활성화 하였음
- 쥬피터 토큰은 새로 시작할때 마다 초기화 되기 때문에 컨테이너가 stop 상태일 경우 None으로 표시하게 하였음

![컨테이너 로그](https://user-images.githubusercontent.com/4518740/159445570-59e11ec9-64de-4cbf-af3f-e74ec48cce19.png)

컨테이너 로그

- 컨테이너 로그는 axios를 활용하여 dashboard/log 와 http get 통신함
- 로그를 최신정보를 불러와야 하므로 setInterval함수를 이용하여 5초마다 반복하여 요청할 수 있도록 하였음.
1초로 지정하면 추후 많은 접속자가 사용했을 때에 서버 쪽 IO 와 네트워크에 부담이 커질 수 있어서 약간의 간격을 두었음
- 컨테이너가 STOP 상태인 경우에는 최근 로그 한번만 불러오는 식으로 구현을 하였음

# QA

## 1. 개발 못 한 기능

- 사용자용 대쉬보드
    - 로그인 기능이 구현이 되지 않고 사용자 관련 모델이 구현되지 않았음
    - 추후 모델과 로그인 기능이 구현이 되면 django template를 활용하여 필요한 부분만 렌더링 되게 구현할 예정

## 2. 버그 및 의심 (확인 못한것)

- 컨테이너를 생성 할 때 빈 칸으로 보내게 될 경우 발생할 문제
- 엔드포인트에 sql문이 담긴 파라미터가 담긴 request가 들어올 경우 sql injection이 발생할 수 있는 위험

## 3. 한계 및 개선 필요한 부분

- 시간 부족으로 인해 user와 로그인 기능이 되지 못한 점
- 보안 관련 된 부분 예를 들어 sql injection 이런것에 대해 신경을 못 쓴 것
- 이메일 컨테이너의 개선(ex. client한테 보내는 것, 구축했을 때 작동 안되는 문제 등등)
- 프론트엔드단에서 컨테이너를 생성 할때 빈칸으로 보내지 못 하게 방지
- docker sdk를 너무 늦게 알아버린점