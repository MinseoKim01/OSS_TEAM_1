# OSS_TEAM_1
26년 2학기 오픈소스소프트웨어 1팀 (Gitter) 레포지토리입니다.

# moajub
학과 단톡방마다 흩어져 있던 분실물 공지를 한곳에 모은 캠퍼스 통합 분실물 서비스

## 스크린샷

<p align="center">
  <img src="screenshot/스크린샷 2026-11-29 오후 7.25.03.png" alt="모아줍 메인 화면과 분실물 목록" width="100%">
</p>

<table>
  <tr>
    <td width="50%" align="center">
      <strong>제보형 등록</strong><br>
      <img src="screenshot/스크린샷 2026-11-29 오후 7.25.25.png" alt="단톡방 공지를 공유하는 제보형 등록 화면" width="100%">
    </td>
    <td width="50%" align="center">
      <strong>습득형 등록</strong><br>
      <img src="screenshot/스크린샷 2026-11-29 오후 7.25.35.png" alt="직접 주운 물건을 공유하는 습득형 등록 화면" width="100%">
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>분실물 검색</strong><br>
      <img src="screenshot/스크린샷 2026-11-29 오후 7.26.03.png" alt="키워드와 날짜로 분실물을 검색한 결과 화면" width="100%">
    </td>
    <td width="50%" align="center">
      <strong>게시글 삭제</strong><br>
      <img src="screenshot/스크린샷 2026-11-29 오후 7.28.17.png" alt="숫자 4자리 비밀번호를 입력하는 게시글 삭제 화면" width="100%">
    </td>
  </tr>
</table>

## 주요 기능
| 기능 | 설명 | 담당 |
|------|------|------|
| view | 조회 | 이정주 |
| register | 등록 | 이지민 |
| search | 검색 | 김민서 (팀장) |
| delete | 삭제 | 강정우 |

## 사용법

**[모아줍 서비스 바로가기 →](https://oss-team-1.onrender.com/)**

별도 설치 없이 웹 브라우저에서 배포된 서비스를 이용할 수 있습니다.

1. **분실물 조회**: 메인 화면에서 분실물 목록을 확인하고 게시글을 눌러 상세 정보를 봅니다. **최근 등록순 · 과거 등록순**을 선택하면 제보형의 안내 일시와 습득형의 습득 일시를 기준으로 정렬됩니다.
2. **분실물 검색**: **분실물 검색하기**를 누르고 물건 이름이나 날짜 범위를 입력한 뒤 **검색**을 누릅니다.
3. **분실물 등록**: **분실물 등록하기**에서 단톡방 공지를 공유하는 **제보형** 또는 직접 주운 물건을 공유하는 **습득형**을 선택합니다. 물건 정보와 삭제용 숫자 4자리 비밀번호를 입력한 뒤 **등록하고 목록으로**를 누릅니다.
4. **게시글 삭제**: 메인 목록에서 본인이 등록한 게시글을 열고 **삭제하기**를 누릅니다. 등록할 때 설정한 비밀번호를 입력하고 **삭제 확인**을 누른 뒤, 최종 확인 창에서 **삭제하기**를 누릅니다.

## 기술 스택

| 구분 | 기술 |
| --- | --- |
| 언어 | Python 3.13 (현재 개발 환경: 3.13.3) |
| 백엔드 | Flask, Blueprint |
| 화면 | Jinja2, HTML, CSS, JavaScript 파일 구조 |
| DB | PostgreSQL 17 기준, Psycopg 3 |
| ORM / 마이그레이션 | Flask-SQLAlchemy, Flask-Migrate / Alembic |
| 환경변수 | python-dotenv |

## 설치와 실행 (개발자용 · Python 3.12 이상, 3.13에서 테스트)

### 시작하기

저장소를 내려받은 후 Python 환경 준비 → DB 설정 → 앱 실행 순서로 진행합니다. 
Python 패키지는 `requirements.txt`로 설치하며, PostgreSQL 서버는 별도로 준비합니다.

### 1. Python 환경 준비

프로젝트 최상위(`app.py`가 있는 폴더)에서 실행합니다. 현재 개발 환경은 Python 3.13.3이며, 팀에서도 Python 3.13을 사용합니다.

macOS/Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Windows PowerShell:

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

이미 `.venv`가 있다면 생성은 생략하고 활성화부터 진행합니다. 이후 명령은 가상환경이 활성화된 터미널 기준입니다.
PowerShell에서 활성화가 차단된다면 활성화 대신 `.\.venv\Scripts\python.exe`를 아래 명령의 `python` 자리에 사용해도 됩니다.

### 2. DB 설정

[개발용 DB 설정 문서](docs/database.md)를 따라 PostgreSQL 설치, 개인 `.env` 설정, 마이그레이션 적용 및 연결 검증을 완료하세요. 앱 실행 전에 DB 설정이 필요합니다.

### 3. 앱 실행

```bash
python app.py
```

브라우저에서 `http://127.0.0.1:5000`에 접속합니다. 로컬에서는 Flask 개발 서버를 디버그 모드로 실행합니다.

종료하려면 터미널에서 `Ctrl + C`를 누릅니다. VS Code에서 import 경고가 보이면 Python 인터프리터로 프로젝트의 `.venv`를 선택하세요.

### 개발 및 배포 환경

개발 시에는 각자의 로컬 DB를 사용합니다. 테이블 구조는 모델과 마이그레이션으로 공유하며, 실제 데이터는 각자 별도로 저장됩니다.

- 모델 변경 시 담당자가 마이그레이션을 생성·검토하고 모델과 함께 커밋합니다.
- 팀원은 변경 사항을 받은 뒤 가상환경에서 `python -m flask --app app db upgrade`를 실행합니다.
- 의존성이 변경되면 `requirements.txt`를 갱신하고, 팀원은 `python -m pip install -r requirements.txt`로 설치합니다.
- `.env`, `.venv/`, `__pycache__/`는 커밋하지 않습니다. 실제 비밀번호는 예시 파일이나 문서에도 적지 않습니다.

- 서비스는 Render에 배포되어 있으며, 배포 환경의 `DATABASE_URL`로 지정한 PostgreSQL DB를 사용합니다. 로컬 개발 DB와 배포 DB의 구분 및 데이터 처리 방침은 [DB 문서](docs/database.md#개발-db와-배포-db)를 참고하세요.

## 팀원
| 이름 | 역할 | GitHub |
|------|------|--------|
| 김민서 | 팀장 | MinseoKim01 |
| 이정주 | 개발 리드 | maylily17-web |
| 이지민 | 리뷰, 품질 담당 | VrynMN |
| 강정우 | 문서 담당 | kjwoo0306 |

기여 방법은 [CONTRIBUTING.md](CONTRIBUTING.md), 
행동 수칙은 [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)를 참고하세요.

## 라이선스
MIT License — see [LICENSE](LICENSE)
