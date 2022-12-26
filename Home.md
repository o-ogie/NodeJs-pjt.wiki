# 1일차 라우팅 초본 요청 path

## Main 페이지
Get / 
This is a normal paragraph:

    This is a code block.
    
end code block.


## Board

* `/board` <br>
&nbsp;&nbsp;&nbsp;&nbsp; /list <br>
&nbsp;&nbsp;&nbsp;&nbsp; /write <br>
&nbsp;&nbsp;&nbsp;&nbsp; /view <br>
&nbsp;&nbsp;&nbsp;&nbsp; /modify <br>
&nbsp;&nbsp;&nbsp;&nbsp; /delete <br>


## User
* `/user` <br>
&nbsp;&nbsp;&nbsp;&nbsp; /login (get) <br>
&nbsp;&nbsp;&nbsp;&nbsp; /login (post) <br>
&nbsp;&nbsp;&nbsp;&nbsp; /join (get) <br>
&nbsp;&nbsp;&nbsp;&nbsp; /join (post) <br>
&nbsp;&nbsp;&nbsp;&nbsp; /profile <br>
&nbsp;&nbsp;&nbsp;&nbsp; /logout <br>


## Admin
* `/admin`<br>
&nbsp;&nbsp;&nbsp;&nbsp; /mgUser => 유저관리 <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; /info => 회원정보보기<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; /usrBan => 회원이용제한<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; /usrMod => 회원정보수정(회원정보, 권한Level) <br>
&nbsp;&nbsp;&nbsp;&nbsp; /mgBoard => 게시글관리 <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; /viewDel => 게시글 삭제<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; /viewMod => 게시글 수정<br>