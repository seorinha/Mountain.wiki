# 📌 Mountain 
### ✅ 산 정보 페이지
![image](https://github.com/seorinha/Mountain/assets/143993635/c86ae284-1b5e-4b64-a431-d64a208413b4)

- Session에 저장된 userId의 사용자에 한해 산 정보페이지와 후기 작성/상세 페이지에 접근 가능
- 산 별로 후기를 따로 관리 하기 위해 mtId를 request 파라미터로 보냄

***

### ✅ 후기 작성, 조회, 수정, 삭제
https://github.com/seorinha/Mountain/assets/143993635/5ea4c626-cb40-4ae8-a105-f9d6209d8523

- 후기 작성: Ajax를 통해 /create로 데이터를 요청하고 mtId, userId, userLoginId, content, file(imagePath)을 DB에 insert
- 후기 조회: 브라우저에서 요청한 reviewList를 DB에서 가져와 View에 보냄
- 후기 수정:  Ajax를 통해 /update로 데이터를 요청하고 reviewId, userId, userloginId, content, file(imagePath)을 DB에 update
- 후기 삭제: Ajax를 통해 /delete로 데이터를 요청하고 reviewId, userId를 보낸 뒤에 일치하는 값을 DB에서 delete

***

### ✅ 즐겨찾기 추가

https://github.com/seorinha/Mountain/assets/143993635/9f877cf7-3f02-45d0-87b8-544654846784

- Session에 저장된 userId의 사용자에 한해 즐겨찾기에 접근 가능
- 로그인이 완료된 상태에서 mtId와 userId를 요청해 즐겨찾기 여부를 확인하고 DB에 저장된 bookmarkList를 /bookmark-list-view로 보냄




