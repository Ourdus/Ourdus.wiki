# Api 명세서

### 👯‍♀️ 유저  
|Function|URL|Method|Token|
|--------|---|------|-----|
|[회원가입](join)|/api/user/join|POST|x|
|[회원 로그인](Login)|/api/user/login|POST|x|
|[회원 정보 조회](User_info)|/api/t/user/info|GET|o|
|[회원 정보 수정](User_edit)|/api/t/user/edit|POST|o|
|[회원 탈퇴](User_delete)|/api/t/user/delete|DELETE|o|
|[회원 이메일 찾기](User_findEmail)| /api/user/id-finding|POST|x|
|[회원 비밀번호 찾기](User_findPw)|/api/user/pw-finding|POST|x|
|[회원 주소정보 조회](User_addressInfo)|/api/t/user/address|GET|o|
|[회원 주소정보 수정](User_addressEdit)|/api/t/user/address/{address_id}|POST|o|

<!--
|[회원 주소정보 삭제](User_addressDelete)|/api/t/user/address/{address_id}|DELETE|o|
|[회원 주소정보 추가](User_addressAdd)|/api/t/user/address|POST|o| -->

<br>

### 📌 작품

|Function|URL|Method|Token|
|--------|---|------|-----|
|[작품 전체 리스트 조회](Product_ListAll)|/api/w/product?page={페이지넘버}&size={가져올작품갯수}|GET|x|
|[카테고리 리스트 조회](viewCategoryList)|/api/w/category/|GET|x|
|[특정 카테고리 작품 리스트 조회](Product_ListAllByCategory)|/api/w/category/{category_id}|GET|x|
|[특정 작품 조회](Product_One)|/api/w/product/{product_id}|GET|x|
|[특정 작품 삭제](Product_delete)|/api/t/w/product/{product_id}|DELETE|o|
|[작품 댓글 추가](Comment_add)|/api/t/w/product/{product_id}/comment|POST|o|
|[작품 댓글 보기](Comment_list)|/api/w/product/{product_id}/comment|GET|x|
|[작품 나의 댓글 삭제](Comment_delete)|/api/t/w/product/{product_id}/comment/{user_id}|DELETE|o|
|[작품 별점순 조회](viewRateProductList)|/api/w/product/rate|GET|x|
|[작품 가격순 조회](viewPriceProductList)|/api/w/product/price|GET|x|
|[작품 조회수순 조회](viewHitProductList)|/api/w/product/hit|GET|x|
|[작품 구매수순 조회](viewPurchaseProductList)|/api/w/product/purchase|GET|x|
<br>

### 📌 작품옵션

|Function|URL|Method|Token|
|--------|---|------|-----|
|[특정 작품 옵션 저장하기](saveOption)|/api/w/{product_id}/option/new|POST|x|
|[특정 작품 옵션 가져오기](viewOptions)|/api/w/{product_id}/option|GET|x|
<br>

### 📌 장바구니

|Function|URL|Method|Token|
|--------|---|------|-----|
|[장바구니 리스트 조회](Cart_ListAll)|/api/t/w/cart|GET|o|
|[장바구니 삭제](Cart_delete)|/api/t/w/cart/{cart_id}|DELETE|o|
|[장바구니 담기](Cart_in)|/api/t/w/cart-in|POST|o|

<br>

### 📌 주문

|Function|URL|Method|Token|
|--------|---|------|-----|
|[주문자 정보 조회](paymentUserInfo)|/api/t/w/payment|GET|o|
|[주문 결제하기](order)|/api/t/w/payment/order|POST|o|
|[주문 리스트 조회](viewOrderList)|/api/t/w/me/order/payment|GET|o|
|[세부 주문 조회](viewOrderDetail)|/api/t/w/me/order/payment/detail/{order_id}|GET|o|

<br>

### 📌 리뷰

|Function|URL|Method|Token|
|--------|---|------|-----|
|[리뷰 전체리스트 가져오기](viewReviewList)|/api/w/product/review?page={페이지넘버}&size={가져올작품갯수}|GET|x|
|[특정 작품 리뷰 리스트 가져오기](viewProductReviewList)|/api/w/product/{product_id}/review?page={페이지넘버}&size={가져올작품갯수}|GET|x|
|[특정 리뷰 가져오기](viewReview)|/api/w/review/{review_id}|GET|x|
|[리뷰 추가](writeReview)|/api/w/review/new|POST|o|
|[리뷰 수정](editReview)|/api/w/review/{review_id}/edit|POST|o|
|[리뷰 삭제](deleteReview)|/api/w/review/{review_id}/delete|POST|o|
<br>


### 📌 프로모션

|Function|URL|Method|Token|
|--------|---|------|-----|
|[프로모션 조회](viewPromotionList)|/api/w/promotion|GET|x|
|[프로모션 별 작품 조회](viewPromotion)|/api/w/promotion/{promotion_id}|GET|x|
|[프로모션 추가](Promotion_in)|/api/w/promotion/new|POST|x|
|[프로모션 수정](Promotion_edit)|/api/w/promotion/{promotion_id}/edit|POST|x|
|[프로모션 삭제](Promotion_delete)|/api/w/promotion/{promotion_id}/delete|DELETE|x|


<br>

### 📌 프로모션 별 작품

|Function|URL|Method|Token|
|--------|---|------|-----|
|[프로모션 작품 추가](PromotionProduct_in)|/api/w/promotion/product/new|POST|x|
|[프로모션 작품 삭제](PromotionProduct_delete)|/api/w/promotion/{product_id}/delete|DELETE|x|

<br>


### 📌 온라인 클래스

|Function|URL|Method|Token|
|--------|---|------|-----|
|[온라인 클래스 전체 조회](viewAllOC)|/api/oc|GET|x|
|[특정 온라인 클래스 가져오기](viewOneOC)|/api/oc/{class_id}|GET|x|
|[온라인 클래스 추가](saveOC)|/api/t/oc/new|POST|o|
|[온라인 클래스 수정](modifyOC)|/api/t/oc/{class_id}/edit|POST|o|
|[온라인 클래스 삭제](deleteOC)|/api/t/oc/{class_id}/delete|POST|o|
|[온라인 클래스 댓글 추가](Comment_add)|/api/t/oc/{class_id}/comment|POST|o|
|[온라인 클래스 댓글 삭제](Comment_delete)|/api/t/oc/comment/{comment_id}|DELETE|o|



<br>

### 📌 오프라인 클래스

|Function|URL|Method|Token|
|--------|---|------|-----|
|[오프라인 클래스 전체 조회](viewOfflineclassList)|/api/c|GET|x|
|[특정 오프라인 클래스 가져오기](viewOfflineClass)|/api/c/{class_id}|GET|x|
|[오프라인 클래스 추가](saveC)|/api/t/c/new|POST|o|
|[오프라인 클래스 수정](modifyC)|/api/t/c/{class_id}/edit|POST|o|
|[오프라인 클래스 삭제](deleteC)|/api/t/c/{class_id}/delete|POST|o|
|[오프라인 클래스 댓글 추가](Comment_add)|/api/t/c/{class_id}/comment|POST|o|
|[오프라인 클래스 댓글 삭제](Comment_delete)|/api/t/c/comment/{comment_id}|DELETE|o|
|[오프라인 클래스 큰&작은 카테고리 조회](viewCategoryOCList)|/api/c/category|GET|x|
|[오프라인 클래스 작은 카테고리와 해당 클래스 조회](viewSmallCategoryOCList)|/api/c/small/{category_id}|GET|x|
|[오프라인 클래스 지역별 해당 클래스 조회](viewRegionalOfflineClass)|/api/c/region/{region_id}|GET|x|


<br>

<br>

### 📌 오프라인 클래스 예약 & 주문

|Function|URL|Method|Token|
|--------|---|------|-----|
|[오프라인 클래스 예약 전체 조회](viewReservationList)|/api/c/reservation|POST|x|
|[오프라인 클래스 주문 전체 조회](viewOCOrderList)|/api/t/c/order|GET|o|
|[오프라인 클래스 사용자 주문내역 조회](viewUserOrder)|/api/t/c/order/{user_id}|GET|o|
|[오프라인 클래스 사용자 주문 추가](saveOrder)|/api/t/c/order/new|POST|o|
|[오프라인 클래스 사용자 주문내역 삭제](deleteOrder)|/api/t/c/order/{user_id}/delete|POST|o|




<br>


<!-- 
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
-->