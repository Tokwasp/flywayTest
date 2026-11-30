# flywayTest

Spring Boot 3.5, Java 17, Spring Data JPA, MySQL 8.4로 `members` 테이블의 변경 과정을 비교하는 실습입니다. 첫 번째 실습에서는 Hibernate의 `ddl-auto: update`를, 두 번째에서는 Flyway SQL과 `ddl-auto: validate`를 사용합니다.

## 시작하기

Docker Desktop을 실행한 뒤 PowerShell 또는 터미널에서 시작합니다. Spring Boot 빌드도 Docker 안에서 진행합니다.

```sh
git clone https://github.com/Tokwasp/flywayTest.git
cd flywayTest
git switch --detach origin/jpa-v1
docker compose up -d --build app
docker compose logs -f app
```

로그에서 `Started FlywayTestApplication`을 확인하고 `Ctrl+C`를 누릅니다. 로그 보기만 종료되고 컨테이너는 계속 실행됩니다. 아래 단계마다 브랜치를 전환하고 같은 방식으로 앱을 빌드, 실행한 뒤 Workbench에서 쿼리를 다시 실행합니다. 실습 중에는 MySQL 볼륨을 유지합니다.

### MySQL Workbench 연결

| 설정 | 값 |
| --- | --- |
| Connection Method | Standard (TCP/IP) |
| Hostname | `127.0.0.1` |
| Port | `3307` |
| Username | `lab` |
| Password | `lab-password` |

`3307` 포트를 이미 쓰고 있다면 Compose를 시작하기 전에 프로젝트 루트의 `.env`에 `MYSQL_HOST_PORT=3308`을 추가하고 Workbench도 `3308`로 연결합니다. 아래 쿼리는 스키마 이름까지 지정합니다. Workbench의 **Schemas** 목록에서도 확인하려면 새로고침합니다.

## 1. JPA의 ddl-auto: update

### V1. 테이블 생성

위에서 `jpa-v1`을 실행한 상태로 Workbench에서 예제 행을 한 번 넣습니다.

```sql
SHOW COLUMNS FROM jpa_lab.members;
INSERT INTO jpa_lab.members (name, address) VALUES ('kim', 'Seoul');
SELECT * FROM jpa_lab.members;
```

### V2. 엔티티에서 name을 username으로 변경

```sh
git switch --detach origin/jpa-v2
docker compose up -d --build app
```

### V3. 엔티티에서 address 제거

```sh
git switch --detach origin/jpa-v3
docker compose up -d --build app
```

V2와 V3를 실행할 때마다 아래 쿼리를 실행해 컬럼과 저장된 값을 확인합니다.

```sql
SHOW COLUMNS FROM jpa_lab.members;
SELECT * FROM jpa_lab.members;
```

| 단계 | MySQL 컬럼 | 예제 행 |
| --- | --- | --- |
| V1 | `id`, `name`, `address` | `name = kim`, `address = Seoul` |
| V2 | `id`, `name`, `username`, `address` | 기존 값은 `name`에 있고 추가된 `username`은 `NULL` |
| V3 | `id`, `name`, `username`, `address` | `address` 컬럼과 `Seoul` 값이 DB에 남음 |

## 2. Flyway로 같은 변경 실행

같은 MySQL에 있는 빈 `flyway_lab` 스키마에서 시작합니다. MySQL 컨테이너는 최초 시작에 두 실습용 스키마를 준비합니다. Flyway가 테이블을 변경하고 Hibernate는 현재 엔티티 매핑을 검증합니다.

### V1. 테이블 생성

```sh
git switch --detach origin/flyway-v1
docker compose up -d --build app
```

Workbench에서 예제 행을 한 번 넣습니다.

```sql
INSERT INTO flyway_lab.members (name, address) VALUES ('kim', 'Seoul');
```

### V2. name 컬럼 이름 변경

```sh
git switch --detach origin/flyway-v2
docker compose up -d --build app
```

### V3. address 컬럼 삭제

```sh
git switch --detach origin/flyway-v3
docker compose up -d --build app
```

V1, V2, V3의 **각 단계 직후** Workbench에서 아래 쿼리를 실행합니다.

```sql
SHOW COLUMNS FROM flyway_lab.members;
SELECT * FROM flyway_lab.members;
SELECT installed_rank, version, description, script, success
FROM flyway_lab.flyway_schema_history
ORDER BY installed_rank;
```

| 단계 | MySQL 컬럼 | 예제 행 | 적용된 버전 |
| --- | --- | --- | --- |
| V1 | `id`, `name`, `address` | `name = kim`, `address = Seoul` | 1 |
| V2 | `id`, `username`, `address` | `username = kim`, `address = Seoul` | 1, 2 |
| V3 | `id`, `username` | `username = kim` | 1, 2, 3 |

V2에서는 `RENAME COLUMN`으로 기존 값이 새 이름에 그대로 이어집니다. V3에서는 `DROP COLUMN`이 주소 컬럼과 데이터를 삭제합니다. Flyway는 `flyway_schema_history`를 확인하고 아직 적용되지 않은 SQL만 버전 순서대로 실행합니다. 예를 들어 V1까지 적용된 DB에서 V3 코드를 실행하면 V2와 V3가 차례로 적용됩니다. Git 브랜치는 코드 버전만 바꾸므로 이미 적용된 마이그레이션을 이전 버전으로 되돌리려면 별도 작업이 필요합니다.

## 실습 종료와 초기화

`docker compose down`으로 컨테이너를 내린 후에도 DB 데이터는 보존됩니다. **두 실습을 처음부터 다시 하고 기존 실습 데이터를 지워도 되는 경우에만** `docker compose down -v`를 실행한 뒤 `jpa-v1`부터 시작합니다.
