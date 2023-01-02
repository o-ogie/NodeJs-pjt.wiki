### `22.12.26 (1일차)`<br>
* ### 세욱
<br>
:blush: To-do : 

    1. 라우터 파악,역한 분담, 팀 회의 진행하기.
    2. index.html 틀 구상하고 만들기.

<br>
<br>
:+1: Done : 

    1번완료, 2번 미완..

<br>
<br>
:black_circle: Issue :
<br>
<br>
:receipt: review : 

    디자인하는 것 자체에 너무 힘듬을 느낌....

<br>
<br>

* ### 정민
<br>
:blush: To-do : <br><br>게시판구현 담당을 맡음 
     *1.board>router 체크 및 관련 폴더,파일 생성 <br><br>
     *2.GET요청시 각 라우터 마다 res.render() 구현 <br><br> 
     *3.server <-> mysql 응답구조 공부 <br><br>
<br>
<br>
:+1: Done : 1,2완료! 3추가공부 필요.
<br>
<br>
:black_circle: Issue :
<br>
<br>
:receipt: review : 
* 아직 controller - services - repository 구조에서 각 역활이 와닿지 않음.
* git을 간만에 쓰니까 기억이 잘 나지 않았음.<br><br>
<br>
<br>


* ### 홍태
<br>
:blush: To-do : <br><br>
    * 1. 팀회의 진행 , 역할 분담 , Github 설정 및 사용규칙 정리<br><br>
    * 2. 라우터 파악
<br>
<br>
:+1: Done :<br><br>
    * 1. ❌  1번만 완료
<br>
<br>
:black_circle: Issue :<br><br>
    * 초기설정에서 조금 많이 버벅거렸다. Github도 많이써보질 않아서 무언가를 할때<br><br>
    * 헷갈리기도 하고 잘못하면 터질거같은 생각에 세욱님한테 몇번씩 물어보면서 한다<br><br>
    * commit 하는 습관을 들이고싶어서 기능 조금구현되면 commit을 하려고 노력했다(제대로 되지는않음)<br><br>
    * commit message도 헷갈림..<br><br>
<br>
<br>
:receipt: review :<br><br>
    * 오늘은 컨셉과 역할분담 각자의 라우터파악만 해도 많이했다고 생각했다<br><br>
    * 하지만 다른팀들은 날라다니고있었다 초조함을 느꼈다...<br><br>
    * 머리와 손이 따로논다 분명히 되야되는데 왜안되는지 모르겠다<br><br>
    * 구현하면서 막히면 구글링하고 찾아 공부하는데 시간이 너무 오래걸린다<br><br>
<br>
<br>

***

### `22.12.27 (2일차)`<br>
* ### 세욱
<br>
:blush: To-do : 

    1. user login,join, logout구현.


<br>
<br>
:+1: Done : 

    1번완료
<br>
<br>
:black_circle: Issue : 

    여전히 index페이지 만드는게 너무 어렵다.

<br>
<br>
:receipt: review : 

    시간분배를 잘 못한 탓에 admin을 일단 과감히 버리고 user쪽으로 투입하기로 했다. 지금까지 자기 할것 만 하고 너무 생각없이 한 것 같다.

<br>
<br>



* ### 정민
<br>
:blush: To-do : 1.mysql응답구조 확실히 파악하기 2.crud// c구현해보기
<br>
<br>
:+1: Done : 1.흐름파악완료 2.미완성..
<br>
<br>
:black_circle: Issue :글 작성완료시 mysql에 데이터가 담기긴하나 어떤 내용을 입력하더라도 subject엔 0 content엔 null 값이 담김
<br>
<br>
:receipt: review : 
* node를 배우기 전 crud게시판 수업 때 공부를 안했어서 더 어렵게 느껴지는 것 같음.
* 왜 콜백함수로 이루어지는 지 controller, service, repository 로 나눠서 하는 이유가 뭔지 어느정도 납득은 됐다.
* 팀원들이 도움을 많이 줬다. 좀 더 분발해야 겠다.
<br>
<br>



* ### 홍태
<br>
:blush: To-do : <br><br>
    * 1. User/Login , User/Profile 구현하기
<br>
<br>
:+1: Done :<br><br>
    * 1. User/Join -> 회원가입 기능 ( 부가적인 기능은 추후에.. )
<br>
<br>
:black_circle: Issue :<br><br>
    * 이슈가 짜잘하게 너무많았다.. 오류가 너무많이 발생해서 하루종일 <br><br>
    * 뭐가문제였는지 찾으러 다니기만 했던것 같다

<br>
<br>
:receipt: review :<br><br>
    * 첫째날 회의 이후에 갈피를 잘 못잡고 있었는데 교수님이 와서<br><br>
    * 방향을 제시해주었다. 세욱님이랑 같이 User부분부터 마무리짓기로 했다<br><br>
    * 확실하게 방향을 세우는게 중요한거같다.. 이거했다가 저거했다가.. 정신이없었다<br><br>
    * 너무어렵다
<br>
<br>

***

### `22.12.28 (3일차)`<br>
* ### 세욱
<br>
:blush: To-do : 

    1. 쿠키에 로그인 정보들 저장하고 객체화하기.
    2. 로그인 회원가입 로그아웃 내정보 버튼 만들기.
    3. index page 무한 슬라이드 구현하기.


<br>
<br>
:+1: Done : 

    1. 쿠키에 로그인 정보들 저장하고 개체화 하기 + JOSN형식으로 저장 + 한글 인코딩까지.
    2. 로그인 회원가입 로그아웃 내정보 버튼 만들기.
    3. index page 무한 슬라이드 구현하기.

<br>
<br>
:black_circle: Issue : 

    한글 표현은 비트수가 다르기 때문에 인코딩이 필요하다.
    encodeURL(), decodeURL()을 사용해서 인코딩 디코딩을 하면서 사용하던지, 데이터 베이스 쿼리문을 날려서 직접 찾아 오던지 해야한다.

<br>
<br>
:receipt: review : 

    index page 화면구성이 진도가 안나간다.... css는 왤케 어렵고 많은지 노력이 많이 필요할 것 같다. 
    최대한 해보고 프로젝트가 끝나면 반성하면서 따로 페이지 만들기 연습을 해봐야겠다.

<br>
<br>


* ### 정민
<br>
:blush: To-do : 1.mysql에 내가 입력한 값으로 데이터 담기게 하기 2.view페이지 구현하기 3.list페이지 구현하기
<br>
<br>
:+1: Done : 1,2완료! 3 미완성.
<br>
<br>
:black_circle: Issue : 리스트페이지에서 랜더링은 되는데 데이터값이 표현이 안됐다. 오류메세지도 안떴고 한참을 해매다가 html에서 {% for item in list } 마지막에 %을 안붙여서 표현이 안됐었다..
<br>
<br>
:receipt: review : 
* 각 라우터마다 index를 어떻게 주고 받아야 할지 감이 잡힘.
* 오늘도 역시 팀원들의 도움이 큼.. 혼자서는 아직 못하겠다.
* 전 기수 코드를 참고하려고 하니까 오히려 더 꼬이고 틀에 박히는 것 같다.

* ### 홍태
<br>
:blush: To-do : <br><br>
    * 1. User/Login , User/Join , User/Profile 화면구성 및 기능구현완료 <br><br>
<br>
<br>
:+1: Done :<br><br>
    * 1. User/Login , User/Join 화면구성 및 메인페이지와 연동완료<br><br>
<br>
<br>
:black_circle: Issue :<br><br>
    *  DB에서 값을 가져와 Cookie로 저장하여 사용하는데 한글은 외계어처럼(%2314%@31%%!@) 되어서 에러가 있었다<br><br>
    *  민수님 팀에서도 동일한 문제가있어서 조언을 받았다<br><br>
    *  세욱님이 encoded/decoded를 사용하여 해결하였다<br><br>
    *  작업만 생각하다보니 자꾸 commit을 까먹는다 내일은 잘해야지<br><br>
<br>
<br>
:receipt: review :<br><br>
    * 점점 바보가 되어가는거같다 값을 사용하려고 형변환하며 조작하는데<br><br>
    * 아무것도 기억이 안나서 세욱님에게 1:1강의를 받았다<br><br>
    * 디자인은 너무어렵다<br><br>
    * 뭘 하는거같긴한데 하는게 없는거같다..<br><br>
<br>
<br>


***


### `22.12.29 (4일차)`<br>
* ### 세욱
<br>
:blush: To-do : 

    1. index page 게시판 공지사항가는 a태그 css 꾸미고 사진 때려 넣기.
    2. board node list, delete, modify 도와서 끝내기.
    -----------이후 된다면------------
    3. index page css다듬기... 
        - 자동 슬라이드 버튼 누를때 시간 초기화하기.


<br>
<br>
:+1: Done : 

    1번, 2번, 3번완료
    

<br>
<br>
:black_circle: Issue : 

    

<br>
<br>
:receipt: review : 
    

<br>
<br>

* ### 정민
<br>
:blush: To-do : 1.List게시글 클릭시 view로 넘어가기 
                2.Modify구현하기  
                3.시간남으면 delete구현 
<br>
<br>
:+1: Done : 1,2완료! 3추가공부 필요.
<br>
<br>
:black_circle: Issue :
<br>
<br>
:receipt: review : 
* write와 list작업을 거치고 나니까 modify작업이 비교적 수월했음.하지만 조금 더 연습이 필요함.
* 작업날이 며칠 안남아서 delete는 세욱님이 작업을 해주셨다. 시간이 되면 따로 내가 직접 구현해봐야겠다.
<br>
<br>

* ### 홍태
<br>
:blush: To-do : 

    1. 회원가입 시 환영페이지로 이동하기(Profile이랑 똑같아서 Profile로 이동함)
    2. 회원가입 시 중복되는 아이디와 닉네임은 회원가입이 안되도록 설정

<br>
<br>
:+1: Done : <br><br>

    1. 회원가입 시 환영페이지로 이동하는것 구현

    

<br>
<br>
:black_circle: Issue : <br><br>

    1. 모든 작업들이 이슈고 문제이다..
    

<br>
<br>
:receipt: review : <br><br>

    1. 중복값 확인하는데에 많은 어려움이 있었다. 3가지 방법정도가 생각났는데
    2. 첫번째가 실시간으로 확인해주기 두번째가 중복확인 창띄어서 체크해주기
    3. 세번째가 회원가입시에 repository->DB 확인작업 하기
    4. 만만치가 않다..  

<br>
<br>

***


### `22.12.30 (5일차)`<br>
* ### 세욱
<br>
:blush: To-do : 

    1. 슬라이드 버튼으로 넘길시 5번에서 1번으로 갈때 사진 바뀌는게 보이는거 고치기
    2. 회원가입 중복제거, 아이디 한글 검사 기능 구현     (아마 같이 해야할 것같다.)
    3.

<br>
<br>
:+1: Done : 

    ;
    

<br>
<br>
:black_circle: Issue : 

    

<br>
<br>
:receipt: review : 
    

<br>
<br>

* ### 정민
<br>
:blush: To-do : 

    1. view페이지에서 수정,삭제 본인만 가능하게 하기
    2. list.html, list.css 작업하기
    3.

<br>
<br>
:+1: Done : 1완료, 2미완성..

    ;

<br>
<br>
:black_circle: Issue : html,css를 오랜만에 하니 많이 기억도 안나서 시간효율이 굉장히 안나왔다..

   
<br>
<br>
:receipt: review : 
view페이지에서 수정,삭제를 그 게시글을 작성한 본인한테만 버튼이 보이게끔 작업을 진행했다. 세욱님의 도움을 많이 받았다. nunjucks 문법이 익숙하지 않아서 힘들다..
html,css 가 많이 부족하다는 것을 다시 한번 느꼈다. 공부를 많이 해야할 것 같다.


<br>
<br>

* ### 홍태
<br>
:blush: To-do : <br><br>

    1. 회원가입 시 중복되는 아이디와 닉네임은 회원가입이 안되도록 설정
    2. HTML CSS 마무리작업 / 부가적인 기능들 및 화면구성하기


<br>
<br>
:+1: Done : <br><br>

    1. 회원가입 시 중복되는 아이디와 닉네임은 회원가입이 안되도록 설정


<br>
<br>
:black_circle: Issue : <br><br>

     1. 처음부터 끝까지

<br>
<br>
:receipt: review : <br><br>
    
     1. 중복확인 기능을 넣으려고 하루를 다쏟은것같다.. 결국 완벽하진 않아보이지만
     2. 세욱님과 교수님의 도움이 컷다(사실 세욱님이 다하심)
     3. 이해를 잘하고..흐름만 잘알았더라면 나도 간단하게 생각했을텐데.. 아쉽다
     4. 시간을 너무많이 할애한것도 아쉽다.. 아쉬움의 연속이다

<br>
<br>

***

### `22.12.31 (6일차)`<br>
* ### 세욱
<br>
:blush: To-do : 

    1. 
    2. 
    3.

<br>
<br>
:+1: Done : 

    ;
    

<br>
<br>
:black_circle: Issue : 

    

<br>
<br>
:receipt: review : 
    

<br>
<br>

* ### 정민
<br>
:blush: To-do : 

    1. write,view,modify html,css작업 최대한 끝내보기
    2. 
    3.

<br>
<br>
:+1: Done : 

    ;
    

<br>
<br>
:black_circle: Issue : 

    

<br>
<br>
:receipt: review : 확실히 html내용이 없으니까 보여지는게 너무 없다.. 게시판을 위주로 작업하는 사이트들을 참고했는데 이런 홈페이지들은 광고창도있고 이미지도 많아서 뭔가 채워져있어보이게된다.. 작업물을 일관성있게 보이게 하기 위해선 홍태님이 꾸민 로그인페이지 백그라운드를 그대로 따와야 하나 싶다..
    

<br>
<br>

* ### 홍태
<br>
:blush: To-do : <br><br>

    1. login/Join/Profile 페이지 애니메이션 효과로 꾸미기
    2. Join input box 안의 내용 움직이기


<br>
<br>
:+1: Done : <br><br>

    1. login/Join/Profile 페이지 애니메이션 효과로 꾸미기
    2. Join input box 안의 내용 움직이기

<br>
<br>
:black_circle: Issue : <br><br>

     1. ❌ 

<br>
<br>
:receipt: review : <br><br>
    
     1. 점심부터 Discord로 만나서 작업하였다. 기능은 없어도 화면에 뭐라도 좀 보여줘야
     2. 될것같아서 애니메이션 효과를 좀알아보았다.
     3. User관련된 background의 컨셉은 동일하게 하였으며 Join시 inputbox도 움직이게하였다
     4. 물론 내가 머리를 짜내서 한건아니지만 CSS는 정말 대단하다

<br>
<br>
