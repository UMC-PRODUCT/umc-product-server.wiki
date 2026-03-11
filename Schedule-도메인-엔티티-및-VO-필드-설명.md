# Schedule 도메인 엔티티 및 VO 필드 설명 문서

---

## 엔티티 (Entity)

### 1. Schedule (일정)

일정 정보를 관리하는 핵심 엔티티입니다.

| 필드명 | 타입 | 설명 |
|--------|------|------|
| `id` | `Long` | PK, 자동 생성 |
| `name` | `String` | 일정 이름 (필수) |
| `description` | `String` | 일정 설명 (TEXT) |
| `tags` | `Set<ScheduleTag>` | 일정 태그 목록 (최소 1개 필수) |
| `authorChallengerId` | `Long` | 일정 작성자 챌린저 ID |
| `startsAt` | `Instant` | 일정 시작 시간 |
| `endsAt` | `Instant` | 일정 종료 시간 (startsAt보다 이후여야 함) |
| `isAllDay` | `boolean` | 종일 일정 여부 (true 시 00:00~23:59로 자동 조정) |
| `locationName` | `String` | 장소 이름 (선택) |
| `location` | `Point` | 장소 좌표 (PostGIS geometry, SRID 4326) |
| `studyGroupId` | `Long` | 연결된 스터디 그룹 ID (선택) |

---

### 2. AttendanceSheet (출석부)

하나의 Schedule에 1:1로 연결되는 출석부입니다. 출석 가능 시간대와 승인 정책을 관리합니다.

| 필드명 | 타입 | 설명 |
|--------|------|------|
| `id` | `Long` | PK, 자동 생성 |
| `scheduleId` | `Long` | 연결된 일정 ID (필수) |
| `gisuId` | `Long` | 기수 ID (필수), 어느 기수 때 일정인지 |
| `window` | `AttendanceWindow` | 출석 가능 시간대 (Embedded VO) |
| `requiresApproval` | `boolean` | 승인 필요 여부<br>- `true`: 체크인 시 PENDING 상태로 생성, 관리자 승인 필요<br>- `false`: 체크인 시 바로 PRESENT/LATE로 확정 |
| `active` | `boolean` | 출석부 활성화 상태 (삭제 대신 비활성화하여 기록 보존) |

---

### 3. AttendanceRecord (출석 기록)

개별 챌린저의 출석 상태를 관리하는 엔티티입니다. 상태 변경은 도메인 메서드를 통해서만 이루어집니다.

| 필드명 | 타입 | 설명 |
|--------|------|------|
| `id` | `Long` | PK, 자동 생성 |
| `attendanceSheetId` | `Long` | 소속 출석부 ID (필수) |
| `memberId` | `Long` | 멤버 ID (필수) |
| `status` | `AttendanceStatus` | 출석 상태 (Enum) |
| `checkedAt` | `Instant` | 출석 체크 시간 (체크인 완료 시 기록) |
| `memo` | `String` | 메모 (인정결석 사유 등, 최대 500자) |
| `confirmedBy` | `Long` | 승인/반려 처리한 관리자 ID |
| `confirmedAt` | `Instant` | 승인/반려 처리 시간 |
| `latitude` | `Double` | 체크인 위치 위도 |
| `longitude` | `Double` | 체크인 위치 경도 |
| `locationVerified` | `boolean` | 위치 인증 성공 여부 |

**상태 전이 흐름:**
```
PENDING ──(checkIn)──→ PRESENT / LATE / PRESENT_PENDING / LATE_PENDING
*_PENDING ──(approve)──→ PRESENT / LATE / EXCUSED
*_PENDING ──(reject)──→ ABSENT
ABSENT / LATE ──(requestExcuse)──→ EXCUSED_PENDING
```

---

## Value Object (VO)

### 1. AttendanceWindow (출석 가능 시간대)

출석 판정의 핵심 로직을 담당하는 VO입니다. `AttendanceSheet`에 `@Embedded`로 포함됩니다.

| 필드명 | 타입 | 설명 |
|--------|------|------|
| `startTime` | `Instant` | 출석 가능 시작 시간 |
| `endTime` | `Instant` | 출석 가능 종료 시간 (startTime 이후여야 함) |
| `lateThresholdMinutes` | `int` | 지각 인정 시간 (분)<br>- 범위: 0 ~ 120분<br>- startTime + lateThresholdMinutes까지 출석 인정<br>- 이후 endTime까지는 지각 처리 |

**출석 판정 기준:**
```
[startTime] ─── 출석 ─── [startTime + lateThreshold] ─── 지각 ─── [endTime] ─── 결석
```

---

### 2. AttendanceStats (출석 통계)

출석 통계를 집계하는 record 타입 VO입니다.

| 필드명 | 타입 | 설명 |
|--------|------|------|
| `totalCount` | `int` | 전체 출석 대상 수 |
| `presentCount` | `int` | 출석 확정 수 |
| `pendingCount` | `int` | 승인 대기 수 |

**메서드:**
- `calculateAttendanceRate()`: 출석률 계산 (소수점 첫째 자리 반올림)
  - 공식: `(presentCount / totalCount) * 100`

---

## Enum 참고

### AttendanceStatus (출석 상태)

| 값 | 설명 | 승인 대기 여부 |
|----|------|---------------|
| `PENDING` | 출석 체크 전 초기 상태 | ❌ |
| `PRESENT` | 출석 확정 | ❌ |
| `PRESENT_PENDING` | 출석 체크 완료, 관리자 승인 대기 중 | ✅ |
| `LATE` | 지각 확정 | ❌ |
| `LATE_PENDING` | 지각 체크 완료, 관리자 승인 대기 중 | ✅ |
| `ABSENT` | 결석 확정 | ❌ |
| `EXCUSED` | 인정결석 확정 | ❌ |
| `EXCUSED_PENDING` | 인정결석 신청, 관리자 승인 대기 중 | ✅ |

### ScheduleTag (일정 태그)

| 값 | 설명 |
|----|------|
| `LEADERSHIP` | 리더십 |
| `STUDY` | 스터디 |
| `DUES` | 회비 |
| `MEETING` | 회의 |
| `NETWORKING` | 네트워킹 |
| `HACKATHON` | 해커톤 |
| `PROJECT` | 프로젝트 |
| `PRESENTATION` | 발표 |
| `WORKSHOP` | 워크숍 |
| `RETROSPECTIVE` | 회고 |
| `AFTER_PARTY` | 뒤풀이 |
| `ORIENTATION` | 오리엔테이션 |
| `GENERAL` | 일반 |
