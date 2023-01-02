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




## User
* /login (get)<br><br>
&nbsp;&nbsp;- login page

* /login (post)<br><br>
&nbsp;&nbsp;- login page  

![login](https://user-images.githubusercontent.com/118948055/210192498-e835bc45-deeb-4a7b-92c7-82792d7cf40c.gif)



* /join (get)<br><br>
&nbsp;&nbsp;- join page

* /join (post)<br><br>
&nbsp;&nbsp;- join page

* /profile<br><br>
&nbsp;&nbsp;- profile page

* /logout<br><br>
&nbsp;&nbsp;- logout page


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

