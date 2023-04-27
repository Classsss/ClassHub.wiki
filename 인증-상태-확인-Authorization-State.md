# 사용된 라이브러리
Microsoft.AspNetCore.Components.Authorization
Microsoft.IdentityModel.Tokens
System.IdentityModel.Tokens.Jwt
System.Security.Claims

# 용어 및 라이브러리 설명
1. JWT토큰

웹에서 사용되는 JSON 형식의 토큰에 대한 표준 규격. 주로 사용자의 인증(authentication) 또는 인가(authorization) 정보를 서버와 클라이언트 간에 안전하게 주고 받기 위해서 사용한다. 기존에는 토큰들과 함께 role이라는 속성을 주어 교수인지 학생인지를 구분하게 하려했으나, 해당 방식은 보안에 있어 굉장히 위험한 방식이다. 따라서 Access Token을 JWT토큰 규격으로 설계하여 OAuth2.0의 Access토큰의 역할도 수행함과 동시에 계정의 이름, 학번 및 교번, 역할을 전송할 수 있게 구현하였다. 

![image](https://user-images.githubusercontent.com/87369656/234865586-c9c02ea7-8950-4f64-b401-21d66da33788.png)

SSO서버의 /token 엔드포인트에 UserId와 AuthorizationCode를 작성해서 보내면 Access Token과 Refresh Token가 응답으로써 반환되는 것이 보인다.
Access Token이 바로 JWT토큰으로 **<헤더>.<페이로드>.<서명>**의 구조로 되어있다. Access Token 값을 분해하면 다음과 같은 구조임을 알 수 있다.

![image](https://user-images.githubusercontent.com/87369656/234866412-edbcb87a-34f0-4226-bc8d-ad118929c4b6.png)

https://jwt.io/

2. 클레임 Claim

클레임은 JWT토큰의 페이로드 레이어에 존재하는 정보 각각을 의미한다.  name / value 쌍으로 이루어져있다.

![image](https://user-images.githubusercontent.com/87369656/234868563-798e464f-4532-4d8a-83ac-b20f58d84ddd.png)


위 이미지는 SSO 서버 프로젝트에서 JWT토큰을 생성하고 적당히 암호화하여 Response JSON에 실어 보내는 과정이다.

![image](https://user-images.githubusercontent.com/87369656/234869365-06ed0c83-f346-4f4b-af73-3031a4390066.png)


위 이미지는 반대로 ClassHub Client 프로젝트에서 로컬 스토리지에 저장된 AccessToken을 불러들여 분해하는 과정이다.

3. 권한 부여 (AuthenticationStateProvider 클래스)
