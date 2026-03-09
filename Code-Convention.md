### 1. QueryDSL 사용 시 QClass는 Static Import를 활용해주세요.

```java
QNotice notice = QNotice.notice; // (X)

import static com.umc.product.notice.domain.QNotice.notice; // (O)
```

### 2. DTO에는 `@Builder`를 반드시 붙여주세요.

`new` 생성자는 필드 순서에 영향을 받아서 추후 코드 변경에 제약사항이 발생합니다.

### 3. 함수의 매개변수가 2개 이상이고, 길어지는 경우 줄바꿈을 통해서 구분해주세요.

```java
// 틀린 경우 : 마지막 매개변수 뒤에 줄바꿈을 하지 않음
public Page<Notice> findByClassification(
	NoticeClassification classification,
	Pageable pageable) {
	
	// .. some code
}

// 틀린 경우: 줄바꿈을 아예 하지 않았음
public Page<Notice> findByClassification(NoticeClassification classification, Pageable pageable) {
	// .. some code
}

```

```java
// 올바른 경우

public Page<Notice> findByClassification(
	NoticeClassification classification,
	Pageable pageable
) { // 여기도 정확하게 이렇게 되도록 해주세요. (추후 line changes에 영향을 미칩니다.)
	// .. some code
}
```

### 4. Controller의 매개변수에는 `@ParameterObject`을 이용해서 Swagger에서 정상적으로 모든 필드가 보여질 수 있도록 해주세요.

<img width="631" height="399" alt="image" src="https://github.com/user-attachments/assets/91997be6-8590-47f4-9ec1-0a4b5ca95fdd" />

_위 사진과 같은 경우를 방지합니다._

### 5. 한 패키지 안에 파일이 과도하게 많아지는 경우 최하위 단계에 한하여 패키지 분리를 허용합니다.

_e.g._ 
- `community.application.port.in.post.*` & `community.application.port.in.comment.*` (O)
- `community.application.port.post.*` & `community.application.port.comment.*` (X)

### 6. 변수명은 그 의미를 명확하게 전달할 수 있도록 작명하여야 합니다.

특히 `member`나 `challenger` 관련 변수는 반드시 둘 중 어떤걸 의미하는지 변수명에 명시해주세요.
_e.g._ `authorId` (X) `authorMemberId` (O) 

### 7. Controller에서는 Response DTO 객체를 반환하여야 합니다. 

- Primitive Type여서는 안되며, `ApiResponse`로 래핑하지 않습니다.
- 공통 응답 형식 처리를 위해서 `ApiResponse`를 래핑하는 역할은 `com.umc.product.global.response.GlobalResponseWrapper`가 담당합니다.
  - 단, `String`을 응답할 경우 래핑되지 않으므로 유의해주세요. (규칙을 지켜서, Response DTO 객체를 반환한다면 걱정할 이유는 없겠죠?)

### 8. Hexagonal Architecture 구조를 반드시 준수해주세요.

Controller, UseCase, Domain 단의 DTO를 분리해주세요.

- Controller: `*Response` `*Request`
- UseCase: `*Info`
- Domain: `*`

### 9. 정적 팩토리 메소드를 적극적으로 사용해주세요.

`create`, `from`, `of` 등 정적 팩토리 메소드를 적극적으로 활용해주세요.  
상황 별로 사용해야 하는 정적 팩토리 메소드 명명 규칙은 아래와 같습니다.  

| 메소드명 | 설명 | 예시 |
|---|---|---|
| `of` | 여러 매개변수를 받아 인스턴스 반환 | `LocalDate.of(2026, 3, 8)` |
| `from` | 단일 매개변수를 받아 인스턴스 반환 | `Instant.from(temporal)` |
| `valueOf` | `of`와 동일, 더 자세한 버전 | `BigInteger.valueOf(100)` |
| `instance` / `getInstance` | 싱글톤 등 동일 인스턴스 반환 | `Calendar.getInstance()` |
| `create` / `newInstance` | 매번 새 인스턴스 반환 보장 | `Array.newInstance(type, len)` |
| `get{Type}` | 다른 타입의 인스턴스 반환 | `Files.getFileStore(path)` |
| `new{Type}` | 다른 타입의 새 인스턴스 반환 | `Files.newBufferedReader(path)` |
| `{type}` | `get{Type}`, `new{Type}` 축약형 | `Collections.list(enum)` |


### 10. 도메인 내에서 의도적으로 예외를 호출할 때는 반드시 `BusinessExcpetion`을 extend 한 `*DomainException`을 생성해서 사용해주세요.

`v1.3.0` 이후에 `abstract class`로 변경하여, Code-Level에서 강제할 예정입니다.

 