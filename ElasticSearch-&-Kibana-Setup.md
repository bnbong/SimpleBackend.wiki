# 초기 설정
docker compose up 명령어로 elasticsearch container을 up 했다면,

```bash
docker exec -it [elasticsearch container uid] bash
```

## 비밀번호 변경

```bash
# 자신이 직접 비밀번호를 입력
elasticsearch-setup-passwords interactive

# 자동으로 비밀번호 생성
elasticsearch-setup-passwords auto
```

만약, 자동으로 비밀번호를 생성하게 옵션을 걸었다면 이때 출력된 내용을 비밀번호를 반드시 적어 놓기.

## fluentd.conf 파일 변경

비밀번호 설정을 마쳤다면,

fluentd.conf 파일 중간에 주석 처리했던 부분의 주석을 풀고 계정 정보 입력 후 다시 컨테이너를 빌드.

우선 docker compose down 시키기

````bash
docker compose down
````

이제 생성된 비밀번호를 fluentd와 kibana에 적용함.

./fluentd/conf/fluent.conf line 17~18
```
    host efk-elasticsearch
    # user elastic
    # password <password>
    port 9200
    logstash_format true
```

주석해제하고 elastic 계정 암호 입력

./kibana/kibana.yml line 6~ 7

```
# elasticsearch.username: "kibana"
# elasticsearch.password: "<here_your_password>"
```

주석해제하고 kibana 계정 비밀번호 입력

```bash
docker compose up -d
```

다시 compose 설정하기

# Kibana 설정

kibana 접속시 계정 정보를 입력하라고 나오는데, 이때 입력해야할 정보는 kibana 계정이 아닌, fluentd설정 파일에 사용했던 elastic 계정 임.

이후 인덱스 패턴 관련 설정을 아래 설정을 참고하여 설정하면 됨. (해당 페이지와는 셋팅이 다르니 주의. 인덱스 패턴만 보기)

https://velog.io/@seokbin/EFK-Kubernetes-Logging-Stack-%EC%84%A4%EC%B9%981

데이터 생명주기는 elasticsearch의 ilm 이라는걸 통해 수명주기를 관리 할 수 있음. 구글링하여 적용하면 됨.

## Kibana 페이지 오류

만약 다음과 같은 오류 페이지가 렌더링 되었다면,

```
error: definition of plugin "runtimefields" not found and may have failed to load.

...(js 코드 관련 문제가 있다 ~ 라는 error stack trace)
```

브라우저 캐시 데이터를 삭제한 후 새로고침하면 해결된다.