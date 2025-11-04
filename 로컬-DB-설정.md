# 1. PowerShell, WSL 등 접속 
<br/>



# 2. PostgreSQL 관리자 계정(postgres)으로 접속
```
psql -U postgres
```
(비밀번호 입력 프롬프트가 나타나면 관리자 비밀번호 입력)

# 3. 'concertune' 유저 생성 및 비밀번호 설정
```
CREATE USER concertune WITH PASSWORD 'password';
```

# 4. 'concertune' 데이터베이스 생성 및 소유자 지정
```
CREATE DATABASE concertune OWNER concertune;
```
# 5. PostgreSQL 쉘 종료
```
\q
```
