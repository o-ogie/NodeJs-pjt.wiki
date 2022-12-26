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
* /login (get)

* /login (post) 

* /join (get)

* /join (post)

* /profile

* /logout


## Admin
* Get /manage

    - Get /User => 유저관리

        - Post /search => 회원이름으로 검색

        - Get /info => 회원정보보기

        - Post /usrBan => 회원이용제한

        - Post /usrMod => 회원정보수정(회원정보, 권한Level)

<br>

    - Get /Board => 게시글관리

        - Post /search => 회원이름, 게시글 검색

        - Get /viewDel => 게시글 삭제

        - Post /viewMod => 게시글 수정
