<br>

## 기본 규칙

<br>

- 프로그램은 메모리 오버플로우, 비정상적으로 종료되면 안된다.
- Makefile 필수
- c++98 버전으로 컴파일 되어야 한다.
- c 함수 사용이 허용되지만 c++ 버전으로 사용한다 (\<string\> ❌, \<cstring\> ⭕️)
- 허용되지 않은 외부 라이브러리 사용 금지

## Mandatory

<br>

### 사용 가능 외부 함수
```
htons, htonl, ntohs, ntohl, select, poll, epoll
(epoll_create, epoll_ctl, epoll_wait), kqueue
(kqueue, kevent), socket, accept, listen, send,
recv, bind, connect, inet_addr, setsockopt,
getsockname, fcntl
```

<br>

### 실행 방법
```
# 인자가 들어오지 않은 경우 default.conf 파일을 실행한다.
./webserv [configuration file]
```

<br>

### Requirements

- `You can’t execve another web server.`<br>
- 다른 웹 서버를 실행할 수 없다. (아마 다른 웹 서버를 이용한 처리가 안된다는 뜻인듯?)
<br>

- `Your server must never block and the client can be bounced properly if necessary.`
- 서버가 차단되면 안 되며, 필요한 경우 클라이언트를 제대로 바운스 할 수 있어야 한다. (바운스 라고 한 의미를 모르겠음)
<br>

- `It must be non-blocking and use only 1 poll() (or equivalent) for all the I/O operations between the client and the server (listen included).`
- 서버가 차단되지 않아야 하며 클라이언트와 서버간의 모든 I/O 작업에 대해 1개의 poll()만 사용해야 한다. (멀티플렉싱의 fd를 의미하는듯? 아직모름)
<br>

- `poll() (or equivalent) must check read and write at the same time.`
- poll()은 읽기와 쓰기를 동시에 확인해야 한다.
<br>

- `You must never do a read or a write operation without going through poll() (or equivalent).`
- poll()을 거치지 않고 읽기 또는 쓰기 작업을 수행해서는 안된다.
<br>

- `Checking the value of errno is strictly forbidden after a read or a write operation.`
- 읽기 또는 쓰기 작업 후 errno 값을 확인할 수 없다.
<br>

- `You don’t need to use poll() (or equivalent) before reading your configuration file. Because you have to use non-blocking file descriptors, it is possible to use read/recv or write/send functions with no poll() (or equivalent), and your server wouldn’t be blocking. But it would consume more system resources. Thus, if you try to read/recv or write/send in any file descriptor without using poll() (or equivalent), your grade will be 0.`
- 구성 파일을 읽기 전에 poll()을 사용할 필요가 없다.
  - non-blocking fd를 사용해야 하므로, poll() 없이 읽기/복구 또는 쓰기/전송 기능을 사용할 수 있고 서버가 차단되지 않는다.
  - 그러나 시스템 리소스를 더 많이 소비할 수 있다.
  - 따라서 poll을 사용하지 않고 fd를 읽기/복구 하거나 쓰기/전송하려 하면 0점이다.
<br>

- `You can use every macro and define like FD_SET, FD_CLR, FD_ISSET, FD_ZERO (understanding what and how they do it is very useful).`
- 모든 매크로를 사용할 수 있고 FD_SET, FD_CLR, FD_ISSET, FD_ZERO와 같은 매크로를 정의할 수 있다.
  - 이러한 매크로가 무엇을 어떻게 수행하는지 이해하는 것이 유용할 것이다.
<br>

- `A request to your server should never hang forever.`
- 서버에 대한 요청이 절대 중단 되어서는 안된다.
<br>

- `Your server must be compatible with the web browser of your choice.`
- 서버가 선택한 웹 브라우저와 호환되어야 한다. (크롬이나 사파리 등 브라우저에서 정상 작동되어야 한다 라고 해석하면 될 듯)
<br>

- `We will consider that NGINX is HTTP 1.1 compliant and may be used to compare headers and answer behaviors.`
- Nginx는 HTTP 1.1을 준수하며 헤더를 비교하고 동작에 응답하는데 사용될 수 있는 것을 고려해야 한다. (nginx 따라 만들라는 의미로 해석함)
<br>

- `Your HTTP response status codes must be accurate.`
- HTTP 응답 상태 코드가 정확해야 한다. (표준 응답 상태 코드 참고하면 될듯)
<br>

- `You server must have default error pages if none are provided.`
- 제공된 오류 페이지가 없다면 기본 에러 페이지를 제공해야 한다. (어디서 제공되는지는 모르겠지만 그냥 기본 페이지 제공하면 될 듯)
<br>

- `You can’t use fork for something else than CGI (like PHP, or Python, and so forth).`
- fork를 통한 프로세스 생성은 CGI를 제외하고 금지된다.
<br>

- `You must be able to serve a fully static website.`
- 완전 정적인 웹사이트를 제공해야 한다.
<br>

- `Clients must be able to upload files.`
- 클라이언트가 파일 업로드를 할 수 있다. (form-data 사용해 파일 파싱 구현해야 할 듯)
<br>

- `You need at least GET, POST, and DELETE methods.`
- 적어도 GET, POST, DELETE 메소드가 구현되어야 한다. (추가로 구현 해도 되는 듯)
<br>

- `Stress tests your server. It must stay available at all cost.`
- 부하 테스트를 진행해야 한다. (평가표 보니 1000번의 GET 요청 시 99.5% 정도 성공해야 함)
<br>

- `Your server must be able to listen to multiple ports (see Configuration file).`
- 서버가 여러 포트를 수신할 수 있어야 한다. (설정 파일 참조)
<br>

## For MacOS only

<br>

```
Since MacOS doesn’t implement write() the same way as other Unix
OSes, you are allowed to use fcntl().
You must use file descriptors in non-blocking mode in order to get a
behavior similar to the one of other Unix OSes.
```
MacOS를 사용할 경우 MacOS는 다른 Unix와 같은 방식으로 write()를 구현하지 않으므로 fcntl()을 사용할 수 있다.<br>
다른 Unix와 유사한 동작을 수행하려면 non-blocking mode에서 fd를 사용해야 한다.<br>

<br>

`fcntl(fd, F_SETFL, O_NONBLOCK);`<br>
위와 같은 file flag만 사용 가능하다.<br>

<br>

## Configuration file

<br>

```
💡 Nginx 설정 파일의 'server' 부분에서 영감을 얻을 수 있다.
```

<br>

- `Choose the port and host of each ’server’.`
- 각 '서버'의 포트와 호스트를 선택할 수 있어야 한다.
<br>

- `Setup the server_names or not.`
- server_names를 설정할 지 여부를 지정 할 수 있어야 한다.
<br>

- `The first server for a host:port will be the default for this host:port (that means it will answer to all the requests that don’t belong to an other server).`
- host:port의 첫 번째 서버는 이 host:port의 기본 서버가 된다. 즉, 다른 서버에 속하지 않는 모든 요청에 응답한다.
<br>

- `Setup default error pages.`
- 기본 오류 페이지를 설정할 수 있어야 한다.

- `Limit client body size.`
- 클라이언트 본문 크기를 제한할 수 있어야 한다.

- 다음 규칙/구성 중 하나 이상을 사용하여 라우트를 설정한다. (경로에는 정규표현식을 사용하지 않는다.)
  - 라우트에 대해 허용되는 HTTP 메서드 목록 정의
  - 파일을 검색해야하는 디렉토리 or 파일 정의<br>(예를들어 url /kapouet의 루트가 /tmp/www 로 되어있으면, url /kapouet/pouic/toto/pouet 는 /tmp/www/pouic/toto/pouet 이다.)
  - 디렉토리 목록 켜기, 끄기
  - 요청이 디렉토리일 경우 응답할 default 파일 정의
  - 특정 파일 확장자에 기반한 CGI 실행 (예를들면 .php)
    - CGI가 뭔지 궁금한가요? https://en.wikipedia.org/wiki/Common_Gateway_Interface로
    - cgi를 직접 호출하지 않기 때문에 전체 경로로 PATH_INFO를 사용해야 한다.
    - chunked 요청의 경우 서버에서 해당 요청을 unchunked 해야하며 CGI는 EOF를 body의 끝으로 예상한다.
    - CGI의 출력도 마찬가지로 CGI에서 content_length가 반환되지 않는 경우, EOF는 반환된 데이터의 끝을 의미한다.
    - 프로그램은 다음 [메타 변수meta variables](https://yeosong1.github.io/%EB%A9%94%ED%83%80%EB%B3%80%EC%88%98)를 설정해야한다.
      - AUTH_TYPE
      - CONTENT_LENGTH
      - CONTENT_TYPE
      - GATEWAY_INTERFACE
      - PATH_INFO
      - PATH_TRANSLATED
      - QUERY_STRING
      - REMOTE_ADDR
      - REMOTE_IDENT
      - REMOTE_USER
      - REQUEST_METHOD
      - REQUEST_URI
      - SCRIPT_NAME
      - SERVER_NAME
      - SERVER_PORT
      - SERVER_PROTOCOL
      - SERVER_SOFTWARE
    - 프로그램은 첫 번째 인수에 요청된 파일로 cgi를 호출해야 한다.
    - cgi는 상대 경로 파일 액세스를 위한 올바른 디렉토리에서 실행되어야 한다.
    - 서버가 php-cgi와 함께 작동해야 한다.
  - 라우트가 업로드 된 파일들을 수락하고, save되어야할 곳에 configure 할 수 있도록 해야 한다.

<br>

## Bonus

<br>

- 쿠키와 세션 관리 지원
- 다중 CGI 처리

<br>