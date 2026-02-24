> 최초 작성자: 26.01.23 중앙대학교 하늘/박경운

### 개요
---

OAuth 로그인 시 서버에서 제공하는 응답을 설명한 문서입니다.

모바일에서 활용하는 OAuth 제공자 측 AccessToken을 이용해서 로그인하는 경우와, 웹에서 활용하는 Authorization Code를 이용하는 경우를 모두 커버합니다.

## 응답에 대한 구조

1. success
    
    OAuth 인증 자체가 성공했는지의 여부입니다. 공통응답형식에서 제공되는 success와 별개입니다.
    
2. code
    
    후술되는 code 입니다. OAuth 인증에 대한 결과를 제공합니다.
    
3. message
    
    code에 대한 보다 자세한 메세지입니다.
    

웹의 경우 약속된 redirect URI로 query parameter에 각 값들을 달아서 응답하며, 앱의 경우 공통응답형식의 result 내부에 필드들로 제공합니다.

## LOGIN_SUCCESS

OAuth 인증이 성공하였으며, 프로덕트팀 서비스에 기 가입된 사용자인 경우입니다.

accessToken과 refreshToken을 반환합니다.

## REGISTER_REQUIRED

OAuth 인증은 성공하였으나, 프로덕트팀 서비스에 가입되지 않은 사용자를 뜻합니다.

oAuthVerificationToken을 반환합니다.

해당 토큰은 추후 기존 계정에 OAuth를 연동하거나, 회원가입 시에 제공해야 합니다.

## INFO_MISSING

OAuth 인증이 실패하는 경우입니다. 성공한 경우에도 모종의 사유로 OAuth 제공자 측에서 정보가 제공되지 않은 경우, 해당 응답을 반환하게 됩니다.

기본적으로 발생해서는 안되며, 발생하게 되는 경우 관리자에게 문의하도록 처리해주시면 감사하겠습니다.