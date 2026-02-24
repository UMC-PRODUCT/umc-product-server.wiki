# Flyway 마이그레이션 파일 작성 가이드

> 최초 작성자: 26.02.24 중앙대학교 하늘/박경운

> 본 프로젝트는 JPA의 `ddl-auto` 기능이 아닌 Flyway를 이용하여 데이터베이스 변경사항을 관리합니다.  
> 이에 따라 마이그레이션 파일 작성에 관한 컨벤션을 작성하여 공유합니다.

## 파일 네이밍 규칙

```
{접두사}{버전}__{설명}.sql
```

### 접두사 종류

| 접두사 | 용도 | 특징 |
|--------|------|------|
| `V` | 버전 마이그레이션 (일반적) | 순서대로 한 번만 실행 |
| `U` | 실행 취소 (Undo) | Flyway Teams 이상 유료 기능 |
| `R` | 반복 실행 | 체크섬 변경 시마다 재실행 (뷰, 함수 등) |

### 버전 작성 방법

```
V202602241300__   날짜 형식
```

YYYYMMDDHHMM 의 형식으로 작성하며, 데이터베이스에 변경사항이 있을 때는 반드시 팀 내에 공지하고 나서 적용하여야 합니다.
**작업하고 공유하는 것이 아닌, 작업하기 전에 공유하는겁니다!**

### 설명 작성 규칙

- 단어 구분은 **언더스코어(`_`)** 사용 (스페이스 불가)
- 소문자 + 스네이크케이스 권장
- **동사 + 명사** 형태로 작성

```
V202602241100__create_users_table.sql          ✅
V202602251300__add_phone_to_users.sql          ✅
V202602260900__create_schedules_table.sql      ✅
V202602272100__drop_legacy_columns.sql         ✅
V202602281700__add_index_on_user_email.sql     ✅

V202602241100__AddPhone.sql                    ❌ (파스칼케이스)
V202602241100__add phone to users.sql          ❌ (스페이스)
V202602241100__fix.sql                         ❌ (설명 불충분)
```

---

## 파일 위치
```
src/
└── main/
    └── resources/
        └── db/
            └── migration/
                ├── V1__create_users_table.sql
                ├── V2__create_schedules_table.sql
                └── V3__add_phone_to_users.sql
```

---

## 엔티티 변경 시 마이그레이션 작성 가이드

> JPA의 `ddl-auto`는 반드시 `validate` 또는 `none`으로 설정합니다.
> Flyway가 스키마를 관리하므로 JPA가 자동으로 DDL을 실행하면 충돌이 발생합니다.

### 컬럼 추가

**Before**
```java
@Entity
public class User {
    private String email;
}
```

**After**
```java
@Entity
public class User {
    private String email;
    private String phone;  // 추가
}
```

**마이그레이션 파일: `V3__add_phone_to_users.sql`**
```sql
ALTER TABLE users ADD COLUMN phone VARCHAR(20);

-- NOT NULL 컬럼 추가 시 기본값 필요
ALTER TABLE users ADD COLUMN phone VARCHAR(20) NOT NULL DEFAULT '';
```

---

### 컬럼 삭제

**마이그레이션 파일: `V4__drop_phone_from_users.sql`**
```sql
ALTER TABLE users DROP COLUMN phone;
```

---

### 컬럼 타입/이름 변경

**마이그레이션 파일: `V5__rename_phone_to_phone_number.sql`**
```sql
-- 이름 변경
ALTER TABLE users RENAME COLUMN phone TO phone_number;

-- 타입 변경
ALTER TABLE users ALTER COLUMN age TYPE BIGINT;
```

---

### 테이블 추가

**마이그레이션 파일: `V6__create_schedules_table.sql`**
```sql
CREATE TABLE schedules (
    id          BIGSERIAL       PRIMARY KEY,
    user_id     BIGINT          NOT NULL,
    title       VARCHAR(255)    NOT NULL,
    start_at    TIMESTAMPTZ     NOT NULL,
    end_at      TIMESTAMPTZ     NOT NULL,
    created_at  TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at  TIMESTAMPTZ     NOT NULL DEFAULT NOW(),

    CONSTRAINT fk_schedules_user FOREIGN KEY (user_id) REFERENCES users (id)
);
```

---

### 인덱스 추가

**마이그레이션 파일: `V7__add_index_on_schedules_user_id.sql`**
```sql
CREATE INDEX idx_schedules_user_id ON schedules (user_id);

-- 유니크 인덱스
CREATE UNIQUE INDEX idx_users_email ON users (email);
```

---

## 절대 하지 말아야 할 것

| ❌ 금지 | 이유 |
|--------|------|
| 적용된 `V` 파일 수정 | 체크섬 불일치로 앱 구동 실패 |
| 버전 번호 재사용 | 마이그레이션 순서 오염 |
| `V` 파일에 데이터 조작 포함 | 롤백 불가, 사이드이펙트 위험 |

수정이 필요하다면 **새로운 버전 파일**을 만드세요.
```sql
-- ❌ V3 파일을 직접 수정
-- ✅ V8__fix_phone_column_length.sql 신규 생성
ALTER TABLE users ALTER COLUMN phone TYPE VARCHAR(50);
```

---

## 체크리스트

엔티티 변경 후 아래를 확인하세요.

- [ ] 마이그레이션 파일 생성 (`V{버전}__{설명}.sql`)
- [ ] 로컬 DB에서 마이그레이션 정상 적용 확인
- [ ] JPA `ddl-auto`가 `validate`인 경우 엔티티와 스키마 일치 확인
- [ ] PR에 마이그레이션 파일 포함 여부 확인