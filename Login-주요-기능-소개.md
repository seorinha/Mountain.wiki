# 📌 Login
### ✅ 일반 로그인
https://github.com/seorinha/Mountain/assets/143993635/b8d4a9b0-8cbc-44f9-bf62-62e97e3e3cda
- Ajax를 통해 /sign-in으로 데이터를 요청하고 loginId와 password의 hash값을 보낸 뒤에 DB에 저장된 값과 일치 할 때 로그인 허용
- 로그인 성공 시 Session 생성 및 메인 페이지



로 이동

### ✅ 카카오 로그인, 카카오 로그아웃

https://github.com/seorinha/Mountain/assets/143993635/8eb2e055-d722-40e9-91dc-82413cd32304

- 카카오 로그인 :
    - 사용자가 카카오 로그인을 시도하면 클라이언트는 /kakao/callback 엔드포인트로 GET 요청을 보냄
    - 백엔드 서버는 카카오 서버로부터 받은 인가코드를 이용해 카카오 서버에 엑세스 토큰을 요청
    - 엑세스 토큰을 이용 카카오 서버에게 사용자 정보를 요청
    - 사용자 정보를 받으면 백엔드 서버에서 새로운 사용자로 등록하거나 기존 회원정보를 업데이트하여 session에 저장

- 카카오 로그아웃 :
    - 사용자가 카카오 로그아웃을 시도하면 클라이언트는 ‘/kakao/logout’ 엔드포인트로 GET 요청을 보냄
    - 백엔드 서버는 해당 요청을 받아 카카오 로그아웃을 위한 URL을 생성하고 이 URL은 카카오 서버에 로그아웃을 요청하는 엔드포인트 ‘https://kauth.kakao.com/oauth/logout’ 로 이동
    - 카카오 애플리케이션의 REST API 키와 서비스의 로그아웃 Redirect URI를 포함한 요청 파라미터를 설정해 GET 요청을 보냄
    - 카카오 서버는 받은 요청을 처리하여 사용자의 카카오 로그인 session을 만료시키고 백엔드 서버는 카카오에서 제공하는 Redirect URI에서 서비스 측으로 redirect
    - 클라이언트는 redirect URI로 이동하여 ‘/kakao/logout/redirect’ 엔드포인트로 GET 요청을 보냄
    - 백엔드 서버는 해당 요청을 받아 사용자의 세션을 무효화하고, 사용자를 로그인 페이지로 redirect