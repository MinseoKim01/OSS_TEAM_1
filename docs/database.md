# 개발용 PostgreSQL 설정

이 문서는 팀원 각자의 컴퓨터에 개발용 PostgreSQL DB를 만들고, 저장소의 마이그레이션으로 동일한 테이블 구조를 구성하는 방법을 안내합니다. `localhost`는 자신의 컴퓨터이므로 **로컬 DB의 실제 게시글 데이터는 팀원 간 공유되지 않습니다.** 배포 서비스의 게시글은 배포 환경에서 지정한 DB에 저장됩니다.

## 개발 DB와 배포 DB

- **개발 DB:** 팀원 각자의 로컬 PostgreSQL을 사용합니다. 모델과 마이그레이션을 Git으로 공유해 테이블 구조를 동일하게 유지합니다. 기능 개발과 삭제 테스트는 로컬 DB에서 진행합니다.
- **배포 DB:** Flask 앱은 Render에 배포되어 있으며, 배포 환경의 `DATABASE_URL`로 지정한 PostgreSQL DB를 사용합니다. 배포 서비스에 등록한 게시글은 이 DB에 저장됩니다.
- **마이그레이션 적용:** 개발 DB와 배포 DB에 각각 저장소의 마이그레이션을 적용합니다. 배포 DB의 구조를 변경할 때는 담당자 한 명이 배포 DB를 가리키는 환경에서 `python -m flask --app app db upgrade`를 실행합니다.
- **데이터 처리:** 각자의 로컬 테스트 데이터는 배포 DB로 자동 이전되지 않습니다. 필요한 데이터는 별도로 등록하거나 이전합니다.
- **접속 정보 관리:** 배포 환경의 `SECRET_KEY`와 `DATABASE_URL`은 Render 환경변수로, 로컬 개발 설정은 개인 `.env`로 관리합니다. 실제 접속 정보와 비밀키는 Git과 이 문서에 기록하지 않습니다.

## 시작 전 준비

[프로젝트 README의 Python 환경 준비](../README.md#1-python-환경-준비)를 먼저 완료하세요. 아래 명령은 프로젝트 최상위에서 가상환경을 활성화한 상태로 실행합니다. DB 설정을 마치면 [README의 앱 실행 안내](../README.md#3-앱-실행)를 따르세요.

## 1. PostgreSQL 준비

개발용 서버 버전은 PostgreSQL 17을 기준으로 합니다. `psycopg`는 Python 드라이버이며 PostgreSQL 서버 자체를 설치하지 않습니다. 
이미 실행 중인 PostgreSQL 서버가 있다면 중복 설치하지 말고 해당 서버의 버전과 포트를 확인하세요.

### macOS: Homebrew

Homebrew가 설치되어 있다면:

```bash
brew install postgresql@17
brew services start postgresql@17
export PATH="$(brew --prefix postgresql@17)/bin:$PATH"
psql postgres
```

`export PATH=...` 설정은 현재 터미널에만 적용됩니다. 계속 사용하려면 해당 줄을 `~/.zshrc`에 추가합니다. 
Homebrew 기본 설치에서는 현재 macOS 사용자로 관리용 DB에 접속합니다.

### Linux

배포판에 맞는 설치 방법은 [PostgreSQL 공식 Linux 다운로드 안내](https://www.postgresql.org/download/linux/)에서 확인합니다. 배포판의 기본 패키지는 PostgreSQL 17이 아닐 수 있으므로 설치할 서버 버전을 확인하세요.

#### Ubuntu

[PostgreSQL 공식 Ubuntu 안내](https://www.postgresql.org/download/linux/ubuntu/)에 따라 PostgreSQL 패키지 저장소를 등록하고 17 버전을 설치합니다. 아래 명령은 `sudo` 권한이 있는 사용자로 터미널에서 실행합니다.

```bash
sudo apt update
sudo apt install postgresql-common
sudo /usr/share/postgresql-common/pgdg/apt.postgresql.org.sh
sudo apt update
sudo apt install postgresql-17
sudo systemctl start postgresql
sudo -u postgres psql -p 5432 -d postgres
```

마지막 명령은 OS의 `postgres` 사용자로 관리용 DB에 접속합니다. `postgres=#` 프롬프트가 나타나면 아래 **2. 앱 전용 계정과 빈 DB 생성**으로 이어서 진행합니다.

#### Arch Linux 계열

[ArchWiki의 PostgreSQL 안내](https://wiki.archlinux.org/title/PostgreSQL)를 참고해 서버를 설치하고, 최초 사용 시 DB 클러스터를 직접 초기화합니다. `psql` 명령이 있어도 클라이언트만 설치된 상태일 수 있으므로 서버 패키지인 `postgresql`이 필요합니다.

아래 명령은 Arch 저장소에서 제공하는 버전을 설치하므로 **PostgreSQL 17 고정 설치가 아닙니다.** 설치된 서버 버전은 `postgres --version`으로 확인하고, 문서 뒤의 마이그레이션·DB 연결 검증으로 프로젝트 실행 여부를 확인하세요.

```bash
sudo pacman -Syu postgresql
postgres --version
```

아래 `initdb` 명령은 `/var/lib/postgres/data`에 기존 DB 클러스터가 없는 최초 설정 때만 실행합니다. 이미 초기화했다면 생략하고 서버 시작부터 진행합니다. 기존 데이터 디렉터리를 삭제하거나 덮어쓰지 않습니다.

`initdb`는 서버가 사용할 데이터 저장 공간과 기본 DB를 준비합니다. 앱 전용 계정과 `moajup` DB는 이후 2단계에서 별도로 생성합니다. `systemctl start`는 준비된 데이터를 사용하는 PostgreSQL 서버를 백그라운드 서비스로 시작합니다. Arch에서는 패키지 설치 후 이 초기화를 생략하면 서버가 시작되지 않습니다.

```bash
sudo -iu postgres initdb -D /var/lib/postgres/data --locale=C.UTF-8 -E UTF8 --auth-local=peer --auth-host=scram-sha-256
```

PostgreSQL 서버를 시작하고 연결 상태를 확인합니다. 재부팅 후 서버를 다시 시작할 때도 같은 명령을 사용합니다.

```bash
sudo systemctl start postgresql
pg_isready -h localhost -p 5432
```

`pg_isready`에서 `accepting connections`가 출력되면 서버가 연결을 받을 준비가 된 상태입니다. 부팅 시 자동 시작하려면 `sudo systemctl enable postgresql`을 한 번 실행합니다.

서버가 실행 중인 상태에서 아래 명령으로 관리용 DB에 접속합니다. 기본 포트는 `5432`이며, 다른 포트를 사용한다면 `-p 포트번호`를 추가합니다.

```bash
sudo -iu postgres psql -d postgres
```

`sudo`가 요구하는 비밀번호는 현재 Linux 계정의 로그인 비밀번호입니다. `postgres=#` 프롬프트가 나타나면 아래 **2. 앱 전용 계정과 빈 DB 생성**으로 이어서 진행합니다.

초기화 옵션은 UTF-8 인코딩을 사용하고, 로컬 소켓 접속은 OS 사용자로 인증하며 앱의 TCP 접속은 DB 비밀번호로 인증하도록 설정합니다.

다른 Linux 배포판은 패키지 설치 외에 DB 초기화가 필요할 수 있습니다. 해당 배포판의 안내에 따라 설치·초기화·서버 시작을 완료한 뒤 관리용 DB에 접속하세요.

### Windows 및 기타 환경

[PostgreSQL 공식 다운로드](https://www.postgresql.org/download/)에서 OS에 맞는 PostgreSQL 17을 설치하고 서버를 실행합니다. 
Windows 설치 시 관리자 계정 `postgres`의 비밀번호와 포트(기본값 `5432`)를 기억하세요.

Windows의 SQL Shell(psql)에서 서버 `localhost`, DB `postgres`, 포트 `5432`, 사용자 `postgres`와 설치할 때 정한 비밀번호로 접속합니다. 
`psql`이 PATH에 있다면 다음 명령도 가능합니다.

```bash
psql -h localhost -U postgres -d postgres -W
```

## 2. 앱 전용 계정과 빈 DB 생성

`psql`에 접속한 상태에서 실행합니다. 이미 만든 계정과 DB가 있다면 다시 생성하지 않습니다.

```sql
CREATE ROLE moajup_user WITH LOGIN;
\password moajup_user
CREATE DATABASE moajup OWNER moajup_user;
\q
```

`\password` 실행 후 비밀번호를 두 번 입력합니다. 입력 문자가 화면에 표시되지 않는 것은 정상입니다. 여기서 정한 비밀번호는 DB 접속용 개인 비밀번호 입니다.

## 3. 환경변수 설정

기존 `.env`가 없는 경우에만 예시 파일을 복사합니다.

```bash
cp .env.example .env
```

`.env`에서 다음 세 변수를 확인합니다. 앱이 직접 읽는 필수 변수는 `SECRET_KEY`와 `DATABASE_URL`이며, `DB_PASSWORD`는 로컬 접속 URL을 구성하기 위한 변수입니다.

```dotenv
SECRET_KEY=CHANGE_SESSION_SECRET
DB_PASSWORD=CHANGE_DB_PASSWORD
DATABASE_URL=postgresql+psycopg://moajup_user:${DB_PASSWORD}@localhost:5432/moajup
```

- `SECRET_KEY`: Flask 세션 서명용 비밀키입니다. 충분히 긴 임의의 값을 정하고 DB 비밀번호와 다른 값을 사용합니다.
- `DB_PASSWORD`: 앞에서 `\password moajup_user`로 정한 DB 비밀번호를 URL 인코딩한 값을 넣습니다. 영문·숫자로만 구성된 비밀번호는 그대로 사용할 수 있습니다.
- `DATABASE_URL`: SQLAlchemy가 사용할 PostgreSQL 접속 주소입니다. `.env.example`을 복사하면 위 기본값이 포함되며, `python-dotenv`가 `${DB_PASSWORD}`를 설정된 값으로 치환합니다. `DB_PASSWORD`는 `DATABASE_URL`보다 먼저 작성합니다.

이미 터미널이나 실행 환경에 설정한 변수는 `.env`보다 우선합니다. `.env`를 바꿔도 접속 대상이 달라지지 않는다면 실행 환경의 `DATABASE_URL`과 `DB_PASSWORD`도 확인합니다.

접속 주소는 `postgresql+psycopg://계정:URL인코딩한비밀번호@호스트:포트/DB이름` 형식입니다. 프로젝트는 Psycopg 3를 사용하므로 `postgresql+psycopg://`를 사용합니다. 로컬 설정을 바꿨다면 URL의 계정(`moajup_user`), 호스트(`localhost`), 포트(`5432`), DB 이름(`moajup`)을 실제 값에 맞춥니다.

비밀번호에 `@`, `/`, `%` 같은 특수문자가 있으면 URL 인코딩이 필요합니다. 예를 들어 실제 DB 비밀번호가 `example@2026`이면 `.env`의 `DB_PASSWORD`에는 `example%402026`을 넣습니다. DB 계정 자체의 비밀번호는 원래 값으로 유지합니다. 다음 명령으로 인코딩한 값을 얻어 `DB_PASSWORD`에 넣을 수 있습니다.

```bash
python -c "from getpass import getpass; from urllib.parse import quote; print(quote(getpass('DB 비밀번호: '), safe=''))"
```

이 명령은 터미널에서 실행합니다. 입력 문자는 화면에 표시되지 않습니다. `DATABASE_URL`에 비밀번호를 직접 적는 경우에도 비밀번호 부분을 한 번만 URL 인코딩합니다. 자세한 내용은 [SQLAlchemy의 접속 URL 인코딩 안내](https://docs.sqlalchemy.org/en/21/core/engines.html#escaping-special-characters-such-as-signs-in-passwords)를 참고하세요.

Render에서는 배포 DB의 접속 주소를 `DATABASE_URL`에 직접 설정합니다. 이 경우 `DB_PASSWORD`는 필요하지 않습니다. 로컬 `.env`는 개발 DB를 가리키도록 유지합니다.

## 4. 공유된 마이그레이션 적용

저장소에는 초기 마이그레이션이 포함되어 있습니다. 팀원은 `db init`이나 `db migrate`를 다시 실행하지 않고 다음 명령만 실행합니다.

```bash
python -m flask --app app db upgrade
python -m flask --app app db current
python -m flask --app app db heads
```

`current`의 버전이 `heads`의 최신 버전과 같으면 적용된 상태입니다. 최초 버전은 `e2b2e0a4c06d`이며, 이후 변경되면 저장소의 최신 버전을 기준으로 합니다.

생성되는 테이블:

| 테이블 | 역할 |
| --- | --- |
| `report_items` | 단톡방 제보: 안내 날짜·시간, 물건 이름, 특징, 단톡방 이름, 비밀번호 해시 |
| `found_items` | 직접 습득: 습득 날짜·시간·장소, 물건 이름, 특징, 보관 위치, 비밀번호 해시 |
| `alembic_version` | 마이그레이션 적용 버전 관리 |

두 게시글 테이블은 정수 기본키 `id`를 사용하며, 정의된 항목은 모두 NULL을 허용하지 않습니다. 빈 문자열 검증과 숫자 4자리 비밀번호 검증·해싱은 각 기능에서 처리합니다. 
실제 등록·삭제 기능은 `bcrypt`를 사용하며, 모델의 `password_hash`에는 해시 결과만 저장합니다.

## 5. DB 연결 및 저장·조회 검증

개발 DB를 대상으로 Flask 셸을 실행합니다.

```bash
python -m flask --app app shell
```

다음 코드를 입력하면 연결된 DB·사용자와 테이블 목록을 확인할 수 있습니다.

```python
from extensions import db
from sqlalchemy import text, inspect

print(db.session.execute(text("SELECT current_database(), current_user")).one())
print(inspect(db.engine).get_table_names())
```

예상 결과는 `('moajup', 'moajup_user')`와 위의 세 테이블입니다.

같은 셸에서 두 모델의 데이터를 저장하고, 세션을 비운 뒤 다시 조회합니다. 비밀번호 해싱과 검증은 실제 등록·삭제 기능과 동일하게 `bcrypt`를 사용합니다.

```python
from datetime import date, time
import bcrypt
from models import ReportItem, FoundItem

report = ReportItem(
    notice_date=date.today(), notice_time=time(14, 30),
    item_name="[테스트] 지갑", description="검정 카드 지갑",
    chat_room_name="테스트 단톡방",
    password_hash=bcrypt.hashpw(b"0012", bcrypt.gensalt()).decode("utf-8"),
)
found = FoundItem(
    found_date=date.today(), found_time=time(15, 0),
    found_location="도서관", item_name="[테스트] 우산",
    description="파란 접이식 우산", storage_location="안내실",
    password_hash=bcrypt.hashpw(b"0034", bcrypt.gensalt()).decode("utf-8"),
)
db.session.add_all([report, found])
db.session.commit()
report_id, found_id = report.id, found.id
db.session.remove()

saved_report = db.session.get(ReportItem, report_id)
saved_found = db.session.get(FoundItem, found_id)
assert saved_report is not None and saved_found is not None
assert saved_report.item_name == "[테스트] 지갑"
assert saved_found.storage_location == "안내실"
assert bcrypt.checkpw(b"0012", saved_report.password_hash.encode("utf-8"))
assert bcrypt.checkpw(b"0034", saved_found.password_hash.encode("utf-8"))
print("저장·조회 및 해시 검증 성공")
```

검증 후 같은 셸에서 방금 만든 두 건만 삭제하고 종료합니다.

```python
db.session.delete(saved_report)
db.session.delete(saved_found)
db.session.commit()
exit()
```

중간에 오류가 발생하면 다음 단계를 진행하지 말고 원인을 확인합니다. 트랜잭션 오류 후 셸에서 작업을 재시도하려면 `db.session.rollback()`을 먼저 실행합니다. 
커밋된 테스트 데이터는 롤백으로 삭제되지 않으므로 생성된 ID를 기준으로 정리합니다.

## 6. MVP 시연용 공용 더미 데이터

팀원들은 저장소의 [`data/demo_items.json`](../data/demo_items.json)과
[`seed.py`](../seed.py)를 공유해 각자의 로컬 DB에 같은 내용의 데이터를 넣을 수 있습니다.
제보형 10개, 습득형 10개이며, 날짜는 2026-10-21부터 2026-10-31까지입니다.
물건 이름에 `[더미]`를 붙여 일반 게시글과 구분합니다. 학과·장소·물건 설명은 시연용 가상 정보입니다.

개인 `.env`를 로컬 DB로 설정하고, 가상환경을 활성화한 상태에서 프로젝트 최상위에서 실행합니다.

```bash
python seed.py
```

테이블이 아직 없으면 먼저 4절의 `python -m flask --app app db upgrade`를 실행합니다.
삭제 시연용 비밀번호는 모두 **`1234`**이며 DB에는 해시로 저장합니다.
실행할 때마다 제보형 10개와 습득형 10개가 추가되므로, 이미 넣었다면 다시 실행할 필요가 없습니다.

## 7. DB 모델 변경 시 팀 작업 순서

모델을 변경한 담당자가 최신 마이그레이션까지 적용한 DB에서 실행합니다.

```bash
python -m flask --app app db migrate -m "Describe model changes"
```

생성 파일의 `upgrade()`와 `downgrade()`를 검토한 뒤 `db upgrade`로 적용·검증합니다. `models.py`와 `migrations/`의 코드·설정 파일을 함께 커밋합니다. 자동 생성된 `__pycache__/`, `*.pyc`는 제외합니다. 
이미 공유·적용된 마이그레이션은 임의로 삭제하거나 다시 생성하지 않습니다.

다른 팀원은 변경 사항을 받은 뒤 `python -m flask --app app db upgrade`를 실행합니다. 테이블 관리는 마이그레이션으로 통일합니다.

## 자주 발생하는 오류

| 오류 | 확인할 내용 |
| --- | --- |
| `KeyError: 'SECRET_KEY'` | 프로젝트 최상위 `.env` 또는 실행 환경에 `SECRET_KEY`가 설정되어 있는지 확인 |
| `KeyError: 'DATABASE_URL'` | 프로젝트 최상위 `.env`에 변수가 있는지 확인 |
| `No module named 'psycopg'` 등 | 가상환경 활성화 및 `python -m pip install -r requirements.txt` 실행 |
| `connection refused` | PostgreSQL 서버 실행 여부, 호스트 및 포트 확인 |
| `password authentication failed` | 계정·비밀번호와 [환경변수 설정](#3-환경변수-설정)의 URL 인코딩 방법 확인 |
| `database "moajup" does not exist` | 접속 대상 서버에 개발 DB를 생성했는지 확인 |
| `relation ... does not exist` | 대상 DB 확인 후 `db upgrade` 실행 |
| `role ... already exists` / `database ... already exists` | 기존 계정·DB를 확인하고 생성 단계 생략; 삭제 후 재생성하지 않기 |

오류를 공유할 때 실제 비밀번호나 전체 접속 URL은 제외합니다.

## 참고

- [PostgreSQL 공식 다운로드](https://www.postgresql.org/download/)
- [Homebrew PostgreSQL 17](https://formulae.brew.sh/formula/postgresql%4017)
- [Psycopg 공식 안내](https://www.psycopg.org/)
