> 최초 작성자: 26.02.14 중앙대학교 하늘/박경운

### 본 문서에 포함된 내용

Controller에 붙이는 `@Tag` 어노테이션의 `name` 및 `description`을 작성하는 방법

### Name

`{도메인명} | {간략한 설명}`의 형식을 지켜주세요. 도메인명의 **첫 글자는 대문자로 처리**합니다.

`Command` 및 `Query` 컨트롤러를 구분한 경우, `간략한 설명` 란에 붙여주시는걸 강력히 권장합니다.

> *e.g.* `@Tag(name = "Community | 게시글 Query", description = "")`

### Description

필요한 경우에만 추가합니다. Swagger UI 상에서 깔끔하게 보일 수 있도록 **짧고 간결하게 작성**해주세요.  

특정 API를 찾고자 할 때, `name`과 `description`의 조합만으로 쉽게 찾을 수 있어야 합니다.