API서버를 구축한다면, 내가 만든 API가 동작하는지 확인을 해봐야 하겠죠? 확인하는 방법이야 여러가지가 있겠지만 cURL로도 확인할 수 있습니다. cURL이 어디서 시작되었으며, 어떻게 사용하는지 알아봅시다.

[https://ko.wikipedia.org/wiki/CURL](https://ko.wikipedia.org/wiki/CURL) 을 읽어보면 cURL은 1997년에 만들어졌고, 다양한 통신프로토콜을 지원하며 URL로 할 수 있는 모든 것을  CLI로 할 수 있다고 합니다. cURL에서 c는 client의 줄임말입니다. 또한 cURL은 자유 소프트웨어 라이선스로 오픈소스입니다.

- 공식 홈페이지: [https://curl.se/](https://curl.se/)
- 저장소 링크: [https://github.com/curl/curl/](https://github.com/curl/curl/)

# 설치 및 삭제

간단하게 패키지 관리 프로그램으로 설치가 가능합니다.

```jsx
apt-get install curl
```

# 기본적인 사용 방법

아주 간단한 사용방법은 `curl <url>`입니다. 해당 URL에 GET요청을 해, HTML을 수신합니다.

```bash
curl [options...] <url>
```

# 옵션

### -X

어떤 HTTP METHOD로 서버에 메시지를 보낼지 선택하는 옵션입니다.

```bash
curl -X GET 'http://www.google.com
```

### -H

메시지의 헤더를 설정할 수 있습니다.

```bash
curl -H "Content-Type: application/json"
```

### -d

POST로 서버에 요청할 시, body의 내용을 추가할 때 사용하는 옵션입니다.

```bash
curl \
-H "Content-Type: application/json" \
-d '{"googleId":"123", "title":"mki"}' \
-X POST 'http://www.naver.com'
```

# 참고 링크

[https://shutcoding.tistory.com/23](https://shutcoding.tistory.com/23)

[https://ohgyun.com/489](https://ohgyun.com/489)