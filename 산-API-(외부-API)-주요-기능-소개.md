### ✅ 산 API (외부 API) 

![홈화면](https://github.com/seorinha/Mountain/assets/143993635/001ba1b4-93e3-493a-ae1f-53225f7cc393)

- 외부 공공 데이터 포털의 산 정보 API 활용
- 외부 API에 요청을 위한 URL을 생성하고 필요한 파라미터를 설정
- URL을 통해 HTTP연결을 수립하고 ‘/api/mountain-info’ 엔드포인트를 통해 외부 API에 요청을 보낸 후 데이터 처리
- API 서버로부터 받은 응답 데이터는 JSON 형식으로 반환되며 이를 BufferedReader를 통해 읽어들임
- JSON 데이터는 Gson 라이브러리를 사용해 파싱하고 MountainEntity 객체로 매핑해 저장됨