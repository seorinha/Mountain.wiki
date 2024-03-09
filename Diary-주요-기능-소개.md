# 📌 Diary
### ✅ 등산일지 작성, 삭제
https://github.com/seorinha/Mountain/assets/143993635/21a5568a-4963-4ee1-a740-1b23bad93904
- CardView에 userId, post, likeCount, filledLike, commentList를 담아 View로 보냄
- Session에 저장된 userId의 사용자에 한해 일지 작성 창 접근 가능
- 일지 작성: Ajax를 통해 /create로 데이터를 요청하고 userId, userLoginId, content, file(imagePath)을 DB에 insert
- 일지 삭제:  modal에 postId를 부여 → Ajax를 통해 /delete로 데이터를 요청하고 postId를 보낸 뒤 값이 일치하는 post, like, commentList를 DB에서 delete

***

### ✅ 좋아요
https://github.com/seorinha/Mountain/assets/143993635/80b91bb0-2a08-4505-bc75-852763e2eecd
- Session에 저장된 userId의 사용자에 한해 좋아요 누르기, 해제 가능
- 로그인이 완료된 상태에서 postId와 userId를 요청해 좋아요 여부, 좋아요 count를 확인하고 View에 나타냄

***

### ✅ 댓글 작성, 삭제
https://github.com/seorinha/Mountain/assets/143993635/20b354ff-593b-43b2-988a-a12dc7fb7948
- Session에 저장된 userId의 사용자에 한해 댓글 작성 가능
- 댓글 작성: Ajax를 통해 /create로 데이터를 요청하고 userId, postId, content을 DB에 insert
- 댓글 삭제:  Ajax를 통해 /delete로 데이터를 요청하고 commentId를 보낸 뒤 값이 일치하는 데이터를 DB에서 delete