### 👯‍♀️ 유저

|Function|URL|Method|
|--------|---|------|
|[회원가입](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85.ipynb)|/api/user/join|POST|
|[회원 로그인](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%9A%8C%EC%9B%90%20%EB%A1%9C%EA%B7%B8%EC%9D%B8.ipynb)|/api/user/login|POST|
|[회원 정보 수정](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%9A%8C%EC%9B%90%EC%A0%95%EB%B3%B4%20%EC%88%98%EC%A0%95.ipynb)|/api/user/edit|POST|
|[회원 탈퇴](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%9A%8C%EC%9B%90%ED%83%88%ED%87%B4.ipynb)|/api/user/delete|DELETE|
|[회원 이메일 찾기](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%9A%8C%EC%9B%90%20%EC%9D%B4%EB%A9%94%EC%9D%BC%EC%B0%BE%EA%B8%B0.ipynb)| /api/user/id-finding|POST|
|[회원 비밀번호 찾기](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%9A%8C%EC%9B%90%20%EB%B9%84%EB%B0%80%EB%B2%88%ED%98%B8%20%EC%B0%BE%EA%B8%B0.ipynb)|/api/user/pw-finding|POST|

<br>

### 📌 메인

|Function|URL|Method|
|--------|---|------|
|[작품 전체 리스트 가져오기](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%EC%9E%91%ED%92%88%20%EC%A0%95%EB%B3%B4%20%EB%A6%AC%EC%8A%A4%ED%8A%B8%20%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0.ipynb)|/api/w/product?page={페이지넘버}&size={가져올작품갯수}|GET|
|[특정 카테고리 작품 리스트 가져오기](https://github.com/Ourdus/OurdusBE/blob/proto/integrated%234/Document/API%20document/%ED%8A%B9%EC%A0%95%EC%B9%B4%ED%85%8C%EA%B3%A0%EB%A6%AC%20%EC%9E%91%ED%92%88%EB%A6%AC%EC%8A%A4%ED%8A%B8%20%EA%B0%80%EC%A0%B8%EC%98%A4%EA%B8%B0.ipynb)|/main/2|GET|---|
|[메인 화면3](main3)|/main/3|GET|---|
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
