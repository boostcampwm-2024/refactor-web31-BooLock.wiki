![img1.daumcdn.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/5e8864c3-77c4-4482-8156-7753852c515f/img1.daumcdn.png)

## 🍀 HTTP

### ✏️ HTTP란?

HTTP(Hypertext Transfer Protocol)는 웹에서 데이터를 주고받는 서버-클라이언트 모델의 프로토콜.

쉽게 말하면 **웹 브라우저가 서버와 통신하는 규칙**

HTTP 통신 방법을 더 자세히 알아보자. 먼저 사용자가 웹사이트를 방문하면 브라우저가 웹서버로 리소스를 요청한다. 요청을 받은 웹서버는 HTML, CSS와 같은 리소스를 응답으로 돌려준다. 클라이언트의 요청과 서버의 응답 사이에는 여러 프락시 서버가 있다. 프락시 서버는 캐시를 보관하거나 보안을 위해 서버의 IP 주소를 숨기는 등 다양한 역할을 한다. 이 모든 통신은 안전하게 이뤄지기 위해 **TCP**(Transmission Control Protocol) 연결을 사용한다.

<aside>
💡

**TCP**

TCP는 데이터를 작은 조각(패킷)으로 나누어 전송하며, 각 패킷이 제대로 도착했는지 확인하고, 손실된 패킷은 다시 요청하여 재전송하는 과정을 거칩니다. 예를 들어, 사용자가 웹사이트를 로드할 때 HTML, CSS, 이미지 파일 등 모든 리소스를 정확하고 순서에 맞게 받아야 제대로 표시되는데, TCP가 이 과정을 책임집니다. 이를 통해 HTTP 통신이 끊김 없이 신뢰성 있게 작동할 수 있습니다.

</aside>

### ✏️ HTTP 요청과 응답

브라우저, 서버가 주고받는 요청과 응답의 형태를 더 자세히 알아보자.

브라우저는 아래와 같은 HTTP 요청을 서버로 보낸다. 첫줄에는 HTTP 요청 메서드, URL 경로, HTTP 프로토콜 버전 정보가 있다. 두 번째 줄부터 모두 HTTP 요청의 헤더이다. `key:value` 쌍으로 이뤄져있다. 헤더는 웹사이트 도메인의 호스트, 사용자의 브라우저, 언어  등 서버가 필요한 정보를 전달한다.

```
GET /index.html HTTP/1.1
HOST: example.com
User-Agent: Mozilla/5.0
Accept-Langauage: ko-KR
```

요청에 문제가 없다면 서버는 아래와 같은 응답을 돌려준다.  첫 줄에는 HTTP 프로토콜 버전 정보와 HTTP 상태코드가 있다. 둘째 줄부터 보이는 `key:value` 쌍은 모두 헤더이다. 응답의 헤더는 브라우저가 필요한 정보를 전달해준다.  마지막으로 응답의 Body는 브라우저가 요청한 데이터이다. 아래 예시에서는 HTML 데이터를 돌려주고 있다.

```
HTTP/1.1 200 OK
Date: Sat,  07 Oct 2025 15:59:06 GMT
Server: Apache
Content-Type: text/html

<html>
...
</html>
```

### ✏️ HTTP 요청 메소드란?

클라이언트가 서버에 어떤 작업(조회, 생성, 수정, 삭제 등)을 요청할지 지정하는 방식.

- `GET` : 서버로부터 리소스를 요청하여 데이터를 조회합니다. (읽기 전용)
- `POST` : 서버에 데이터를 전송하여 새로운 리소스를 생성합니다.
- `PUT` : 서버의 리소스를 완전히 대체(갱신)합니다.
- `DELETE` : 서버의 특정 리소스를 삭제합니다.
- `PATCH` : 서버의 리소스의 일부를 수정합니다. (부분 갱신)

다른 요청 메소드로 `HEAD` `OPTIONS` `TRACE` `CONNECT` 도 있지만, 위 5개가 CRUD 작업에 직관적으로 연결되고 REST API 표준에도 적합한 등의 이유로 주로 쓰인다.

### ✏️ HTTP와 HTTPS의 차이점

HTTP 통신에서 브라우저와 서버는 데이터를 일반 텍스트로 교환한다. HTTP는 데이터를 암호화하지 않고 전송하기 때문에 제3자가 데이터를 가로채고 읽을 수 있다. 보안을 강화하기 위해 HTTP는 HTTPS(Hyper Transfer Protocol Secure)로 확장됐다.

HTTPS는 이름에서도 알 수 있듯이 HTTP의 더 안전한 버전이다. HTTPS에서는 브라우저와 서버가 데이터를 전송하기 전에 안젆하고 암호화된 연결을 생성한다. HTTPS는 모든 요청 및 응답을 **SSL**(Secure Socket Layer) 및 **TLS**(Transport Layer Security) 프로토콜에 따라 암호화한다. 그래서 HTTPS를 사용하면 카드 정보나 비밀번호와 같은 민감한 정보를 보호할 수 있다.

<aside>
💡

**SSL vs TLS**

**SSL**은 HTTPS의 초기 암호화 표준으로 사용되었지만, 현재는 보안이 강화된 **TLS**가 주로 사용됩니다. TLS는 클라이언트와 서버 간에 암호화 키를 교환하는 **핸드셰이크 과정**을 통해 안전한 연결을 설정하고, 전송 중인 데이터를 보호합니다. 예를 들어, HTTPS로 웹사이트에 접속하면 TLS가 신용카드 번호나 로그인 정보가 중간에 가로채여도 읽을 수 없도록 암호화합니다.

</aside>

### ✏️ HTTP/0.9와 HTTP/1.0

- HTTP/0.9
    - GET 메서드만 지원.
    - HTML 파일만 읽을 수 있을 뿐, 클라이언트의 정보를 서버에 전달할 방법 X
    - HTML 파일 중에서도 텍스트만 읽을 수 있다.
    - HTTP 헤더 X, 상태 코드 X
- HTTP/1.0
    - POST 메서드 추가
    - 덕분에 클라이언트의 정보를 전달할 수 있게 됨.
    - HTML 뿐만 아니라 이미지나 동영상 등 다양한 정보를 주고받을 수 있게 됨.
    - HTTP 헤더 O, 상태 코드 O
    - 비연결성으로 인한 단기커넥션 → connection 하나당 1 Request & 1 Response 처리. 서버에 자원을 요청할 때마다 매번 새로운 연결을 해야했다.

## 🍀 HTTP 버전 1.1 → 2.0 → 3.0

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/a76dd69a-a2a0-45db-879a-c741175a842a/image.png)

![img1.daumcdn.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/553a32ad-102e-4ce7-9c05-b5ea4af95ff3/img1.daumcdn.png)

### ✏️ HTTP/1.1의 등장

![img.gif](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/0e2e289d-d2b7-47d1-b37b-a06c4791e3d2/img.gif)

- HTTP의 첫 번째 공식 표준 버전 (현재 가장 많이 쓰임)
- GET, POST 외에도 PUT과 DELETE가 생김.
- 또한, 하나의 TCP 연결을 재사용해 많은 콘텐츠를 전달할 수 있다.
- 지속 연결 (Persistent connection)
    - 지정한 timeout 동안 연속적인 요청 사이에 커넥션을 닫지 않는다. 기존 연결에 대해서 handshake 생략 가능

**파이프 라이닝 (pipelining)**

### ✏️ HTTP/2.0의 등장

![img.gif](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/16d0da70-e858-475c-8175-7d5f2c104a7e/img.gif)

- HTTP/1.1 보다 빠르고 효율적이다.

**개선점**

- Binary Framing Layer
    - 1.1 에서는 HTTP 메세지가 text로 전송되었지만, 본문은 압축이 되지만 헤더는 압축이 되지 않으며 헤더 중복값이 있다는 문제로 2.0에서는 binary frame으로 인코딩되어 전송되게 바뀌었다.
- 멀티 플렉싱 (multiplexing)
    - 하나의 커넥션에 여러 개의 스트림이 동시에 요청/응답 한다.
    - 1.1 버전은 한번에 하나의 파일만 전송이 가능하다. 비록 파이프라이닝 기술이 있지만, 여러 파일을 전송할 때 선행하는 파일의 전송이 늦어지면 HOLB(Head Of Line Blocking)이 발생. 이 문제를 해결하기 위해 2.0에서는 여러 파일을 한번에 병렬로 전송.
- Server Push
    - 2.0 에서는 클라이언트의 요청에 대해 미래에 필요할 것 같은 리소스를 똑똑하게 미리 보낼 수 있다.
    - 예를 들어 클라이언트로부터 HTML 문서를 요청하는 하나의 HTTP 메세지를 받은 서버는 그 HTML 문서가 링크하여 사용하고 있는 이미지, CSS 파일, JS 파일 등의 리소스를 스스로 파악하여 클라이언트에게 미리 push해서 미리 브라우저의 캐시에 가져다 놓는다.
- Stream Prioritization
    - 1.1 에서 파이프라이닝 이라는 혁신적인 기술이 있었지만, 우선 순위 문제 때문에 HOLB(Head Of Line Blocking)가 발생했다.  2.0 에서는 리소스간 의존관계(우선순위)를 설정하여 이런 문제를 해결하였다. (우선순위 지정 트리 사용)
- HTTP Header Data Compression
    - HTTP 1.1 에서 헤더는 아무런 압축 없이 그대로 전송되었다. 이를 개선하기 위해 HTTP 2.0에서는HTTP 메시지의 헤더를 압축하여 전송한다.

![img.gif](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/1fde3f27-e409-4c54-958b-9066a50cd457/img.gif)

- 웹 응답속도가 1.1에 비해 15~50% 향상 된다고 한다.
- 대부분의 사이트들은 HTTP 2를 지원.

**문제점**

- 여전한 TRR (Round Trip Time)
    - 개선이 되었긴 하지만, 여전히 TCP를 사용하기 때문에 Handshake의 RTT로 인한 지연 시간이 발생한다. (원초적으로 TCP로 통신하는게 문제)
- TCP 자체의 HOLB (Head Of Line Blocking)
    - 분명 HTTP 2에서 HTTP 1.1의 파이프라이닝 HOLB 문제를 멀티플렉싱(Multiplexing)을 통해 해결했다고 하였다.하지만 기본적으로 TCP는 패킷이 유실되거나 오류가 있을때 재전송하는데, 이 재전송 과정에서 패킷의 지연이 발생하면 결국 HOLB 문제가 발생된다. TCP/IP 4계층을 보면, 애플리케이션 계층(L4)에서 HTTP HOLB를 해결하였다 하더라도, 전송 계층(L3)에서의 TCP HOLB 를 해결한건 아니기 때문이다.
        
        ![img1.daumcdn.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/eb211d32-d49a-4661-872d-0afa70fdcf62/img1.daumcdn.png)
        
- 중개자 캡슐화 공격
    - HTTP 2.0은 헤더 필드의 이름과 값을 바이너리로 인코딩한다. 이를 다르게 말하면 HTTP 2.0 이 헤더 필드로 어떤 문자열이든 사용할 수 있게 해준다는 뜻이다. 그래서 이를 악용하면 HTTP 2.0 메시지를 중간의 Proxy 서버가 HTTP 1.1 메시지로 변환할 때 메시지를 불법 위조할수 있다는 위험성이 있다. 다행히 거꾸로 HTTP/1.1 메시지를 HTTP/2.0 메시지로 번역하는 과정에서는 이런 문제가 발생하지 않는다.
- 길다란 커넥션 유지로 인한 개인정보 누출 우려
    - HTTP 2.0은 기본적으로 성능을 위해 클라이언트와 서버 사이의 커넥션을 오래 유지하는 것을 염두에 두고 있다.하지만 이것은 개인 정보의 유출에 악용될 가능성이 있다. 이는 HTTP/1.1에서의 Keep-Alive도 가지고 있는 문제이기도 하다.

### ✏️ HTTP/3.0의 등장

![img1.daumcdn.jpg](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/50eba18a-9af0-4bf4-9786-c5cf316ef07a/img1.daumcdn.jpg)

2.0의 문제점을 한마디로 요약하면 TCP가 문제이다. (HTTP는 TCP 기반 위에서 동작)

3.0은 TCP에서 UDP를 개조한 QUIC 프로토콜을 채택함

**개선점**

- HOLB 현상 해결
    - 2.0 에서 리소스들을 하나의 커넥션에서 병렬적으로 보내서 HTTP 레이어의 HOLB는 해결됐지만, TCP 레이어의 HOLB문제가 여전이 있었다.
    - 즉, HTTP/2에서 스트림에서 여러가지 프레임들이 뒤 섞여 이동되게 되는데, 만일 어느 하나의 프레임에 문제가 생기면 상관없는 그 뒤의 프레임까지 영향이 가게 된다.
    - 그래서 TCP를 버려버리고 새로 QUIC 프로토콜로 구축해서 아예 스트림 자체를 독립적으로 여러개로 나누어서 처리하도록 하였다. 이를 독립 스트림이라고 한다.
    - 기존 TCP는 클라이언트와 서버 간의 세션을 설정하기 위해 핸드쉐이크가 필요하며, 인증서인 TLS도 세션이 보호되도록 자체 핸드쉐이크도 필요하다. 하지만 QUIC는 보안 세션을 설정하기 위해 한 번의 핸드쉐이크만 필요하다.
- 패킷 손실 감지에 걸리는 시간 단축
- 향상된 멀티플렉싱
- 보안 강화

아직 웹에서 많이 쓰이지는 않지만 조금씩 증가중

- 2.0 버전과의 주요 차이점은 HTTP/3이 TCP 대신 QUIC를 통해 실행된다는 점
- QUIC는 최신 인터넷의 요구에 맞게 설계된, 더 빠르고 안전한 전송 계층 프로토콜

## 🍀 Naver와 Google은 어떤 프로토콜을 쓸까?

### ✏️ Naver

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/16cb9c66-1259-4382-848f-868ee4ded57b/image.png)

- 대부분 HTTP/2.0을 사용한다.
- BUT, 검색할 때 HTTP/3.0을 사용하는 것을 확인할 수 있다.

### ✏️ Google

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/856bd172-719b-4094-aa10-642703d9a657/image.png)

- 대부분 HTTP/3.0을 사용한다.
- `chrome-extension`
- `data`

## 🍀 실제 서비스 적용기

### ✏️ 이전 상태 BooLock

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/049b8689-6e4f-4fa5-bace-a7343be54273/db5f05aa-f72e-4563-86ac-8e5ff4d5b6fc.png)

- http/1.1을 사용하는걸 볼 수 있다.

**Lighthouse에서도 2.0을 사용하라고 권장한다.** 

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/d23d6192-7fa1-43a4-bdf5-f1fca7c90a09/image.png)

### ✏️ 2.0 적용 과정

1. powershell을 킨다.
2. 밑의 순서대로 진행한다.
    1. ssh [root@223.130.163.180](mailto:root@223.130.163.180) 
    2. PW 입력
    3. 컨테이너 내부 쉘에 들어감 → sudo docker exec -it refactor-web31-boolock-frontend-1 /bin/sh
    4. Nginx의 주요 HTTP/HTTPS 설정이 들어있는 파일에 들어감 → vi /etc/nginx/conf.d/default.conf
3. 해당 파일에 HTTP/2.0 적용 코드를 추가한다.
    
    **수정 전 `default.conf`  (HTTP/1.1)**
    
    ```
    server {
        listen 80;
        server_name boolock.site;
    
        location / {
            return 301 https://$host$request_uri;
        }
    }
    
    server {
        listen 443 ssl;
        server_name boolock.site;
    
        ssl_certificate /etc/nginx/ssl/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    
        location / {
            root /usr/share/nginx/html;
            try_files $uri $uri/ /index.html;
        }
    
        location /api/ {
            proxy_pass http://backend:3000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_cache_bypass $http_upgrade;
        }
    
        add_header X-Content-Type-Options nosniff;
        add_header X-Frame-Options SAMEORIGIN;
        add_header X-XSS-Protection "1; mode=block";
    
        gzip on;
        gzip_types text/plain text/css application/json application/javascript text/xml application    gzip_min_length 256;
    }
    ```
    
    **수정 후 `default.conf`  (HTTP/2.0)**
    
    ```
    server {
        listen 80;
        server_name boolock.site;
    
        location / {
            return 301 https://$host$request_uri;
        }
    }
    
    server {
        listen 443 ssl;
        http2 on;
        server_name boolock.site;
    
        ssl_certificate /etc/nginx/ssl/fullchain.pem;
        ssl_certificate_key /etc/nginx/ssl/privkey.pem;
    
        location / {
            root /usr/share/nginx/html;
            try_files $uri $uri/ /index.html;
        }
    
        location /api/ {
            proxy_pass http://backend:3000;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_cache_bypass $http_upgrade;
        }
    
        add_header X-Content-Type-Options nosniff;
        add_header X-Frame-Options SAMEORIGIN;
        add_header X-XSS-Protection "1; mode=block";
    
        gzip on;
        gzip_types text/plain text/css application/json application/javascript text/xml application    gzip_min_length 256;
    }
    ```
    
    - `http on;` 이 한 줄만 추가됐다.
4.  Nginx 설정이 올바른지 테스트 후 재시작
    1. 테스트 → nginx -t
    2. 재시작 → nginx -s reload

### ✏️ 개선 후 (1.1 → 2.0)

**Before**

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/0c464629-d70a-4948-b9be-9959847475f9/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/93c22b2d-2782-4899-95b8-e82f021aaa2e/8d23d4f9-4af1-43c2-8748-7f6d76b3dd55.png)

**After (**유의미한 변화는 없다.)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/95fbed30-dfc8-4acd-9df8-16a3b5c633a2/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/53787a23-833d-4223-97ad-45d76b4d684c/1ef58ec0-8b29-4b88-a664-9d01dfa2565b/image.png)

**참고**

- 로컬 개발 환경에서는 HTTPS 인증서를 설정하지 않으므로 `http://`로 동작
- HTTP/2는 기본적으로 HTTPS 환경에서만 동작한다. 따라서 로컬에서는 HTTP/1.1로 동작.

**🌐 참고 링크**

- https://developer.mozilla.org/ko/docs/Web/HTTP/Overview
- https://docs.tosspayments.com/resources/glossary/http-protocol
- https://inpa.tistory.com/entry/WEB-%F0%9F%8C%90-HTTP-20-%ED%86%B5%EC%8B%A0-%EA%B8%B0%EC%88%A0-%EC%9D%B4%EC%A0%9C%EB%8A%94-%ED%99%95%EC%8B%A4%ED%9E%88-%EC%9D%B4%ED%95%B4%ED%95%98%EC%9E%90