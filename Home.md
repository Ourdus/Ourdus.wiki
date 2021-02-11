### 📌 메인

|Function|URL|Method|Leader|
|--------|---|------|----|
|[메인 화면1](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85.ipynb)|/main/1|GET|---|
|[메인 화면2](main2)|/main/2|GET|---|
|[메인 화면3](main3)|/main/3|GET|---|
<br>

### 👯‍♀️ 유저

|Function|URL|Method|
|--------|---|------|
|[회원가입](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85.ipynb)|/api/user/join|POST|
|[회원 로그인](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%9A%8C%EC%9B%90%20%EB%A1%9C%EA%B7%B8%EC%9D%B8.ipynb)|/api/user/login|POST|
|[회원 정보 수정](naverLogin)|/users/login/naver|GET|Kwak|
|[로그아웃](logout)|/users/logout|GET|---|
<br>

### 🏕 장소

|Function|URL|Method|Leader|
|--------|---|------|----|
|[장소 검색](mapSearch)|/map/search/{keyword}|GET|
<br>


### ✍ 글

|Function|URL|Method|Leader|
|--------|---|------|----|
|[글 작성](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/API%20%EB%AA%85%EC%84%B8%EC%84%9C.ipynb)|/diary/write|GET|
|[글 저장](saveDiary)|/diary/save|POST|
|[지역 글 보기](getLocalDiary)|/diary/{address3}|GET|
<br>

### 📔 마이페이지

|Function|URL|Method|Leader|
|--------|---|------|----|
|[전체 글 보기](getDiary)|/mypage/diary|GET|
|[전체 글 보기 => 필터](getDiary_Filter)|/mypage/diary/{emotion}|GET|
|[전체 글 보기 => 수정](editDiary)|/mypage/diary/edit|PUT|
|[전체 글 보기 => 삭제](deleteDiary)|/mypage/diary/delete|DELETE|
|[즐겨찾기 폴더 보기](getFavorite)|/mypage/favorite|GET|
|[즐겨찾기 폴더 생성](createFavorite)|/mypage/favorite/create|POST|
|[즐겨찾기 폴더 글 보기](getFavoriteList)|/mypage/favorite/{folder}|GET|
|[즐겨찾기 폴더 글 보기 => 필터](getFavoriteList_Filter)|/mypage/favorite/{folder}/{emotion}|GET|
