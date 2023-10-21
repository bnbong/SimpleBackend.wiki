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