<br>

```
```

`기능`<br>

<br>

`인자`<br>

<br>

`반환값`<br>

<br>

`부가 설명`<br>

`webserv`<br>
select, epoll(epoll_create, epoll_ctl, epoll_wait)<br>

<br>

`irc`<br>
getprotobyname, gethostbyname, getaddrinfo, freeaddrinfo, inet_ntoa, signal, lseek, fstat<br>

<br>

`inner func`<br>
socket, setsockopt, getsockname, bind,<br>
connect, listen, accept, inet_addr, send, recv, fcntl, poll (or equivalent)<br>

<br>

## htons(), htonl(), ntohs(), ntohl()

<br>

```
htons() - "Host to Network Short"
htonl() - "Host to Network Long"
ntohs() - "Network to Host Short"
ntohl() - "Network to Host Long"
```

데이터는 바이트 단위로 저장되지만 저장되는 방식에 있어서 CPU마다 차이가 발생하게 된다.<br>
예를 들어 4바이트 크기의 int자료를 저장한다고 했을 때 어떤 CPU는 가장 낮은 바이트부터 저장을 하는가 하면, 어떤 CPU는 가장 높은 바이트 부터 데이터를 저장하기도 한다. 전자를 Little Endian방식, 후자를 Big Endian방식 이라고 한다.<br>
위 함수들은 소켓을 통해 다른 기종 간에 데이터를 송수신할 때, Host System의 Byte Order에 맞게 데이터를 변환해 주기 위해 사용된다.<br>
반드시 네트워크에 데이터를 보내기 전에 네이트워크 바이트 순서로 바꿔서 보낸다.<br>

### htonl()

<br>

```
#include <netinet/in.h>
unsigned long htonl(unsigned long);
```

`기능`<br>
htonl 함수는 32비트의 Host-Byte-Order(Little Endian)로부터 TCP/IP에서 사용되는 Network-Byte-Order로 변환하는 함수이다.<br>
SOCKADDR_IN 구조체에 저장되기 전에 32비트로 처리되는 IP Address를 Network-Byte-Order로 변환하는데 주로 사용된다.<br>

<br>

`인자`<br>
Host-Byte-Order로 이루어진 32비트 정수 값<br>

<br>

`반환값`<br>
htonl 함수는 항상 TCP/IP에서 사용되는 Network-Byte-Order(Big Endian) 값을 리턴한다.<br>

<br>

`부가 설명`<br>
htonl 함수는 Host-Byte-Order(Little Endian)인 32비트 정수를 입력으로 TCP/IP 네트워크에서 사용되는 Network-Byte-Order(Big Endian)인 32비트 정수 값을 리턴하는 함수이다.<br>

<br>

### ntohl()

<br>

```
#include <netinet/in.h>
unsigned long ntohl(unsigned long);<br>
```

`기능`<br>
ntohl 함수는 32비트에 대한 TCP/IP Network-Byte-Order(Big Endian)를 Host-Byte-Order(Little Endian)로 변환한다.<br>

<br>

`인자`<br>
TCP/IP에서 사용되는 Network-Byte-order인 32비트 정수 값<br>

<br>

`반환값`<br>
ntohl 함수는 항상 Host-Byte-Order 값을 리턴한다. 만약 입력 매개 변수가 이미 Host-Byte-Order라면 아무런 연산도 일어나지 않는다.<br>

<br>

`부가 설명`<br>
ntohl 함수는 TCP/IP Network-Byte-Order(Big Endian)인 32비트 정수 값을 입력으로 Host-Byte-Order(Little Endian)인 32비트 정수 값을 리턴하는 함수이다.<br>

<br>

#### 📚 참고자료
- [htons(), htonl(), ntohs(), ntohl()](https://limjunho.github.io/2021/05/10/htons.html)

<br>

## socket(), setsockopt(), getsockopt()

<br>

### socket()

<br>

```
#include <sys/types.h> or <sys/socket.h>
int socket(int domain, int type, int protocol);
```

`기능`<br>
소켓을 만들어 주는 함수<br>

<br>

`인자`<br>
**domain** - 어떤 영역(인터넷인지 같은 시스템내의 프로세스인지)에서 통신할 것인지에 대한 영역을 지정해 준다. 프로토콜 family를 지정해 준다.<br>
> AF_UNIX(프로토콜 내부에서), AF_INET(IPv4), AF_INET6(IPv6)

**type** - 어떤 타입의 프로토콜을 사용할 것인지에 대해 설정한다.<br>
> SOCK_STREAM(TCP), SOCK_DGRAM(UDP), SOCK_RAW(사용자 정의)

**protocol** - 어떤 프로토콜인지 값을 결정한다.<br>
> 0을 사용해도 되고, IPPROTO_TCP(TCP 일때), IPPROTO_UDP(UDP 일때)

<br>

`반환값`<br>
해당 소켓을 가리키는 소켓 디스크립터(socket descriptor)를 반환한다. 파일 디스크립터와 비슷하며 -1 이 반환되면 소켓 생성 실패, 0 이상의 값이 나오면 socket descriptor 반환이 된다.<br>
> 소켓을 통해 통신하는 방식은 일종에 파일에 쓰고 읽는 방식이라 소켓 디스크립터도 파일 디스크립터와 같다고 보면 된다.

<br>

#### 📚 참고자료
- [C언어 소켓 생성 함수 socket()](https://badayak.com/entry/C%EC%96%B8%EC%96%B4-%EC%86%8C%EC%BC%93-%EC%83%9D%EC%84%B1-%ED%95%A8%EC%88%98-socket)

<br>

### setsockopt(), getsockopt()

<br>

```
#include <sys/socket.h>
int getsockopt(int sockfd, int level, int optname, void *optval, socklen_t *optlen);
int setsockopt(int sockfd, int level, int optname, const void *optval, socklen_t optlen);
```

<br>

`기능`<br>
통신이 하나의 서버에 하나의 클라이언트로만 이뤄지는것이 아니고, 하나의 트랜젝션만 발생하는게 아니기 때문에 네트워크 환경을 모두 예측하기 힘들다.<br>
기본적으로 다 설정이 되어있지만 소켓의 세부적인 설정이 필요할 때 사용한다.<br>
<br>

`인자`<br>

**sock** - 옵션 확인을 위한 소켓의 fd 전달<br>

<br>

**level** - 확인(getsockopt)또는 변경(setsockopt)할 옵션의 프로토콜 레벨 전달<br>

<br>

**optname** - 확인 또는 변경할 옵션의 이름 전달<br>

<br>

**optval** - 확인결과의 저장을 위한 버퍼의 주소 값 전달<br>

<br>

**optlen**
- getsockopt: 네 번째 매개변수 optval로 전달된 주소 값의 버퍼 크기를 담고 있는 변수의 주소 값 전달, 함수 호출이 완료되면 이 변수에는 네 번째 인자를 통해 반환된 옵션 정보의 크기가 바이트 단위로 계산되어 저장된다.
- setsockopt: 네 번째 매개변수 optval로 전달된 옵션 정보의 바이트 단위 크기 전달
> getsockopt의 경우 포인터 값을 매개변수로 받고, setsockopt의 경우 타입이 socklen_t*가 아닌 socklen_t를 받는다.

<br>

`반환값`<br>
성공시 0, 실패 시 -1 반환

<br>

#### 📚 참고자료
- [소켓옵션 상세설명, 세부옵션 설정, 소켓 버퍼](https://jhnyang.tistory.com/262)

<br>

## connect(), listen(), bind(), accept()

<br>

### connect()

<br>

```

```

`기능`<br>

<br>

`인자`<br>

<br>

`반환값`<br>

<br>

`부가 설명`<br>
