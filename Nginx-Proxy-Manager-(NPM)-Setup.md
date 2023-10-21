# 초기 설정
## Container Up

```bash
docker compose up
```

모든 container가 up 된 것을 확인.

## NPM page 접속

[hostname]:80/ url로 접속하여 npm 페이지가 렌더링 된 것을 확인 후,

[hostname]:81/ url로 접속.

초기 계정 정보
 - Email: admin@example.com
 - PW: changeme

페이지 안내에 따라 초기 계정 정보를 변경한다.

# Proxy to Docker Container

1. 새 프록시 호스트 추가:

 - 대시보드에서 '프록시 호스트'를 선택하고 상단 오른쪽의 '추가' 버튼을 클릭합니다.
 - '도메인 이름'에 도메인 또는 서브도메인을 입력합니다. 예를 들어, Kibana에 접근하기 위해 kibana.your-domain.com을 사용할 수 있습니다.
 - '스킴'을 http로, '전달 호스트'를 컨테이너 이름으로 (예: kibana) 설정하고, '전달 포트'를 해당 서비스의 포트로 설정합니다 (Kibana의 경우 기본 포트는 5601입니다).
 - 필요한 경우 SSL/TLS 인증서를 설정할 수 있습니다. Nginx Proxy Manager는 Let's Encrypt를 통한 무료 인증서 발급 기능을 제공하므로 간편하게 SSL 설정이 가능합니다.

2. 반복: 위의 과정을 다른 컨테이너들에 대해서도 반복합니다.

3. 도메인 DNS 설정: 사용하는 도메인 또는 서브도메인의 DNS 설정을 검토하여, 해당 도메인이 Nginx Proxy Manager가 실행되는 서버의 IP 주소를 가리키도록 설정합니다.

4. 테스트: 설정한 도메인 또는 서브도메인으로 접근하여 연결이 잘 이루어지는지 확인합니다.