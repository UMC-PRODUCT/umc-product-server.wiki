> Authored By: 중앙대학교 하늘/박경운, 2026-02-27

참고한 글: [릴리즈 노트를 작성해보자](https://velog.io/@s_sangs/%EB%A6%B4%EB%A6%AC%EC%A6%88-%EB%85%B8%ED%8A%B8Release-Note%EB%A5%BC-%EC%9E%91%EC%84%B1%ED%95%B4%EB%B3%B4%EC%9E%90)

## Release Note 란?

버전이 변경될 때, 어떤 부분이 변경 및 추가되었는지 파악하기 위하여 작성하는 문서

## Release Note에 포함되어야 할 내용

아래의 목록과 같은 태그를 기준으로, 발생한 변경사항들을 정리해야 합니다.

`NEW`: 새로운 서비스나 문서가 출시된 경우 (e.g. QR 출석 서비스 출시)
`FEATURE`: 새로운 기능이 추가된 경우 (e.g. 학교별 챌린저 검색 기능 추가)
`CHANGED`: 기존 기능이 수정 또는 변경된 경우 (e.g. 회원 검색 기능에서 여러 개의 쿼리 파라미터를 제공할 때 OR 조건으로 제공하도록 변경)
`FIXED`: 기존의 오류 및 버그가 수정된 경우 (e.g. 공지사항 수신 현황 조회가 20초 가량 걸리던 문제 해결)
`DEPRECATED`: 제공되고 있는 기능이 중단된 경우 (e.g. 일정과 함께 출석부를 생성하는 API 지원 중단)

## UMC PRODUCT 버전 관리

`major.minor.patch` 형식의, [Semantic Versioning](https://namu.wiki/w/%EC%8B%9C%EB%A7%A8%ED%8B%B1%20%EB%B2%84%EC%A0%84)을 사용합니다.

각 버전은 표준을 따라, 하위 호환성 및 리팩토링 등의 여부에 따라 변경합니다.