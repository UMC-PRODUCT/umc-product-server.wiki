1. QueryDSL 사용 시 QClass는 Static Import를 활용해주세요.

```java
QNotice notice = QNotice.notice; // (X)

import static com.umc.product.notice.domain.QNotice.notice; // (O)
```

2. DTO에는 `@Builder`를 반드시 붙여주세요. `new` 생성자는 필드 순서에 영향을 받아서 추후 코드 변경에 제약사항이 발생합니다.

3. 함수의 매개변수가 2개 이상이고, 길어지는 경우 줄바꿈을 통해서 구분해주세요.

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

