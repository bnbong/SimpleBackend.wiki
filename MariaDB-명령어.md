1. Root 계정으로 MariaDB 접속

```bash
sudo mariadb -u root
```

2. DB 생성

```sql
create database [DB 이름];
```

3. DB 권한 부여

```sql
GRANT ALL PRIVILEGES ON [DB 이름].* TO '[유저]'@'[호스트]' IDENTIFIED BY 'your_password_here';
FLUSH PRIVILEGES;
```

4. 권한 확인

```sql
SHOW GRANTS FOR ‘[유저]’@’[호스트]’;
```