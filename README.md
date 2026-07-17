# 중·고 연계 수학 진단 및 AI 맞춤형 피드백 시스템 (Math Connection & AI Remedial System)

2022 개정 교육과정 기반 **최소수준성취보장지도**를 위한 웹 기반 수학 진단 및 개인별 맞춤형 피드백 시스템입니다.
중학교 수학 계통의 학급/개인별 결손 영역을 정밀하게 진단하고, 고1 과정인 **공통수학1 및 공통수학2**와 연계된 수학 개념 및 맞춤형 보충 학습지(개념 정리 + 5문항)를 학생의 취약 부위에 맞추어 실시간으로 조합(AI 동적 조합)하고 배부할 수 있도록 설계되었습니다.

---

## 1. 시스템 주요 기능 (Key Features)

### 1.1 계정 관리 및 엑셀 일괄 생성 (Account Management)
* **초기 데이터 마이그레이션**: 서버 최초 실행 시 최고 관리자 계정(`admin`)과 데이터베이스 기초 구조 및 데모 데이터가 자동으로 시딩(Seed)됩니다.
* **단일 계정 생성**: 이름, 아이디, 비밀번호, 역할(교사/학생), 학급 정보, 학번, 이메일 주소를 기입하여 생성합니다.
* **엑셀/CSV 일괄 업로드**: 표준 양식 템플릿(BOM 처리된 한글 CSV 다운로드 지원)에 맞춰 다량의 계정을 한 번에 생성합니다.
  - **클라이언트 사이드 파싱 (SheetJS)**: 브라우저에서 `.xlsx` / `.xls` 파일을 드롭하거나 선택할 시, CDN 기반 `xlsx.mini.min.js`를 사용해 비동기적으로 바이너리 파일을 직접 파싱 및 유효성 검증을 마친 후 서버로 JSON 행 데이터를 전송합니다.
  - **서버 사이드 파싱**: CSV 파일의 경우 서버로 직접 업로드하여 처리합니다.
  - **자동 유효성 검사**: 파일 내 중복, DB 내 ID/이메일 중복, 역할 지정 오류, 교사가 다른 학급이나 교사 계정을 생성하려는 비정상 권한 요청 등을 차단하고 결과 리포트를 상세 출력합니다.

### 1.2 테스트 및 자동 채점 엔진 (Assessment Engine)
* **학기 정책 기반 문항 자동 필터링**: 응시월에 따라 해당 학기의 고1 연계 교과목 문항(총 12문항)을 동적으로 로딩합니다.
* **실시간 자동 채점 및 기록**: 학생의 답안 제출 즉시 서버에서 정답 여부를 실시간 채점하고, 총점 및 문항별 정오답 내역을 원자적으로 DB에 저장합니다.
* **중복 응시 방지**: 동일 학기 내 1회만 응시할 수 있도록 제약 조건을 관리하여 중복 제출을 차단합니다.

### 1.3 종합 분석 대시보드 (Visual Dashboards)
* **학급 대시보드 (교사 전용)**:
  - **평균 성취도 시각화**: Chart.js 기반의 바 차트(Bar Chart)를 통해 학급 전체의 4대 영역별 평균 정답률을 보여주며, 평균 성취도가 **60% 미만**인 취약 영역은 자동으로 **붉은색**으로 하이라이팅됩니다.
  - **학생 목록 관리**: 학급에 속한 학생들의 시험 응시 여부, 총점, 취약 영역 목록, 보충 자료 배부 현황을 테이블 뷰로 확인하고 개별 학생을 클릭하면 상세 모달이 활성화됩니다.
* **개인 분석 (교사/학생 공통)**:
  - **방사형 차트 (Radar Chart)**: 4대 진단 영역의 성취 수준을 방사형 차트로 다차원 비교 분석합니다.
  - **상세 오답 그리드**: 영역별 출제 문항, 입력한 오답, 모범 답안, 매칭된 연계 개념 태그를 격자 구조로 상세 확인합니다.

### 1.4 AI 맞춤형 보충 자료 동적 조합 및 배부 (AI Remedial Sheet)
* **진단 성취도 기반 취약 영역 추출**: 학생의 4대 영역별 성취도가 **60% 미만(성취 기준 미달)**인 영역을 AI 분석 핸들러가 자동으로 탐색합니다.
* **개별 개념 및 기출 5선 동적 컴파일**:
  - 교과 데이터셋(`content.py`)에서 미달된 영역의 핵심 고등 연계 개념 요약문과 5가지 보충 문항 풀(Remedial Pool)을 동적으로 가져옵니다.
  - 이를 실시간으로 단일 학습지(HTML/Jinja 및 MathJax 수식 구성)로 조립 및 컴파일하여 교사에게 미리보기로 제공합니다.
* **배부 제어 플래그 (`is_distributed`)**: 교사가 [배부] 버튼을 명시적으로 클릭해야 해당 학생의 보충 자료 학습 탭이 활성화됩니다.
* **PDF 인쇄 및 정답 토글**: 보충 자료 학습을 위해 깔끔한 스타일의 인쇄용 레이아웃을 지원하며, 학생이 자율적으로 정답을 숨기거나 보면서 학습할 수 있도록 정답 토글 스위치를 지원합니다.

### 1.5 교육과정 지도 시각화 (Curriculum Map)
* **고교 교육과정 편성 및 단원 위계 지도**: 고교 교육과정의 주요 체계와 중-고 계통 위계를 한눈에 조망할 수 있는 반응형 교육과정 맵(static/curriculum.html)을 iframe 형태로 전 역할군에 통합 제공합니다.

---

## 2. 사용자 역할 및 권한 상세 (RBAC - Role-Based Access Control)

시스템 내 사용자는 **최고 관리자(Admin)**, **담당 교사(Teacher)**, **학생(Student)** 3가지 역할로 명확히 권한이 격리됩니다.

| 권한 구분 | 최고 관리자 (Admin) | 담당 교사 (Teacher) | 학생 (Student) | 비고 |
| :--- | :---: | :---: | :---: | :--- |
| **로그인 진입점** | `/login` (성공 시 계정관리로) | `/login` (성공 시 대시보드로) | `/login` (성공 시 대시보드로) | 공통 로그인 페이지 사용 |
| **대시보드 조회** | ❌ (계정 관리로 자동 리다이렉트) | ⭕ (학급 통계 + 담당 학생 목록) | ⭕ (본인 성적 분석 + 레이더 차트) | 역할별 맞춤 뷰 제공 |
| **계정 생성 권한** | ⭕ (교사 및 전체 학급 학생 생성) | ⭕ (자기 학급 소속 학생만 생성) | ❌ | 교사는 타 학급 학생 생성 불가 |
| **계정 삭제 권한** | ⭕ (전체 계정 삭제 가능, 연쇄 삭제) | ❌ (403 Forbidden) | ❌ | 개인 정보 및 성적 데이터 임의 삭제 방지 |
| **이메일 등록/수정**| ⭕ (전체 계정 이메일 관리) | ⭕ (자기 학급 학생 이메일만) | ❌ | 구글 로그인 매핑을 위한 설정 권한 |
| **진단평가 응시** | ❌ | ❌ | ⭕ (학기당 1회 제한) | 학생만 테스트 페이지 접근 허용 |
| **AI 보충지 생성** | ❌ | ⭕ (학생별 미달 확인 후 배부 가능) | ❌ (교사가 배부해야만 조회 가능) | 배부 제어 플래그(`is_distributed`) |
| **교육과정 지도** | ⭕ | ⭕ | ⭕ | 전 역할 공통 정보 페이지 |

---

## 3. 기술 스택 (Tech Stack)

### 백엔드 (Backend)
* **Framework**: Python 3.x / Flask 3.0 이상
* **인증 관리**: Flask Session(쿠키 암호화 방식), PBKDF2 및 SHA256 패스워드 해싱 알고리즘 (`werkzeug.security`)
* **Firebase SDK**: `firebase-admin` (서비스 계정 연결 및 ID 토큰 검증 연동)

### 데이터베이스 및 스토리지 계층 (Database Storage)
* **하이브리드/이중 백엔드 구조**: 로컬 파일 시스템의 SQLite와 클라우드 기반 NoSQL인 Firebase Firestore를 추상화 인터페이스(`datastore.py`)를 통해 동시에 지원합니다.
  - **Firebase Firestore (우선)**: 프로젝트 루트에 서비스 계정 키(`serviceAccountKey.json`)가 존재하거나 환경 변수 `FIREBASE_CREDENTIALS`가 세팅된 경우 자동 활성화됩니다.
  - **SQLite3 (폴백)**: Firebase 설정이 없는 개발/시연 환경에서 로컬 파일 `mathdiag.db`로 자동 기동되는 제로-컨피그(Zero-configuration) 매커니즘을 내장하고 있습니다.

### 프론트엔드 (Frontend)
* **UI/UX 구현**: Vanilla HTML5, CSS3, ES6+ Javascript (외부 UI 라이브러리 및 의존성 없음)
* **시각화 엔진**: Chart.js 4.4.1 (CDN) - 학급 평균 바 차트 및 학생 레이더 차트 렌더링
* **수식 렌더링**: MathJax v3 (CDN) - LaTeX 형태의 수학 기호 및 수식을 웹 브라우저에 실시간 컴파일
* **엑셀 파일 처리**: SheetJS 0.20+ (CDN) - 클라이언트 사이드 파일 로드 및 JSON 변환

---

## 4. 폴더 및 파일 구조 (Directory Structure)

```text
minlevel_test/
├── app.py                     # Flask 메인 애플리케이션 (라우팅, API 엔드포인트, 세션 및 인증, 학기 정책 제어)
├── content.py                 # 교육과정 연계 콘텐츠 원천 데이터 (학기별 12문항 및 영역별 보충 개념/5문항 풀)
├── datastore.py               # 저장소 어댑터 레이어 (SQLite 및 Firestore 이중 저장소 통합 어댑터 패턴 적용)
├── requirements.txt           # 서버 구동에 필요한 Python 외부 라이브러리 명세
├── requirements_dev.txt       # (옵션) 개발 환경용 의존성 명세
├── mathdiag.db                # [자동생성] SQLite 백엔드 구동 시 로컬 DB 파일 (GitHub 제외 권장)
├── serviceAccountKey.json     # [선택] Firebase Admin SDK 서비스 계정 비공개 키 (보안 주의, Git 커밋 금지)
├── firebase_web_config.json   # [선택] Firebase 클라이언트 웹 SDK 연결 정보 (Google OAuth 활성화 시 필수)
│
├── static/                    # 정적 리소스 디렉토리
│   ├── css/
│   │   └── style.css          # 시스템 전체 스타일시트 (대시보드, 레이더 차트, 프린트 레이아웃, 반응형 디자인)
│   ├── js/
│   │   ├── common.js          # 공통 유틸리티 함수 (API 비동기 통신 래퍼, HTML 이스케이프, 로그아웃 처리)
│   │   ├── admin.js           # 계정 단일 생성, Excel(SheetJS) 파싱, 이메일 매핑 기능 제어
│   │   ├── dashboard.js       # Chart.js 바/레이더 시각화, 문항 정오답 격자 렌더링, 상세 정보 모달
│   │   ├── remedial.js        # AI 보충 학습지 실시간 조합 미리보기 및 배부, 정답 토글, 인쇄
│   │   └── test.js            # 학생 진단평가 제출 제어, MathJax 수식 재렌더링
│   └── curriculum.html        # 교육과정 조직 편성 시각화 맵 (상호작용 가능한 SVG 형태 데이터 포함)
│
└── templates/                 # Jinja2 HTML 템플릿 디렉토리
    ├── base.html              # 공통 레이아웃 파일 (네비게이션 바, 폰트 및 MathJax/Chart.js 전역 라이브러리 로드)
    ├── login.html             # 기본 계정 로그인 양식 및 구글 인증(Firebase Auth) 탑재 화면
    ├── admin.html             # 교사/학생 계정 목록 열람, 신규 추가, 파일 일괄 업로드 관리 인터페이스
    ├── test.html              # 실시간 수식 렌더링 지원 및 12문항 진단평가 시험지 뷰
    ├── dashboard.html         # 학급/학생별 성적 종합 시각화 통계 패널
    ├── remedial.html          # 취약 영역 보충 개념 요약집 및 문제 5선 조회/인쇄용 템플릿
    └── curriculum.html        # 교육과정 지도 iframe 컨테이너 파일
```

---

## 5. 데이터베이스 스키마 설계 (Database Schema)

본 프로젝트는 저장소 계층을 추상화하여 RDBMS(SQLite)와 Document NoSQL(Firestore)이 동일하게 연동됩니다.

### 5.1 SQLite 테이블 관계도 및 스키마 상세

```mermaid
erDiagram
    classes ||--o{ users : "belongs_to"
    users ||--o{ test_attempts : "takes"
    test_attempts ||--o{ student_answers : "details"
    test_attempts ||--o| remedial_assignments : "linked_to"
```

1. **`classes` (학급 정보 테이블)**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `grade`: `INTEGER NOT NULL` (학년)
   * `class_number`: `INTEGER NOT NULL` (반)
   * `teacher_name`: `VARCHAR(50)` (담당 교사명)
   * *제약 조건*: `UNIQUE(grade, class_number)`

2. **`users` (사용자 계정 테이블)**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `username`: `VARCHAR(50) UNIQUE NOT NULL` (로그인 ID)
   * `password_hash`: `VARCHAR(255) NOT NULL` (PBKDF2+SHA256 해시)
   * `name`: `VARCHAR(50) NOT NULL` (실명)
   * `role`: `TEXT NOT NULL` (`'admin'`, `'teacher'`, `'student'` 제약)
   * `class_id`: `INTEGER` (외래키: `classes.id`)
   * `student_number`: `VARCHAR(20)` (학번)
   * `email`: `VARCHAR(100)` (구글 로그인 매핑용 이메일, 고유값 매핑)
   * `created_at`: `TEXT` (생성일시)

3. **`questions` (진단 평가 문항 테이블)**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `semester`: `INTEGER NOT NULL` (1학기/2학기 구분)
   * `ord`: `INTEGER NOT NULL` (정렬 및 순서 인덱스)
   * `category`: `VARCHAR(50) NOT NULL` (수학적 진단 영역 분류 키)
   * `concept_tag`: `VARCHAR(100)` (중·고 연계 교육과정 성취 기준 상세 태그)
   * `question_text`: `TEXT NOT NULL` (LaTeX를 내장한 문항 지문)
   * `options`: `TEXT` (객관식 선지 5지 선다 데이터, JSON 포맷화)
   * `correct_answer`: `VARCHAR(50) NOT NULL` (정답 번호)
   * `points`: `INTEGER DEFAULT 10` (기본 문항 배점)

4. **`test_attempts` (진단평가 응시 내역 테이블)**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `user_id`: `INTEGER NOT NULL` (외래키: `users.id`)
   * `semester`: `INTEGER NOT NULL` (응시 당시 학기 구분)
   * `total_score`: `INTEGER DEFAULT 0` (획득한 총점)
   * `max_score`: `INTEGER DEFAULT 0` (총 시험 배점)
   * `submitted_at`: `TEXT` (제출 일시)
   * *제약 조건*: `UNIQUE(user_id, semester)` (학기당 1회 응시 제한)

5. **`student_answers` (개별 문항 상세 정오답 기록 테이블)**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `attempt_id`: `INTEGER NOT NULL` (외래키: `test_attempts.id`)
   * `question_id`: `INTEGER NOT NULL` (외래키: `questions.id`)
   * `student_answer`: `VARCHAR(50)` (학생이 기입한 정답 번호)
   * `is_correct`: `BOOLEAN NOT NULL` (정오답 판정 플래그, 0 또는 1)
   * `is_distributed`: `BOOLEAN DEFAULT 0` (보충 학습지 배부 연계 여부)

6. **`remedial_assignments` (AI 맞춤형 보충 자료 배부 정보 테이블)**
   * `id`: `INTEGER PRIMARY KEY AUTOINCREMENT`
   * `user_id`: `INTEGER NOT NULL` (외래키: `users.id`)
   * `semester`: `INTEGER NOT NULL` (학기 구분)
   * `attempt_id`: `INTEGER NOT NULL` (외래키: `test_attempts.id`)
   * `weak_categories`: `TEXT NOT NULL` (취약 영역 카테고리 배열 정보, JSON 포맷)
   * `content`: `TEXT NOT NULL` (동적으로 조합 완료된 학습지 정보 전체, JSON 포맷)
   * `is_distributed`: `BOOLEAN DEFAULT 0` (학생 노출 및 활성화 플래그)
   * `distributed_by`: `INTEGER` (배부 처리를 실행한 담당 교사 ID)
   * `distributed_at`: `TEXT` (배부 완료 시각)
   * *제약 조건*: `UNIQUE(user_id, semester)`

### 5.2 Firestore 컬렉션 구조

NoSQL 데이터베이스인 Firestore에서는 RDBMS의 정규화 모델을 비정규화(Denormalization)하여 중첩 문서 및 컬렉션 형태로 저장합니다.

* **`users` 컬렉션**: `{id}` 문서 내에 `class_id` 참조 및 계정 정보 적재
* **`classes` 컬렉션**: `{id}` 문서 단위로 학급 정보 적재
* **`questions` 컬렉션**: `s{학기}q{번호}` 패턴의 문서로 구분
* **`attempts` 컬렉션**: 개별 제출 문항 상세 정보 배열(`answers` 필드)을 단일 문서 내에 **서브 도큐먼트 배열** 형태로 압축 내장하여 읽기 비용 최적화
* **`remedials` 컬렉션**: `{userId}_{semester}`를 키로 구성하여 중복 배부를 원천 차단하고 보충 학습 데이터 탑재

---

## 6. 학기별 콘텐츠 및 교육과정 매핑 (Semester & Curriculum Mapping)

평가를 치르는 **현재 월**의 시스템 날짜를 자동으로 판단(또는 교사 대시보드에서 수동 전환)하여 학기별 교과 영역 및 문제를 독립적으로 서비스합니다.

### 6.1 학기별 진단 및 피드백 개념 구성

| 학기 | 연계 교과 | 평가 및 학습 영역 (각 4개 영역) | 주요 진단 대상 (중학 개념 ➡️ 고교 연계) |
| :---: | :---: | :--- | :--- |
| **1학기**<br>(3월 ~ 8월) | **공통수학1** | **1. 다항식** | 중3 다항식 곱셈·인수분해 ➡️ 고1 다항식의 연산, 인수분해 공식 |
| | | **2. 이차방정식과 이차함수** | 중3 이차함수 꼭짓점 및 표준형 변형 ➡️ 고1 이차함수 최대·최소 |
| | | **3. 경우의 수** | 중2 곱의 법칙 및 합의 법칙 ➡️ 고1 순열과 조합 |
| | | **4. 행렬과 연립방정식** | 중2 연립일차방정식 해법 ➡️ 고1 행렬의 덧셈, 뺄셈, 상등, 연립방정식의 행렬식 표현 |
| **2학기**<br>(9월 ~ 익년 2월)| **공통수학2** | **1. 평면좌표** | 중2 피타고라스 정리, 중1 대칭이동 ➡️ 고1 좌표평면 위 두 점 사이 거리, 도형의 이동 |
| | | **2. 직선의 방정식** | 중2 일차함수의 기울기 및 절편, 평행 ➡️ 고1 직선의 방정식, 두 직선의 위치 관계(평행·수직) |
| | | **3. 원의 방정식** | 중3 원의 성질(접선, 중심각/원주각) ➡️ 고1 원의 방정식 표준형/일반형, 원과 직선의 위치 관계 |
| | | **4. 함수와 그래프** | 중3 함숫값 대입, 중1 반비례 ➡️ 고1 정의역/공역/치역의 이해, 합성함수/역함수, 유리함수 기초 |

### 6.2 PRD 요구사항과의 차이점 (Appendix)
* **상자그림과 통계 영역 배제 이유**: PRD 부록의 4번째 영역으로 기재된 '상자그림 및 통계(Box Plot)'는 중학 과정에서 고교로 연계될 때 고1 공통 과목(공통수학1, 2)에는 통계 단원이 존재하지 않고 고2~3학년 진로/일반 선택인 '확률과 통계' 과목으로 편성되어 있습니다. 따라서 고1 학기 기준의 학급 매핑 및 진단 신뢰도를 높이기 위해, 실제 2022 개정 공통수학에 직결되는 **'행렬과 연립방정식(1학기 공통수학1)'** 및 **'함수와 그래프(2학기 공통수학2)'**로 해당 영역들을 조정하여 구현하였습니다.

---

## 7. 설치 및 기동 방법 (Installation & Startup)

### 7.1 의존성 설치
Python 3.x 환경이 준비된 상태에서 프로젝트 루트 경로로 진입해 필요한 모듈을 설치합니다.
```bash
pip install -r requirements.txt
```

### 7.2 애플리케이션 실행
서버를 구동합니다. 기본 로컬 포트는 **5000**으로 고정됩니다.
```bash
python app.py
```
브라우저를 열고 `http://localhost:5000`에 접속하여 사용합니다.

### 7.3 데이터베이스 관리 툴 (`datastore.py`)
개발 및 관리 목적으로 직접 DB 시드를 새로 주입하거나 파괴하는 CLI 옵션을 지원합니다.

* **DB 상태 초기화 및 데모 데이터 재시딩 (SQLite 기준 DB 완전 재생성)**:
  ```bash
  python datastore.py --fresh
  ```
* **데모 데이터 주입 없이 최초 기동 필수 데이터(관리자/문항)만 시딩**:
  ```bash
  python datastore.py --fresh --no-demo
  ```

---

## 8. 테스트용 데모 계정 정보 (Demo Accounts)

시스템 기동(또는 시드 실행) 시 자동 생성되는 데모 사용자 정보입니다.

| 역할 (Role) | 아이디 (Username) | 비밀번호 (Password) | 소속 학급 | 비고 |
| :---: | :---: | :---: | :---: | :--- |
| **최고 관리자** | `admin` | `admin1234` | - | 전체 계정(교사/학생) 조회 및 신규 생성/삭제 가능 |
| **담당 교사** | `teacher1` | `teacher1234` | 1학년 1반 | 1학년 1반의 학생들만 관리 가능 및 대시보드 시각화 활성화 |
| **학생 01** | `student01` | `student1234` | 1학년 1반 | 진단평가 제출 완료 상태 (이차함수 및 경우의 수 영역 취약 ➡️ 보충 자료 조합 대상) |
| **학생 02** | `student02` | `student1234` | 1학년 1반 | 진단평가 제출 완료 상태 (다항식 및 행렬 영역 취약 ➡️ 보충 자료 조합 대상) |
| **학생 03** | `student03` | `student1234` | 1학년 1반 | 진단평가 제출 완료 상태 (전 영역 100% 우수 ➡️ 보충 불필요 대상) |
| **학생 04** | `student04` | `student1234` | 1학년 1반 | 아직 시험을 보지 않은 상태 (진단평가 진입 가능) |
| **학생 05** | `student05` | `student1234` | 1학년 1반 | 아직 시험을 보지 않은 상태 (진단평가 진입 가능) |

---

## 9. 구글 로그인 및 Firebase 연동 가이드 (Firebase Credentials Setup)

구글 소셜 로그인(이메일 매핑 검증 방식) 및 Firestore 실시간 데이터베이스를 활성화하기 위한 연동 절차입니다.

### 9.1 Firebase 프로젝트 설정
1. [Firebase 콘솔](https://console.firebase.google.com/)에서 새 프로젝트를 생성합니다.
2. 빌드 메뉴에서 **Firestore Database**를 찾아 데이터베이스를 생성(프로덕션 또는 테스트 모드로 시작)합니다.
3. 빌드 메뉴에서 **Authentication**을 찾아 시작하기를 클릭한 후, **Google** 로그인 제공업체를 사용 설정하고 저장합니다.

### 9.2 서비스 계정 비공개 키 다운로드 및 설정 (백엔드 연동)
1. Firebase 콘솔 화면의 프로젝트 설정(톱니바퀴 아이콘) ➡️ **서비스 계정** 탭으로 이동합니다.
2. Admin SDK 구성 옵션 하단의 **[새 비공개 키 생성]** 버튼을 클릭하여 JSON 키 파일을 다운로드합니다.
3. 다운로드한 파일을 프로젝트 루트 경로에 **`serviceAccountKey.json`** 이라는 파일명으로 배치합니다. (서버 재실행 시 CLI 콘솔에 `[datastore] Firebase Firestore 사용` 메시지가 자동 확인됩니다.)
   - *팁*: 키 파일명을 다른 위치에 두고 싶다면 OS 환경 변수 `FIREBASE_CREDENTIALS`에 해당 절대경로를 설정해두어도 연동됩니다.

### 9.3 Firebase 웹 설정 파일 작성 (프론트엔드 연동)
구글 로그인 인증 절차 처리를 위해 클라이언트 측에서 참조할 웹 설정이 필요합니다.
1. 프로젝트 설정 ➡️ 일반 탭 하단의 '내 앱' 섹션에서 **웹 앱(</>)**을 추가 등록합니다.
2. 발급된 `firebaseConfig` 객체 형태를 참고하여 프로젝트 루트에 **`firebase_web_config.json`** 이름으로 파일을 신규 생성해 입력합니다.

* **`firebase_web_config.json` 표준 구조**:
```json
{
  "apiKey": "본인의_API_KEY",
  "authDomain": "본인의_PROJECT_ID.firebaseapp.com",
  "projectId": "본인의_PROJECT_ID",
  "storageBucket": "본인의_PROJECT_ID.firebasestorage.app",
  "messagingSenderId": "본인의_MESSAGING_SENDER_ID",
  "appId": "본인의_APP_ID"
}
```

### 9.4 계정별 Google 이메일 등록 및 로그인 흐름
1. 교사 또는 최고 관리자 계정으로 로그인한 뒤, **[계정 관리]** 또는 **[학생 계정]** 탭으로 이동합니다.
2. 계정 리스트의 이메일 열 우측에 위치한 **연필 아이콘(✎)**을 클릭합니다.
3. 해당 학생 또는 교사가 소유한 실제 Google 이메일 주소를 등록합니다.
4. 로그인 화면에서 **[Google 계정으로 로그인]** 버튼이 활성화되며, 팝업 창을 통해 인증받은 구글 계정의 이메일이 사전에 등록된 이메일 정보와 정확히 일치할 때 로그인에 성공하고 전용 대시보드로 이동합니다. (미등록된 사용자의 경우 에러 메시지가 표출되며 진입이 거부됩니다.)
