# haram-front-end

알람, 시계, 타이머, 스톱워치를 한 화면 구성 안에서 제공하는 웹 서비스의 화면 저장소입니다. 2023년 12월 28일부터 2024년 1월 15일까지 작성했습니다.

## 기능

| 영역 | 내용 | 경로 |
|---|---|---|
| 알람 | 알람 추가·수정·삭제, 켜고 끄기, 요일·날짜·간격 반복 설정, 공휴일 제외 옵션, 알람 시각에 알림 창 표시 | `/reminder`, `/add_reminder`, `/modify_reminder` |
| 시계 | 현재 시각 표시, 국가와 시간대 선택 | `/clock` |
| 타이머 | 시간 선택과 설정, 다른 페이지로 이동해도 계속 동작, 종료 시 알림 창 표시 | `/timer` |
| 스톱워치 | 구간 기록, 기록 이름 지정, 기록 저장·조회·삭제, CSV 파일로 내보내기 | `/stopwatch` |
| 계정 | 로그인, 가입(아이디 중복 확인), 아이디 찾기, 메일 인증 뒤 비밀번호 변경 | `/login`, `/register`, `/find_id`, `/find_pw`, `/change_pw` |
| 마이페이지 | 내 정보, 포인트, 기프티콘 | `/my_page` |

## 기술 구성

| 구분 | 사용 기술 |
|---|---|
| 화면 | React 18, React Router 6 |
| 상태 관리 | Redux(react-redux). 알람 목록과 타이머 상태를 전역으로 관리 |
| 서버 통신 | axios, 개발 서버 프록시(`src/setupProxy.js`) |
| 스타일 | SCSS(sass), normalize.css |
| 화면 부품 | react-calendar, react-modal, react-icons, react-transition-group |
| 빌드 | Create React App(react-scripts 5) |

## 폴더 구조

```
front-end/
├── public/
└── src/
    ├── App.js              # 경로 정의, 알람·타이머 알림 처리
    ├── pages/              # 경로별 페이지(Home, Reminder, Clock, Timer, Stopwatch, Login, Register, FindId, FindPw, MyPage)
    ├── components/commual/ # 공통 부품(상단 머리글, 옆 메뉴, 입력란)
    ├── alarmModals/        # 알람·타이머 알림 창
    ├── redux/              # 저장소, 알람·타이머 리듀서, 액션
    └── setupProxy.js       # /api 요청을 서버로 전달
```

JavaScript 파일 56개(약 3,900줄), SCSS 파일 42개로 구성되어 있습니다.

## 설계 내용

- 타이머 상태를 Redux 저장소에 두어 페이지를 옮겨도 남은 시간이 유지됩니다.
- 알람 목록도 저장소에서 관리하고, `App.js`가 다음 알람 시각까지의 대기 시간을 계산해 알림 창을 띄웁니다. 어느 페이지에 있어도 알람이 울립니다.
- 알람의 공휴일 제외 옵션은 서버의 공휴일 확인 API 응답으로 판단합니다.
- 화면은 `/api`로 시작하는 주소만 호출하고, 개발 서버 프록시가 서버 주소로 바꿔 전달합니다.

## 실행

```bash
cd front-end
npm install
npm start
```

- 서버 주소는 `front-end/src/setupProxy.js`의 `target` 값입니다. 실행 환경에 맞게 바꿉니다.
- 로그인, 알람 저장, 스톱워치 기록 저장은 서버가 실행 중이어야 동작합니다.

## 서버 호출 목록

| 영역 | 호출 |
|---|---|
| 계정 | `POST /api/login`, `POST /api/register/try_registration`, `GET /api/register/check_duplicate/{id}`, `GET /api/user/find/name={name}`, `POST /api/user/check_email`, `POST /api/send_email/auth`, `POST /api/user/change_password` |
| 알람 | `GET /api/reminder/read`, `POST /api/reminder/read_by_id`, `POST /api/reminder/add`, `POST /api/reminder/update`, `POST /api/reminder/update/active`, `POST /api/reminder/delete`, `GET /api/check_holiday` |
| 스톱워치 | `GET /api/laps_record/read`, `POST /api/laps_record/save`, `POST /api/laps_record/delete`, `POST /api/laps_record/export_to_csv` |

## 제약

- 자동화 시험은 Create React App이 만든 기본 시험 파일만 있습니다.
- 서버 주소가 프록시 설정 파일에 고정되어 있습니다. 환경 변수로 분리하지 않았습니다.
