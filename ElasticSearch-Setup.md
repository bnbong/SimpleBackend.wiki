# 초기 설정
docker compose up 명령어로 elasticsearch container을 up 했다면,

```bash
docker exec -it [elasticsearch container uid] bash
```

## 비밀번호 변경

```bash
elasticsearch-setup-passwords interactive
```

## fluentd.conf 파일 변경

비밀번호 설정을 마쳤다면,
fluentd.conf 파일 중간에 주석 처리했던 부분의 주석을 풀고 계정 정보 입력 후 다시 컨테이너를 빌드.