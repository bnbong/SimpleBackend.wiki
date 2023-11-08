# DB 접속 관련
1. Root 계정으로 MariaDB 접속

```bash
sudo mariadb -u root
```

2. MariaDB 접속 해제

```bash
exit
```

3. 특정 Database 접속

```bash
use [DATABASE 이름]
```

# DB 입출력 관련
1. DB 생성

```sql
create database [DB 이름];
```

2. DB 권한 부여

```sql
GRANT ALL PRIVILEGES ON [DB 이름].* TO '[유저]'@'[호스트]' IDENTIFIED BY 'your_password_here';
FLUSH PRIVILEGES;
```

3. 권한 확인

```sql
SHOW GRANTS FOR ‘[유저]’@’[호스트]’;
```

4. 테이블 확인

```sql
SHOW TABLES;
```

# Database 복구
1. 백업 파일을 컨테이너 내부로 복사
```
docker cp backups/mariadb/backup.sql {MariaDB 컨테이너이름}:/tmp/backup.sql
```

2. MariaDB 컨테이너 접속
```
docker exec -it {MariaDB 컨테이너이름} bash
```

3. 데이터베이스 복원
```
mysql -u ${MYSQL_USER} -p${MYSQL_PASSWORD} ${MYSQL_DATABASE} < /tmp/backup.sql
```
