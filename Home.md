# 🥐 Bread-fit

빵과 결이 맞는 사람들을 위한 SNS 서비스 입니다.<br>
빵을 사랑하는 사람들이 서로 정보를 공유하고, 다양한 빵을  알 수 있는 프로그램 입니다.

<br>

## 🥨 팀원 소개 및 역할<a id="chapter-0"></a>

<table>
    <tr height="160px">
        <td align="center" width="170px">
            <a href="https://github.com/yoojin-park19/bread-fit"><img height="120px" width="120px" src="https://github.com/yoojin-park19.png"/></a>
            <br />
            <strong>박유진</strong>
        </td>
        <td align="center" width="170px">
            <a href="https://github.com/Sangdon1029"><img height="120px" width="120px" src="https://github.com/Sangdon1029.png"/></a>
            <br />
            <strong>김상돈</strong>
        </td>
        <td align="center" width="170px">
            <a href="https://github.com/OhRaeKyu"><img height="120px" width="120px" src="https://github.com/OhRaeKyu.png"/></a>
            <br />
            <strong>오래규</strong>
        </td>
        <td align="center" width="170px">
            <a href="https://github.com/ongddree"><img height="120px" width="120px" src="https://github.com/ongddree.png"/></a>
            <br />
            <strong>박서영</strong>
        </td>
    </tr>
</table>
<table>
    <tr>
        <td width="170px">
            <ul>
            <li>홈 페이지</li> 
            <li>게시물 페이지</li>
            </ul>
        </td>
        <td width="170px">
            <ul>
            <li>상품 페이지</li> 
            <li>팔로워 페이지</li>
            </ul>
        </td>
        <td width="170px">
            <ul>
            <li>프로필 페이지</li>
            <li>게시물 페이지</li> 
            <li>오늘의 빵</li>
            </ul>
        </td>
        <td width="170px">
            <ul>
            <li>로그인 페이지</li> 
            <li>회원가입 페이지</li> 
            <li>스플래쉬 페이지</li>
            </ul>
        </td>
    </tr>
</table>

## 🍞 프로젝트 구조
`````
├── README.md
├── package.json
├── public
│   ├── assets
│   └── index.html
├── src
│   ├── App.css
│   ├── App.js
│   ├── constants
│   │   └── index.js
│   ├── index.css
│   ├── index.js
│   ├── pages
│   │   ├── Home
│   │   │   ├── Components
│   │   │   │   ├── Searchuser.jsx
│   │   │   │   └── Userfeed.jsx
│   │   │   ├── index.jsx
│   │   │   └── search.jsx
│   │   ├── Join
│   │   │   ├── index.jsx
│   │   │   ├── membership.jsx
│   │   │   └── setting.jsx
│   │   ├── Login
│   │   │   ├── components
│   │   │   │   ├── PrivateRoutes.jsx
│   │   │   │   └── PublicRoute.jsx
│   │   │   ├── email.jsx
│   │   │   └── index.jsx
│   │   ├── Post
│   │   │   ├── Components
│   │   │   │   ├── CommentList.jsx
│   │   │   │   ├── Inpreply.jsx
│   │   │   │   └── PostHeader.jsx
│   │   │   ├── Feeddetail.jsx
│   │   │   ├── edit.jsx
│   │   │   ├── index.jsx
│   │   │   └── upload.jsx
│   │   ├── Profile
│   │   │   ├── Components
│   │   │   │   ├── PostInfo.jsx
│   │   │   │   ├── PostTypeAlbum.jsx
│   │   │   │   ├── PostTypeList.jsx
│   │   │   │   ├── ProductInfo.jsx
│   │   │   │   ├── ProfileHeader.jsx
│   │   │   │   ├── ProfileInfo.jsx
│   │   │   │   └── Userlist.jsx
│   │   │   ├── [id].jsx
│   │   │   ├── follower.jsx
│   │   │   ├── following.jsx
│   │   │   ├── index.jsx
│   │   │   ├── modification.jsx
│   │   │   ├── product.jsx
│   │   │   ├── productEdit.jsx
│   │   │   └── product[id]DetailDelete.jsx
│   │   ├── Recommend
│   │   │   ├── Components
│   │   │   │   ├── Header.jsx
│   │   │   │   └── RecommendList.jsx
│   │   │   └── index.jsx
│   │   └── layouts
│   │       ├── FollowerHead.jsx
│   │       ├── Layout.jsx
│   │       ├── Mainform.jsx
│   │       ├── MenuHead.jsx
│   │       ├── MenuModal.jsx
│   │       ├── ModificationHead.jsx
│   │       ├── SaveHead.jsx
│   │       ├── Searchhead.jsx
│   │       ├── Searchuserhead.jsx
│   │       ├── Tabmenu.jsx
│   │       └── index.js
│   └── utils
│       └── isLogin.js
└── yarn.lock
``````
## 🥯프로젝트 일정
| 내용 | 일정 | 기간|
|---|---|----|
| 프로젝트 기획 |2021년 12월 18일| 1일 |
| 바닐라JS로 화면 구현 | 2021년 12월 19일 ~ 2021년 12월 23일| 5일 |
| 바닐라JS로 기능 구현 | 2021년 12월 23일 ~ 2021년 12월 29일| 7일 |
| 백엔드 구현 | 2021년 12월 29일 ~ 2022년 1월 3일 | 6일 |
| 리액트로 화면 구현 | 2022년 1월 3일 ~ 2022년 1월 11일 | 9일 |
| 리액트로 기능구현 | 2022년 1월 11일 ~ 2022년 1월 17일 | 7일 |
| API 기능 구현 | 2022년 1월 17일 ~ 2022년 1월 26일 | 10일 |
| 배포 및 리뷰 | 2022년 1월 26일 ~ 2022년 1월 30일 | 5일 |