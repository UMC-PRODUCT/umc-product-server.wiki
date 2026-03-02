1. QueryDSL 사용 시 QClass는 Static Import를 활용해주세요.

```java
QNotice notice = QNotice.notice; // (X)

import static com.umc.product.notice.domain.QNotice.notice; // (O)
```

2. DTO에는 `@Builder`를 반드시 붙여주세요. `new` 생성자는 필드 순서에 영향을 받아서 추후 코드 변경에 제약사항이 발생합니다.

