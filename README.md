# IT 강사용 교육 관리 플랫폼

IT 강사가 교육과정 운영에 필요한 학생 성적 평가와 과제 관리를 하나의 웹 애플리케이션에서 수행할 수 있는 플랫폼.


## 주요 기능

### 1. 학생 성적 & 평가 관리

- **성적 입력/조회**: 교육과정별 시험, 과제 점수를 입력하고 학생별로 조회
- **성적 추이 차트**: 학생별 점수 변화를 선형 그래프로 시각화
- **평가 항목 설정**: 실기/필기/출석 등 평가 비중을 교육과정별로 커스터마이징
- **미달 학생 알림**: 설정한 기준 점수 미달 학생을 목록으로 자동 표시
- **성적표 내보내기**: CSV 형식으로 성적 데이터 다운로드

### 2. 과제 & 프로젝트 제출 관리

- **과제 출제**: 제목, 설명, 마감일, 첨부파일을 포함한 과제 생성
- **제출 현황 추적**: 학생별 제출/미제출/지연 상태를 한눈에 확인
- **과제 피드백**: 제출된 과제에 점수와 코멘트 작성
- **팀 프로젝트 관리**: 팀 구성, 팀원 배정 및 팀 단위 과제 출제
- **제출물 일괄 다운로드**: 과제별 전체 제출물을 ZIP으로 다운로드

## 페이지 구성

| 페이지 | 경로 | 설명 |
|--------|------|------|
| 대시보드 | `/` | 진행 중인 교육과정, 최근 과제, 미달 학생 요약 |
| 교육과정 목록 | `/courses` | 교육과정 CRUD |
| 교육과정 상세 | `/courses/[id]` | 해당 과정의 학생 목록, 성적, 과제 탭 |
| 학생 상세 | `/students/[id]` | 학생 프로필, 성적 추이, 과제 제출 이력 |
| 과제 목록 | `/assignments` | 전체 과제 목록 및 출제 |
| 과제 상세 | `/assignments/[id]` | 제출 현황, 피드백 작성 |
| 성적 관리 | `/grades` | 교육과정별 성적 일괄 입력/조회 |

## API 엔드포인트

### 교육과정

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/courses` | 교육과정 목록 조회 |
| POST | `/api/courses` | 교육과정 생성 |
| GET | `/api/courses/{id}` | 교육과정 상세 조회 |
| PUT | `/api/courses/{id}` | 교육과정 수정 |
| DELETE | `/api/courses/{id}` | 교육과정 삭제 |

### 학생

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/courses/{id}/students` | 해당 과정 학생 목록 |
| POST | `/api/courses/{id}/students` | 학생 등록 |
| GET | `/api/students/{id}` | 학생 상세 조회 |
| PUT | `/api/students/{id}` | 학생 정보 수정 |
| DELETE | `/api/students/{id}` | 학생 삭제 |

### 성적

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/courses/{id}/grades` | 과정별 성적 조회 |
| POST | `/api/grades` | 성적 입력 |
| PUT | `/api/grades/{id}` | 성적 수정 |
| GET | `/api/students/{id}/grades` | 학생별 성적 조회 |
| GET | `/api/courses/{id}/grades/export` | 성적 CSV 내보내기 |

### 평가 항목

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/courses/{id}/eval-criteria` | 평가 항목 조회 |
| POST | `/api/courses/{id}/eval-criteria` | 평가 항목 생성 |
| PUT | `/api/eval-criteria/{id}` | 평가 항목 수정 |
| DELETE | `/api/eval-criteria/{id}` | 평가 항목 삭제 |

### 과제

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/courses/{id}/assignments` | 과정별 과제 목록 |
| POST | `/api/assignments` | 과제 출제 |
| GET | `/api/assignments/{id}` | 과제 상세 조회 |
| PUT | `/api/assignments/{id}` | 과제 수정 |
| DELETE | `/api/assignments/{id}` | 과제 삭제 |

### 과제 제출

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/assignments/{id}/submissions` | 과제별 제출 목록 |
| POST | `/api/assignments/{id}/submissions` | 과제 제출 |
| PUT | `/api/submissions/{id}` | 제출물 수정 |
| PUT | `/api/submissions/{id}/feedback` | 피드백 작성 |
| GET | `/api/assignments/{id}/submissions/download` | 제출물 일괄 다운로드 |

### 팀 프로젝트

| Method | Endpoint | 설명 |
|--------|----------|------|
| GET | `/api/courses/{id}/teams` | 팀 목록 조회 |
| POST | `/api/courses/{id}/teams` | 팀 생성 |
| PUT | `/api/teams/{id}` | 팀 수정 (팀원 변경) |
| DELETE | `/api/teams/{id}` | 팀 삭제 |

## 데이터 모델

```
Course (교육과정)
├── id, name, description, start_date, end_date, capacity
│
├── Student (학생) - N:1
│   └── id, name, email, phone, course_id
│
├── EvalCriteria (평가 항목) - N:1
│   └── id, name, weight, course_id
│
├── Grade (성적) - student_id + eval_criteria_id
│   └── id, score, student_id, eval_criteria_id, course_id
│
├── Assignment (과제) - N:1
│   └── id, title, description, due_date, file_url, course_id, team_assignment
│
├── Submission (제출) - assignment_id + student_id
│   └── id, assignment_id, student_id, file_url, submitted_at, score, feedback
│
└── Team (팀) - N:1
    ├── id, name, course_id
    └── TeamMember - student_id + team_id
```
