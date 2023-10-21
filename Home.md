인프라 서비스에 사용되는 명령어 및 팁을 정리해두는 목적으로 작성된 wiki 페이지 입니다.

# Infrastructure Service Config Files

* ./fluentd/conf/fluent.conf : fluentd 설정 파일, ELK Stack의  logstash역할을 수행함.
* ./es/elasticsearch.yml : 엘라스틱 서치 설정 파일
* ./kibana/kibana.yml : kibana 설정파일

***비밀번호 및 계정정보는 주석처리 되어있음. 초기 설정(비밀번호 생성)이후 해당 계정을 이용해야하니 반드시 주석으로만 해놓고 변경하지 말 것***

기타 포트 설정 및 도커 볼륨은 자율적으로 조정

추가로 엘라스틱서치의 'mem_limit: 1024m' 가 있는데, 서버 성능이 괜찮다면 옵션을 더 크게 줘야함. 통상적으로 시스템의 50% 까지 (최대 32GB) 까지도 주는편.

# Docker Compose File

## :24224: connect: connection refused 에러가 났을 경우,

로그 드라이버로 fluentd를 물리는 부분이 각 컨테이너 logging 파트에 정의되어 있는데,

```bash
    logging:
      driver: "fluentd"
      options:
        fluentd-address: "localhost:24224"
        fluentd-async-connect: "true"  # fluentd option
```

상단에서 강조 표시한 `fluentd-async-connect: "true"` 옵션을 줘야 `Error response from daemon: failed to create task for container: failed to initialize logging driver: dial tcp [::1]:24224: connect: connection refused` 오류가 나지 않는다.

만약 해당 옵션을 주지 않는다면 EFK stack container을 제외한 fluentd logging driver을 쓰는 컨테이너가 모두 죽어버린다.

## Nginx network

Nginx Proxy Manager(NPM)가 jenkins, kibana, heimdall 등의 유틸리티 서비스에 프록시를 줄 수 있도록 같은 네트워크로 묶어서 정의했다.