# 📌 User
### ✅ 회원가입

https://github.com/seorinha/Mountain/assets/143993635/dca0bb35-4a3f-4bf4-a2f5-2e17ea27f8b9

- Ajax를 통해 /is-duplicated-id로 데이터를 요청하고 loginId값을 보낸 뒤에 중복된 값이 DB에 없으면 ‘사용가능한 ID입니다’를 나타냄
- ID, md5 알고리즘을 사용해 hash값을 DB에 저장한 hashedPW, name, email을 request 파라미터로 보내고 응답값을 JSON으로 받음