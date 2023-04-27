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

public class SSOAuthenticationStateProvider : AuthenticationStateProvider 클래스를 만들었다.
AuthenticationStateProvider클래스는 현재 사용자의 인증 상태에 대한 정보를 제공해주며, <AuthorizeView Roles="student"> 등 권한에 따른 View 태그를 이용하기 위해 꼭 필요하다. 이 클래스는 Program.cs에 등록해야한다.

GetAuthenticationStateAsync() 함수는 AuthenticationStateProvider 인터페이스에 구현된 것으로 현재 사용자를 설명하는 인증 상태를 비동기적으로 반환해야한다.
ClassHub에서는 해당 메소드에 AccessToken을 로컬 스토리지에서 불러와 디코딩한 뒤 클레임의 리스트를 AuthenticationState객체에 담아 반환한다.

4. 권한 뷰 사용하기

Blazor의 Page렌더링은 App.razor에서 불러와진다. <CascadingAuthenticationState> 태그는 하위태그에게 권한 상태를 전파하는 것으로 App.razor를 둘러싸면 자연스럽게 Notice, LectureMaterial 등의 페이지에서도 권한 정보를 전달받을 수 있게된다. 

![image](https://user-images.githubusercontent.com/87369656/234871491-743412db-c56b-41d7-aff7-992e3805a33d.png)


아래와 같이 <AuthorizeView Roles="student"> 나 <AuthorizeView Roles="professor">태그를 이용해 해당 Roles에 해당하는 인증상태를 가진 클라이언트에게만 해당 내용들을 표시할 수 있다.

![image](https://user-images.githubusercontent.com/87369656/234871894-3280cf69-402f-40ae-8bb1-d976fc5201d8.png)

<Authorized>는 인증이 된 상태인지를 파악하는 것으로 <NotAuthorized> 는 반대의 경우에 해당한다.

이 태그들을 활용하면 내부의 컴포넌트나 태그들이 인증 상태에 따라 출력되는 페이지를 개발할 수 있다!
(예를 들면 교수에게만 나타나는 버튼이나 페이지, 컴포넌트, 학생에게만 나타나는 질문 작성 버튼 등)