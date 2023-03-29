# O Auth 2.0의 구현 방식
Authorization Code Grant : 권한 부여 승인 코드 방식

가장 기본적인 방식, 간편 로그인에 주로 사용

Implicit Grant : 암묵적 승인 방식

권한 부여 승인 코드 없이 바로 Access Token이 발급
, Access Token이 URL로 전달, 만료기간을 짧게 설정

**Resource Owner Password Credentials Grant : 자원 소유자 자격증명 승인 방식**

![image](https://user-images.githubusercontent.com/87369656/228445589-98a0969c-eaa5-4d2e-a806-88c9f543f02e.png)

간단하게 username, password로 Access Token을 받는 방식으로, 
이 방식은 권한 서버, 리소스 서버, 클라이언트가 모두 같은 시스템에 속해 있을 때 사용되어야 하는 방식

Client Credentials Grant : 클라이언트 자격증명 승인 방식

가장 간단한 방식

우리는 **Resource Owner Password Credentials Grant**(자원 소유자 자격증명 승인 방식)을 활용하는게 어떨까싶다.
ID와 PW를 사용자가 직접 입력하고 인증서버도 계정정보를 알고 있어야하기때문에 보안성이 상당히 낮다. 근데 권한 서버, 리소스 서버, 클라이언트가 모두 같은 시스템이긴하다. 아이디랑 비번을 우린 실제로 알고 있어야되는거 아님?

[참고]https://blog.naver.com/mds_datasecurity/222182943542