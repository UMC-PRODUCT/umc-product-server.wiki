---
createdAt: 2026-03-24T08:25
updatedAt: 2026-04-20T17:30
---
> 2026.03.24 중앙대학교 하늘/박경운 최초 작성
>
> 2026.04.20 중앙대학교 하늘/박경운 UseCase 관련 컨벤션 업데이트


## 코드 스타일

### 함수의 매개변수가 2개 이상이고, 길어지는 경우 줄바꿈을 통해서 구분해주세요.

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

### 한 패키지 안에 파일이 과도하게 많아지는 경우 최하위 단계에 한하여 패키지 분리를 허용합니다.

_e.g._ 
- `community.application.port.in.post.*` & `community.application.port.in.comment.*` (O)
- `community.application.port.post.*` & `community.application.port.comment.*` (X)

### 변수명은 그 의미를 명확하게 전달할 수 있도록 작명하여야 합니다.

특히 `member`나 `challenger` 관련 변수는 반드시 둘 중 어떤걸 의미하는지 변수명에 명시해주세요.
_e.g._ `authorId` (X) `authorMemberId` (O) 

### Controller에서는 Response DTO 객체를 반환하여야 합니다. 

- Primitive Type여서는 안되며, `ApiResponse`로 래핑하지 않습니다.
- 공통 응답 형식 처리를 위해서 `ApiResponse`를 래핑하는 역할은 `com.umc.product.global.response.GlobalResponseWrapper`가 담당합니다.
  - 단, `String`을 응답할 경우 래핑되지 않으므로 유의해주세요. (규칙을 지켜서, Response DTO 객체를 반환한다면 걱정할 이유는 없겠죠?)

### Hexagonal Architecture 구조를 반드시 준수해주세요.

Controller, UseCase, Domain 단의 DTO를 분리해주세요.

- Controller: `*Response` `*Request`
- UseCase: `*Info`
- Domain: `*`

### 정적 팩토리 메소드를 적극적으로 사용해주세요.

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


### 도메인 내에서 의도적으로 예외를 호출할 때는 반드시 `BusinessExcpetion`을 extend 한 `*DomainException`을 생성해서 사용해주세요.

~~`v1.3.0` 이후에 `abstract class`로 변경하여, Code-Level에서 강제할 예정입니다.~~ 

**적용되었습니다.**

### UseCase에서 적절한 메소드명을 사용해주세요.

아래 표와 같이, `findBy`와 `getBy`를 적절히 구분하여 제작해 `null` 처리를 타 도메인에서 유연하게 할 수 있도록 해주세요.

List 형태에서도 `find`와 `get`은 동일하게 구분됩니다. Fail-tolerance가 있는건 `find`, 

> *e.g.* 탈퇴한 사용자에 대한 정보를 조회하는 경우, `getBy`를 사용하게 되면 `try-catch` 없이는 무조건 터지므로 `findBy`를 사용하여 사용하는 입장에서 `Optional`을 이용하여 요구사항에 맞게 구현할 수 있도록 합니다.

| 반환            | Prefix         | 예시                          | 비고                                                                                              |
| ------------- | -------------- | --------------------------- | ----------------------------------------------------------------------------------------------- |
| `Optional<T>` | `find(By)`     | `findByEmail(String email)` | 없어도 정상적인 서비스가 가능해야 하는 경우 (e.g. 게시글 조회 시 작성자가 탈퇴한 경우) 사용. <br><br>사용하는 곳에서 Exception을 던지시면 안됩니다. |
| `T`           | `get(By)`      | `getById(Long id)`          | 반드시 조회되는 값이 있어야 하는 경우 사용. <br><br>(e.g. 친구 추가 등)                                                |
| `List<T>`     | `list(By)`     | `list(List<Long> ids)`      | 매개변수에 주어진 값에 따라 조회되는 값이 없어도 정상적으로 제공되어야 함 <br><br>(e.g. 1,2,3 조회했는데 아묻도 없는 경우 빈 배열 반환)          |
| `List<T>`     | `batchGet(By)` | `batchGet(List<Long> ids)`  | 매개변수에 주어진 값에 따른 반환값이 모두 존재해야 함. Batch Get.                                                      |
| `List<T>`     | `search(By)`   | `search(String name)`       | `list`에서 검색 조건이 복잡해지는 경우 사용                                                                     |

## Entity 작성 규칙

### BaseEntity를 extend 하시고, `@Table` 어노테이션에 `name` 필드를 반드시 명시하되, 단수형을 사용해주세요.

추후 Entity 명칭이 변경되더라도 DB에 영향이 가지 않도록 `name` 필드를 사용해주세요. 또한, 테이블명은 단수형으로 통일합니다.

```java
@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Table(name = "challenger")
public class Challenger extends BaseEntity {
```

### Flyway 파일을 잘 작성해주세요.

`src/main/resources/db/migration`에 위치한 Flyway Migration 파일을 잘 작성해주세요.
Versioning 규칙은 `VYYYY.MM.DD.HH.SS__some_reason.sql` 입니다.

### `@NoArgsConstructor(access = AccessLevel.PROTECTED)`를 반드시 사용해주세요.

```java
// ✅ Good
@NoArgsConstructor(access = AccessLevel.PROTECTED)

// ❌ Bad
@NoArgsConstructor
```

### Entity Class Level `@Builder`는 사용하지 마세요.

```java
// ✅ Good: 생성자에서 초기 상태를 강제할 수 있음
@Builder
private Challenger(Long memberId, ChallengerPart part, Long gisuId) {
    this.memberId = memberId;
    this.part = part;
    this.gisuId = gisuId;
    this.status = ChallengerStatus.ACTIVE; // 초기 상태 강제
}

// ❌ Bad: 클래스 레벨 @Builder는 status를 누락할 위험
@Builder
@Entity
public class Challenger { ... }
```

생성 경로나 필드 개수 등에 따라서 정적 팩토리 메소드나 `private` 생성자에 `@Builder` 패턴을 적용하는 식으로 유동적이되, 확장성 있도록 사용해주세요.

Class Level `@Builder`는 절대 사용하지 말아주세요. (추후 필드 누락 등 잠재적인 문제가 많이 발생)

### 다른 도메인 Entity는 ID로만 참조해주세요.

Hexagonal Architecture에 따라서 같은 도메인에 속하지 않은 엔티티 간에는 `@ManyToOne` 등의 JPA 어노테이션 등을 사용해서 결합하면 안됩니다.

```java
// ✅ Good
@Column(nullable = false, name = "member_id")
private Long memberId;

// ❌ Bad
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = "member_id")
private Member member;
```

### 컬렉션 필드는 선언 시 초기화해주세요.

NPE 방지를 위해 `new ArrayList<>()`로 초기화해주세요.

```java
// ✅ Good
@OneToMany(mappedBy = "challenger", fetch = FetchType.LAZY,
           cascade = CascadeType.ALL, orphanRemoval = true)
private List<ChallengerPoint> challengerPoints = new ArrayList<>();

// ❌ Bad
private List<ChallengerPoint> challengerPoints;
```

### 상태 변경은 반드시 도메인 메서드를 통해 수행해주세요.

검증(validate) → 상태 변경 순서를 지킵니다. `@Setter`는 절대 사용하지 않습니다.

```java
public void changePart(ChallengerPart newPart) {
    validateChallengerStatus(); // 1. 검증
    this.part = newPart;         // 2. 변경
}

private void validateChallengerStatus() {
    if (this.status != ChallengerStatus.ACTIVE) {
        throw new ChallengerDomainException(ChallengerErrorCode.CHALLENGER_NOT_ACTIVE);
    }
}
```

### Enum은 반드시 `EnumType.STRING`으로 매핑해주세요.

`ORDINAL`을 사용하게 될 경우, `enum` 값의 순서가 변경되면 데이터 정합성이 깨집니다.

```java
// ✅ Good
@Enumerated(EnumType.STRING)
@Column(nullable = false)
private ChallengerStatus status;

// ❌ Bad
@Enumerated(EnumType.ORDINAL)
private ChallengerStatus status;
```

## Service 작성 규칙

### Command / Query 서비스 분리

```java
// Command: 상태 변경 담당, @Transactional
@Service
@RequiredArgsConstructor
@Transactional
public class ChallengerCommandService implements ManageChallengerUseCase { ... }

// Query: 조회 담당, @Transactional(readOnly = true)
@Service
@RequiredArgsConstructor
@Transactional(readOnly = true)
public class ChallengerQueryService implements GetChallengerUseCase { ... }
```

### 다른 도메인 접근 시 반드시 UseCase를 사용해주세요.

타 도메인에서 `Port`를 이용해서 접근하게 되면 타 도메인에 직접 의존하게 되어 아키텍쳐 위반에 해당하며, 에러의 책임 등 문제가 발생합니다.

```java
// ✅ Good: UseCase를 통한 접근
private final GetMemberUseCase getMemberUseCase;
private final GetGisuUseCase getGisuUseCase;

// ❌ Bad: 다른 도메인의 Port/Repository 직접 주입
private final LoadMemberPort loadMemberPort;
private final MemberJpaRepository memberJpaRepository;
```

### 자기 도메인 접근 시에는 Port를 사용해주세요.

동일한 도메인 내에서 `UseCase`를 이용할 경우 추후 순환의존성 문제가 발생할 수 있어 반드시 `Port`를 활용해서 접근해주세요.

```java
// ✅ Good: 자기 도메인의 Port
private final LoadChallengerPort loadChallengerPort;
private final SaveChallengerPort saveChallengerPort;
```

## Controller 작성 규칙

### Command / Query Controller 를 분리해서 작성해주세요.

```java
@RestController
@RequestMapping("/api/v1/challenger")
@RequiredArgsConstructor
@Tag(name = "Challenger | 챌린저 Command")
public class ChallengerCommandController { ... }

@RestController
@RequestMapping("/api/v1/challenger")
@RequiredArgsConstructor
@Tag(name = "Challenger | 챌린저 Query")
public class ChallengerQueryController { ... }
```

### Response는 반드시 DTO 객체를 생성해서 사용해주세요.

공통 응답 형식인 `ApiResponse` DTO로 래핑하는 과정은 `GlobalResponseWrapper`가 담당합니다. 

단, `String`과 같은 Primitive type를 직접 반환하는 경우 문제가 발생할 수 있으므로 반드시 DTO 객체를 생성해서 사용해주세요.

```java
// ✅ Good: Response DTO 반환
@GetMapping("/{challengerId}")
ChallengerInfoResponse getChallenger(@PathVariable Long challengerId) {
    return assembler.fromChallengerId(challengerId);
}

// ❌ Bad: Primitive 반환
@GetMapping("/{challengerId}")
Long getChallengerId(@PathVariable Long challengerId) { ... }

// ❌ Bad: 직접 ApiResponse 래핑
@GetMapping("/{challengerId}")
ApiResponse<ChallengerInfoResponse> getChallenger(@PathVariable Long challengerId) { ... }
```

### `@Operation`은 모든 엔드포인트에 필수적으로 붙여주세요.

`summary` 및 `description`은 클라이언트 개발자들에게 필수적으로 필요한 정보입니다. 별도의 API 문서를 제공하지 않고 있는 만큼 Swagger에 해당 API를 써야 하는 상황 및 예외 등을 모두 정리해주셔야 합니다.

```java
@Operation(summary = "챌린저 생성", description = "새 챌린저를 등록합니다")
@PostMapping
ChallengerInfoResponse createChallenger(...) { ... }
```

### Controller의 매개변수에는 `@ParameterObject`을 이용해서 Swagger에서 정상적으로 모든 필드가 보여질 수 있도록 해주세요.

<img width="631" height="399" alt="image" src="https://github.com/user-attachments/assets/91997be6-8590-47f4-9ec1-0a4b5ca95fdd" />

*위 사진과 같은 경우를 방지합니다.*

### `@Public` 및 `@CheckAccess` 어노테이션을 적절히 사용해주세요.

공개 API가 아닌 이상 `@Public` API는 필수이며, 인증 여부와 더불어 별도의 권한 검증이 추가로 필요하다면 `@CheckAccess` 어노테이션을 통해 `ResourcePermissionEvaluator`의 검증을 받도록 해주세요.

```java
// 인증 불필요: @Public
@Public
@GetMapping("/health")
HealthResponse health() { ... }

// 인증된 사용자 정보 주입: @CurrentMember
@GetMapping("/me")
MemberInfoResponse getMyInfo(@CurrentMember MemberPrincipal principal) { ... }

// 권한 검사: @CheckAccess
@CheckAccess(
    resourceType = ResourceType.CHALLENGER,
    resourceId = "#challengerId",
    permission = PermissionType.EDIT
)
@PatchMapping("/{challengerId}/part")
ChallengerInfoResponse editPart(
    @PathVariable Long challengerId,
    @RequestBody EditChallengerPartRequest request
) { ... }
```

## DTO 작성 규칙

### 모든 DTO는 `record`로 작성하고, Response/Info에는 `@Builder` 어노테이션을 필수로 붙여주세요.

정적 팩토리 메소드 사용과 더불어, 내부에서 객체를 생성할 때 `new`를 통해서 직접 생성하는 것이 아닌, `@Builder` 어노테이션을 통해서 추후 필드가 추가되거나, 순서가 변경되더라도 테스트 코드 등에 불필요한 영향을 주지 않도록 해주세요.

```java
// Request DTO: record + validation
@Schema(description = "챌린저 생성 요청")
public record CreateChallengerInfoRequest(
    @Schema(description = "회원 ID")
    @NotNull(message = "회원 ID는 필수입니다")
    Long memberId,

    @Schema(description = "파트")
    @NotNull(message = "파트는 필수입니다")
    ChallengerPart part
) {
    public CreateChallengerCommand toCommand() {
        return new CreateChallengerCommand(memberId, part);
    }
}

// Command DTO: record + @Builder
@Builder
public record CreateChallengerCommand(
    Long memberId,
    ChallengerPart part
) {
    public Challenger toEntity(Long gisuId) {
        return Challenger.builder()
            .memberId(memberId)
            .part(part)
            .gisuId(gisuId)
            .build();
    }
}

// Response DTO: record + @Builder + from()
@Builder
public record ChallengerInfoResponse(
    Long challengerId,
    Long memberId,
    ChallengerPart part,
    ChallengerStatus status
) {
    public static ChallengerInfoResponse from(ChallengerInfo info) {
        return ChallengerInfoResponse.builder()
            .challengerId(info.challengerId())
            .memberId(info.memberId())
            .part(info.part())
            .status(info.challengerStatus())
            .build();
    }
}
```

## 정적 팩토리 메소드를 적극적으로 사용해주세요.

잘 정의된 정적 팩토리 메소드는 추후 필드 추가 및 수정 시에 작업 공수를 획기적으로 줄여줍니다.

아래와 같은 기준에 따라서 명명하시어 적극적으로 활용해주세요.

### 한눈에 보는 결정 트리

`to{Target}`과 같은 메소드명은 상위에서 하위 DTO로의 변환일때 사용하며, `of`, `from` 등은 하위에서 상위로의 변환에 사용합니다.

```
객체를 만들어야 할 때
│
├─ "새 엔티티가 탄생하는가?" ──────────── Yes → create()
│   └─ "생성 시나리오가 여러 개인가?" ── Yes → create{Variant}()
│
├─ "원본 객체를 다른 타입으로 변환하는가?" ─ Yes → from()
│   └─ "원본이 단일 파라미터인가?" ────── Yes → from()
│   └─ "원본 + 부가정보가 필요한가?" ──── Yes → from() (매개변수 추가)
│
├─ "독립적인 값들을 조합하는가?" ────────── Yes → of()
│   └─ "조합 방식이 여러 가지인가?" ───── Yes → of{Variant}()
│
└─ "레이어를 넘어가는 변환인가?" ────────── Yes → to{Target}() (인스턴스 메서드)
```

### 레이어별 주로 사용하는 패턴

|레이어|주로 사용|예시|
|---|---|---|
|**Entity**|`create`, `create{Variant}`|`Notice.create(...)`, `Recruitment.createDraft(...)`|
|**Value Object**|`of`, `from`|`AttendanceWindow.of(...)`, `GisuPeriod.of(...)`|
|**Info DTO**|`from`, `of`|`ChallengerInfo.from(entity)`, `AvailableAttendanceInfo.of(schedule, sheet)`|
|**Response DTO**|`from`|`ChallengerRoleResponse.from(info, gisuInfo)`|
|**Command DTO**|`from` (Request에서), `toEntity()` (Entity로)|`CreateChallengerRoleCommand.from(request)`|
|**Request DTO**|`toCommand()` (인스턴스 메서드)|`request.toCommand()`|
|**Enum**|`from`, `fromCode`|`OAuthProvider.from("google")`|

### 정적 팩토리 메소드 명명법 중 `from` vs `of` 판단 기준

|구분|`from`|`of`|
|---|---|---|
|**의미**|변환 (A **→** B)|조합 (a **+** b **+** c **→** X)|
|**핵심 파라미터**|원본 객체가 1개 존재|동등한 값 여러 개|
|**대표 사용처**|`Info.from(entity)`|`AttendanceWindow.of(base, before, after, threshold)`|
|**주의**|부가 파라미터가 추가되어도 원본이 핵심이면 `from`|어떤 파라미터가 "원본"인지 구분 안 되면 `of`|

## Assembler(Mapper) 패턴을 사용을 고려해주세요.

여러 도메인의 데이터를 조합하여 `Response`를 만들어야 할 때, `Controller`에 비즈니스 로직이 침투하는 것을 방지하기 위해 `Assembler`를 사용할 수 있습니다.

개발자의 판단에 따라서 QueryDSL의 `Projection`등을 사용하여 Query단에서 처리를 하여도 됩니다.

```java
@Component
@RequiredArgsConstructor
public class ChallengerResponseAssembler {

    private final GetChallengerUseCase getChallengerUseCase;
    private final GetMemberUseCase getMemberUseCase;
    private final GetGisuUseCase getGisuUseCase;

    public ChallengerInfoResponse fromChallengerId(Long challengerId) {
        ChallengerInfo info = getChallengerUseCase.getChallengerPublicInfo(challengerId);
        MemberInfo memberInfo = getMemberUseCase.getMemberInfoById(info.memberId());
        GisuInfo gisuInfo = getGisuUseCase.getById(info.gisuId());
        return ChallengerInfoResponse.from(info, memberInfo, gisuInfo);
    }
}
```

## Port 작성 규칙

### Load Port 반환 타입 규칙

| 상황          | 반환 타입            | Prefix                       | 예시                                             |
| ----------- | ---------------- | ---------------------------- | ---------------------------------------------- |
| 있을 수도 없을 수도 | `Optional<T>`    | `find`                       | `findById(Long id)`                            |
| 반드시 있어야     | `T` (내부에서 throw) | `get`                        | `getById(Long id)`                             |
| 존재 여부 확인    | `boolean`        | `exists`                     | `existsByMemberIdAndGisuId(...)`               |
| 목록 조회       | `List<T>`        | `list`, `search`, `batchGet` | `batchGetByMemberId(...)` prefix 구분은 별도의 문서 참고 |
| 집계          | `Map<K, V>`      | `count`                      | `countByPart(query)`                           |

### Save Port 메서드 규칙

`save`, `saveAll`, `delete`를 사용 여부와 관계없이 함께 생성해주세요.

```java
public interface SaveChallengerPort {
    Challenger save(Challenger challenger);
    List<Challenger> saveAll(List<Challenger> challengers);
    void delete(Challenger challenger);
}
```

## Persistence Adapter 작성 규칙

### 하나의 Adapter가 여러 Port를 구현하여도 됩니다.

코드의 양이 적을 때는 효율성을 위하여 `Port`마다 별도로 `PersistenceAdapter`를 구현하는 것이 아닌, 여러 `Port`를 `implement`하도록 구현하여도 됩니다.

다만, 복잡한 Query가 많아지고 파일이 비대해지면 목적별로 `Adapter` 파일을 분리하여야 합니다.

```java
@Component
@RequiredArgsConstructor
public class ChallengerPersistenceAdapter
    implements LoadChallengerPort, SaveChallengerPort, SearchChallengerPort {

    private final ChallengerJpaRepository jpaRepository;       // 단순 CRUD
    private final ChallengerQueryRepository queryRepository;   // QueryDSL

    @Override
    public Optional<Challenger> findById(Long id) {
        return jpaRepository.findById(id);  // 단순 조회는 JPA에 위임
    }

    @Override
    public Page<Challenger> search(SearchChallengerQuery query, Pageable pageable) {
        return queryRepository.pagingSearch(query, pageable);  // 복잡 조회는 QueryRepository에 위임
    }
}
```

### QueryRepository에서 QueryDSL 사용 시 QClass는 static import을 사용해주세요.

```java
// ✅ Good
import static com.umc.product.challenger.domain.QChallenger.challenger;
import static com.umc.product.member.domain.QMember.member;

// ❌ Bad
QChallenger challenger = QChallenger.challenger;
```

### BooleanBuilder로 동적 조건을 조합하는 것을 고려해주세요.

```java
private BooleanBuilder buildBaseCondition(SearchChallengerQuery query) {
    BooleanBuilder builder = new BooleanBuilder();

    if (query.gisuId() != null) {
        builder.and(challenger.gisuId.eq(query.gisuId()));
    }
    if (query.part() != null) {
        builder.and(challenger.part.eq(query.part()));
    }
    if (query.statuses() != null && !query.statuses().isEmpty()) {
        builder.and(challenger.status.in(query.statuses()));
    }

    return builder;
}
```

### JpaRepository와 QueryRepository를 분리해주세요.

JPA 사용, 특히 JPQL 사용은 극히 단순한 쿼리인 경우에만 사용해주세요. QueryDSL을 기본적으로 사용해주셔야 하며, `PersistenceAdapter`에서 DI를 통해 사용할 수 있도록  `{Entity}JpaRepository`와 `{Entity}QueryRepository` 파일을 구분해서 작성해주세요.

## 예외 처리 규칙

### 도메인별 `DomainException` + `ErrorCode` 를 필수적으로 사용해주세요.

```java
// 1. ErrorCode enum: BaseCode 구현
@Getter
@AllArgsConstructor
public enum ChallengerErrorCode implements BaseCode {
    CHALLENGER_NOT_FOUND(HttpStatus.NOT_FOUND, "CHALLENGER-0001", "챌린저를 찾을 수 없습니다."),
    CHALLENGER_NOT_ACTIVE(HttpStatus.BAD_REQUEST, "CHALLENGER-0005", "활동 중인 챌린저가 아닙니다.");

    private final HttpStatus httpStatus;
    private final String code;
    private final String message;
}

// 2. DomainException: BusinessException 상속
public class ChallengerDomainException extends BusinessException {
    public ChallengerDomainException(ChallengerErrorCode errorCode) {
        super(Domain.CHALLENGER, errorCode);
    }
}

// 3. 사용: 반드시 DomainException으로 throw
throw new ChallengerDomainException(ChallengerErrorCode.CHALLENGER_NOT_FOUND);
```

### ErrorCode 네이밍 규칙

- `enum` 값: 개발자만 보는 값이므로, 적절히 어떠한 상황에서 발생하는 오류인지 알 수 있도록 해주세요.
- 코드 형식: `{PREFIX}-{4자리 숫자}`을 사용합니다. 
	- `PREFIX`는 반드시 도메인명은 아니여도 됩니다.
		- *e.g.* `notification` 도메인의 `EMAIL-0001`, `FCM-0002` 등
	- *e.g.* `CHALLENGER-0001`, `MEMBER-0006`
- 순번은 도메인 내에서 순차 증가하며, 더 이상 사용하지 않는 에러코드의 경우 삭제 후 결번 처리해주세요.

