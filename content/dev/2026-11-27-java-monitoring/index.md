---
title: "호다닥 톺아보는 JAVA application 모니터링"
tags:
  - Programming
  - Monitoring
date: 2026-11-27T13:00:00+09:00
---

## Overview 
IT종사자라면 들어보지 않았을수가 없는 그 이름.. JAVA...  
객체지향언어이고, 개발공부할때 한번쯤은 공부해봤고 정말 많은 기업들이 사용하고 있으며 아직도 높은 시장점유율을 가지고 있는 프로그래밍언어입니다.  

이번 포스팅에서는 JAVA application을 모니터링하려면 어떻게 해야하는지, 어떤 지표들을 눈여겨봐야하는지에 대해서 살펴보겠습니다.  

## Java 동작 원리
Java는 객체지향 프로그래밍 언어입니다. JAVA로 작성된 프로그램은 JVM(Java Virtual Machine)위에서 운영체제와 관계없이 실행될 수 있는데요.  

Java 모니터링으로 넘어가기 이전에, Java로 작성된 프로그램은 시스템에서 어떤식으로 동작하는지 간략하게 살펴보겠습니다.  

Java application은 **JVM(Java Virtual Machine)** 위에서 동작하죠.  
**JVM**은 **Java** Virtual Machine이지만, Java를 모릅니다. 특정 바이너리 형식인 `class`파일 형식만 알고 있습니다. `class`파일 안에는 jvm명령어와 심볼테이블 등이 있어 JVM은 이를 실행시키는 것 뿐이죠.  
그래서 유효한 `class`파일 형식으로 컴파일 할 수 있는 모든 언어는 JVM에서 실행될 수 있습니다.  

JVM은 java application을 실행할 때 OS로부터 메모리공간을 할당받아 여러 데이터를 저장하게 되는데요.  
그 공간을 **Runtime Data Area**라고 부릅니다.   

![](https://raw.githubusercontent.com/GRuuuuu/hololy-img-repo/refs/heads/main/2026/2026-11-27-java-monitoring/2.png)  

작업을 수행하는 하나의 실행흐름인 Thread들이 공유하는 영역이 있고, Thread 별로 독립적으로 생성되는 영역으로 나뉘는데요.  

**Thread별 독립적인 영역 :**  
- `PC Register` : 현재 실행중인 jvm명령의 주소를 기억함, 하나의 바이트코드 명령이 실행되고 나면 다음 실행해야하는 주소로 갱신
- `JVM Stack` : Thread에서 java method를 호출할 때마다, 새로운 stack frame이 생성되어 JVM stack에 push되고 method 수행이 종료되면 pop
- `Native Method Stack` : Java가 아닌 c나 c++등 다른 언어로 작성된 method를 실행할 때 사용되는 메모리 영역

**모든 Thread가 공유하는 영역 :**  
- `Heap` : `new`연산자로 생성된 모든 클래스의 인스턴스와 배열이 저장됨. 더이상 사용되지 않으면 GC(Garbage Collector)가 정리함
- `Method Area` : `.class`파일들을 읽어 클래스와 인터페이스들의 메타데이터와 코드를 저장하는 공간

이렇게 JVM이 시작되면 heap과 method영역이 생성되고, PC register와 JVM stack등은 각 thread가 생성될 때 만들어지게 됩니다.  

그러고나면 class loader가 그 이름에 해당하는 클래스의 정의를 찾아서 JVM에 제공하고,   

linking단계에서 클래스의 유효성을 검증, 필요한 클래스와 필드, method의 참조를 연결하게 됩니다.  

그러고는 main()을 호출해 Application이 시작되는 것이죠.  

## 봐야할 중요한 지표들
이제 Java application이 어떤식으로 시스템에서 동작하게 되는지 알아봤으니, Java application을 모니터링할 때 중요하게 여기는 핵심 지표들에 대해서 알아보겠습니다.  

뭉뚱그려서 Java application이라고 했지만, 여러 종류가 있죠.  

예를 들어 주문, 로그인, 조회 등의 **비즈니스 로직**을 실행하는 Java application이라면 주문요청이 성공했는지, 조회가 느리지는 않은지 보고싶을 것이고  

application코드를 받아 실행하는 미들웨어인 WAS라면 Thread, Connection, Session 등의 실행자원을 관리하는 것이 주요하게 여겨질 것입니다.  

Java가 실행되는 JVM에서는 Java 바이트코드에 대한 실행, 객체 메모리 관리, GC 등을 봐야겠지요.  

### Application에서 봐야할 공통지표
> 참고 : [SRE Google](https://sre.google/sre-book/monitoring-distributed-systems/)   

골든시그널은 Google SRE에서 제시한 개념으로, 서비스의 상태와 성능을 파악하기 위한 핵심지표입니다.  

- `Latency` : 요청을 처리하는데 걸리는 시간
- `Traffic` : 초당 요청수, 쿼리수 등 시스템에 가해지는 수요와 부하의 정도
- `Error` : 실패한 요청의 비율
- `Saturation` : CPU, Memory, Disk 등 시스템 자원이 얼마나 한계에 가까워졌는지

### JVM에서 중점적으로 봐야하는 지표들
Application이 실행되는 JVM에서는 Thread의 상태와 Thread 가 사용하는 Heap과 메모리 등을 확인해봐야합니다.  

- **Heap의 사용률** : 객체가 저장되는 공간인 Heap의 사용률을 통해 메모리 부족 확인
- **GC이후 남는 메모리** : GC이후에도 유지되는 메모리의 추세를 보고 캐시같은 일시적 증가인지, 계속 유지되는지 확인
- **GC정지시간/빈도** : 얼마나 자주, 오래 멈추는지를 통해 application의 지연과 연관성이 있는지, 처리량이 감소했는지 확인
- **Thread수와 상태** : Thread의 증가율과 lock대기등을 통해 이상징후를 찾고, 교착상태는 Thread dump에서 서로의 lock을 기다리는 순환관계를 확인
- **JVM 프로세스의 CPU** : CPU사용률을 통해 부하 확인

이외에도 워크로드에 따라 주요하게 봐야하는 지표들이 있습니다.  

### WAS(Web Application Server)에서의 중요한 지표
WAS는 요청을 받아서 Application을 실행하고, Thread나 Connection, Session등의 실행 자원들을 관리합니다.(또한 WAS도 JVM에서 실행되는 프로그램이죠.)   

그래서 WAS를 모니터링할때에는 요청을 맡을 작업자가 있는지, 그 작업자가 필요한 자원을 얻을 수 있는 상태인지 파악하는 것이 중요합니다.  

- **최대 Thread 수** : 요청 처리의 한도를 알 수 있음
- **Busy/Active Thread 수** : 작업중인 Thread 수를 통해 현재 점유 정도 확인
    - WAS 요청 처리 pool의 현재 Thread수
    - WAS busy Thread수
    - 현재 처리중인 HTTP 요청 수
    - 열린 TCP연결 수
- **작업 대기열 길이** : 작업자 배정을 받지 못하고 기다리는 job의 수를 통해 현재의 부하정도가 처리능력을 초과하는지 확인 가능
- **대기시간** : 작업자가 배정될 때까지 기다린 시간
- **장시간 처리중인 요청** : 오래 끝나지 않는 요청이나 작업리스트 -> DB, 외부API, lock 대기 여부

### DB를 사용하는 Application이라면
DB의 Connection pool은 DB Connection을 미리 만들거나, 재사용하면서 필요한 작업에 빌려주는 역할을 합니다.  

- **Active** : 현재 사용중인 Connection 수
    - Active Connection 수 != 현재 실행중인 SQL수
    - application이 Connection을 사용하면서 다른 작업을 하거나 트랜잭션을 유지하는 동안에도 Connection이 점유될 수 있기 때문
- **Idle** : pool에 반환되어 바로 사용할 수 있는 Connection 수
- **Maximum** : 최대 허용 Connection 수
- **Pending/Waiting** : Connection을 빌리기 위해 대기하는 작업 수
- **획득 대기시간** : Connection을 빌리는데 걸리는 시간, SQL 실행 전 발생하는 지연
    - Connection을 빌리는데 걸리는 시간과, SQL 실행시간은 다름. 어디에서 지연이 발생하는지 파악하는 것이 중요
- **획득 타임아웃** : 제한시간내에 Connection을 얻지 못한 횟수

>DB Connection pool은 구성에 따라 WAS가 관리할 수도, Application Framework에서 자체적으로 관리할 수도 있습니다. 예를 들어서 springboot에서는 자체 HikariCP풀을 만들어서 관리하게 됩니다.  
>그래서 WAS에다가 war를 두개 올려도 JVM heap은 공유하면서 DB Connection pool은 Application별로 따로 가져갈 수 있습니다.  

**만약 DB Connection pool의 대기량이 증가한다면**    
- SQL이나 DB lock 대기가 길어졌는지
- DB 트랜잭션이 오래 유지되는지
- Connection 반환이 늦거나 누락되는지
- Connection 생성&검증이 실패하는지
- 실제 부하에 비해 pool이 작은지

등을 살펴보아야 합니다.  

**그럼 이런 지표들을 어떻게 수집할 수 있을까요?**  

## JMX(Java Management eXtensions)
Java에서는 실행중인 Java application 및 JVM을 모니터링하고 관리하기 위한 Java 표준 기술 API를 제공하고 있습니다.  

**JMX(Java Management eXtensions)** 라고 부르고, 이를 통해 Java 서버 내부의 상태를 외부 도구를 통해 실시간 모니터링할 수 있게됩니다.  

![](https://raw.githubusercontent.com/GRuuuuu/hololy-img-repo/refs/heads/main/2026/2026-11-27-java-monitoring/3.png)  
> 출처 : https://docs.oracle.com/javase/8/docs/technotes/guides/jmx/JMX_1_4_specification.pdf

세개의 계층으로 나뉘어져 있습니다.  

- **Instrumentation Level(계측)** : JMX로 관리할 수 있는 리소스. 리소스는 application, 서비스, 장치, 사용자 등이 될 수 있으며, 이러한 리소스의 계측은 하나 이상의 `MBean`이 담당
- **Agent Level** : Instrumentation level 객체의 컨트롤러. `MBean server`와 `MBean`을 다루기위한 `agent service`들로 구성됨
    - `Agent service` : MBean 서버에 등록된 Mbean관리 기능을 실행할 수 있는 객체
- **Distributed Services Level** : JMX관리자를 구현하는데 필요한 인터페이스를 제공. JMX agent나 Mbean의 의미를 HTML이나 SNMP로 연결하여 대시보드등의 형태로 표현 가능

JMX로 application을 계측하려면 `MBean`이라는 것이 필요한데 이건 대체 뭘까요?   

### MBean이란
**MBean(Managed Bean)** 은 리소스의 상태와 관리 기능을 JMX로 공개하는 자바 객체입니다.  
구조가 쉽게 설계되어있기 때문에 개발자는 복잡한 관리시스템을 익히지 않고도 표준방식으로 설계할 수 있습니다.  

예를 들어, 주문을 처리하는 클래스가 있다고 해봅시다. 
~~~java
//OrderService.java
public class OrderService {
    int orderCount;
    public void processOrder() {
        // 주문을 처리하는 어떤 비즈니스 로직
    }
    public int getCount() {
        // 주문횟수 출력
    }
    public void resetCount(){
        //주문횟수 초기화 로직
    }
}
~~~

JMX에 공개할 항목을 인터페이스로 정의하고,  
~~~java
//OrderStatsMBean.java
public interface OrderStatsMBean {
    int getCount();
    void resetCount();
}
~~~

이런식으로 `OrderService`객체와 연결되는 MBean클래스를 구현할 수 있습니다.
~~~java
//OrderStats.java
public class OrderStats implements OrderStatsMBean {
    private final OrderService orderService;
    public OrderStats(OrderService orderService) {
        this.orderService = orderService;
    }
    @Override
    public int getCount() {
        return orderService.getCount();
    }
    @Override
    public void resetCount() {
        orderService.resetCount();
    }
}
~~~
MBean에서는 함수이름이 곧 속성이름이 됩니다.  
그래서 예시의 MBean에서는 `getCount` -> `Count`라는 속성이 있고, 반환 타입이 `int`이므로 속성의 타입도 `int`, 그리고 getter만 있고 setter가 없으므로 읽기 전용 속성이라고 해석할 수 있습니다.  

그리고 `resetCount`의 경우 MBean객체의 관리 작업이라고 생각하시면 됩니다.  

### MBeanServer
이렇게 만들어진 MBean들은 **MBeanServer**라는 레지스트리에 등록됩니다.   
- MBean 관리 인터페이스 확인
- 속성 값 읽기/쓰기
- MBean에서 정의된 연산 실행
- MBean이 발행한 알림 수신
- 객체 이름이나 속성값을 기준으로 MBean 조회

이 **MBeanServer**는 프로토콜어댑터와 커넥터를 사용하여 JVM 외부에 있는 application이 접근할 수 있게 하는데요.  
예를 들어, HTML 어댑터를 통해 MBean의 지표들을 웹브라우저에 대시보드 형태로 뿌려줄 수 있을것입니다.  

JVM은 기본적으로 하나의 **Platform MBeanServer**를 제공하고, 여기에는 수많은 MBean들이 등록되어 모니터링도구가 그 계측값들을 조회할 수 있게 해줍니다.  
> 그러나 특정 MBean들을 별도의 목록으로 관리하고 관리도구가 그 목록만 조회하고 싶다면, 추가적으로 MBeanServer를 따로 생성할 수도 있습니다.  

위의 예제에서 만든 MBean을 Platform MBeanServer에 붙이고 JMX를 통해 속성값을 읽고, 관리작업을 호출하는 예제를 살펴보겠습니다.  

~~~java
import java.lang.management.ManagementFactory;
import javax.management.MBeanServer;
import javax.management.ObjectName;

public class Main {
    public static void main(String[] args) throws Exception {
        OrderService orderService = new OrderService();
        OrderStats orderStats = new OrderStats(orderService);

        // 현재 JVM의 플랫폼 MBeanServer를 가져옵니다.
        MBeanServer server = ManagementFactory.getPlatformMBeanServer();

        // MBean을 식별할 이름을 정하고 등록합니다.
        ObjectName name =
                new ObjectName("example:type=OrderStats,name=orders");
        server.registerMBean(orderStats, name);

        // 주문을 두 번 처리
        orderService.processOrder();
        orderService.processOrder();

        // JMX를 통해 현재 처리 건수를 읽음
        System.out.println(
                server.getAttribute(name, "Count")
        );

        // JMX를 통해 통계 초기화 작업을 호출
        server.invoke(
                name,
                "resetCount",
                new Object[0],
                new String[0]
        );
        System.out.println(
                server.getAttribute(name, "Count")
        );
    }
}
~~~
MBean의 이름 : `example:type=OrderStats,name=orders`  
속성이름 : `Count`

또 다른 예제를 들어보겠습니다.  
만약 Apache Tomcat에다가 webapp을 배포한 상태고 8080포트에서 작업중인 Thread가 몇개인지 알고싶다면 아래와 같이 조회할 수 있습니다.  
~~~java
// 1. 현재 JVM의 플랫폼 MBeanServer 가져오기
MBeanServer server = ManagementFactory.getPlatformMBeanServer();
// 2. 톰캣이 등록한 8080 커넥터의 Thread 풀을 이름으로 지정
ObjectName pool = new ObjectName("Catalina:type=ThreadPool,name=\"http-nio-8080\"");
// 3. 해당 Thread 풀에서 현재 작업 중인 Thread 수를 읽음
int busy = (Integer) server.getAttribute(pool, "currentThreadsBusy");
~~~
조회된 숫자가 7이라면, 조회순간의 해당 Threadpool의 작업Thread 7개가 사용중이라는 뜻입니다.  

이런식으로 원하는 지표들을 수집하고, 커넥터를 통해 외부 모니터링 도구와 연결해 모니터링할 수 있게됩니다.  

>JDK는 메모리, GC, Thread, 클래스 로딩 등 JVM 자체의 상태를 제공하는 MBean들을 기본적으로 준비해둡니다.  
>이 MBean들은 Platform MBeanServer가 초기화될 때 등록되죠.  
>
>그 외 사용자 클래스는 모니터링하려면 별도로 개발자가 MBean을 구성해주어야 하며,  
>Apache Tomcat, Springboot와 같은 솔루션들은 실행될 때 솔루션이 관리하는 구성요소 MBean들이 MBeanServer에 추가되게 됩니다.  

---

