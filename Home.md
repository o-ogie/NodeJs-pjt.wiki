# 1일차 라우팅 초본 요청 path

## Main 페이지
* Get / 
    + 처음 로그인이 안돼있으면 로그인, 회원가입 렌더
    + 로그인이 되어있다면
        - 일반사용자일 경우 => {{username}}님 환영합니다.
        - 관리자일 경우 => 관리자님 어서오세요.
            - 관리자페이지 이동버튼과 일반 사용자와 같은 게시판 이용이 가능.

## Board

* Get /list 

* /write

* /view

* /modify

* /delete



***


## User<br><br>
* /login (get)<br><br>
* /login (post)<br><br>

![login](https://user-images.githubusercontent.com/118948055/210192498-e835bc45-deeb-4a7b-92c7-82792d7cf40c.gif)

- ID 와 PASSWORD 를 입력해야 로그인이 됩니다.
- 정보가 다를경우 로그인을 할수없습니다.


***


* /join (get)<br><br>
* /join (post)<br><br>

![join](https://user-images.githubusercontent.com/118948055/210192585-389714bb-32cf-4070-bd04-569223143421.gif)

- 회원가입시 ID와 별명이 중복되면 회원가입 진행이 안됩니다.
- 아무런정보를 입력하지 않으면 회원가입이 진행이 안됩니다.
- 회원가입 진행이 완료되면 로그인이 자동으로 되며
- 내정보를 가지고 프로필을 볼수있는 화면으로 이동합니다.

***

* /profile<br><br>

![profile](https://user-images.githubusercontent.com/118948055/210192690-d3892599-b37d-4803-9e0c-a53014a6aa42.gif)

- 내정보들을 볼수있습니다. 각각 게시판 메인 작성글보기 로그아웃을 할수있습니다.


* /logout<br><br>

![logout](https://user-images.githubusercontent.com/118948055/210192778-44a2edaf-07f9-4457-a9fd-2818a85a86c8.gif)

- 로그아웃 시 메인화면으로 이동합니다.

***


## Admin
* Get /manage

    - Get /user => 유저관리

        - Post /search => 회원이름으로 검색

        - Get /info => 회원정보보기

        - Post /usrBan => 회원이용제한

        - Post /usrMod => 회원정보수정(회원정보, 권한Level)


    - Get /board => 게시글관리

        - Post /search => 회원이름, 게시글 검색

        - Get /viewDel => 게시글 삭제

        - Post /viewMod => 게시글 수정


## 사용 DB

    ```DB
    CREATE TABLE user (
    user_id varchar(50) NOT NULL PRIMARY KEY,
    user_pw varchar(50) NOT NULL,
    user_name varchar(50) NOT NULL,
    nickname varchar(50) UNIQUE NOT NULL,
    birth varchar(50) NOT NULL,
    gender varchar(2) NOT NULL,
    phone varchar(15) NOT NULL,
    tel varchar(15),
    date datetime DEFAULT CURRENT_TIMESTAMP,
    level int(2) DEFAULT 3
    );

    CREATE TABLE board (
    idx int PRIMARY KEY AUTO_INCREMENT,
    writer VARCHAR(15) NOT NULL,
    subject VARCHAR(50) NOT NULL,
    content VARCHAR(100),
    date datetime DEFAULT CURRENT_TIMESTAMP,
    hit int DEFAULT 0
    );               
    ```

