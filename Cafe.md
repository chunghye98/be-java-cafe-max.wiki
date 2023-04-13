# 📌 학습한 내용
## 스프링에서 Request 값을 받아올 때 사용하는 어노테이션
- @RequestParam
- @ModelAttribute
- @RequestBody
- @PathVariable

### @RequestParam
1개의 Http 요청 파라미터를 받기 위해 사용하며 GET 방식으로 url이 전달될 때 담긴 쿼리 스트링(파라미터)를 받아올 수 있다.    
RequestParam에 key값이 존재하지 않을 경우 400대 에러(Bad Request)가 발생한다.    
이를 방지하기 위해서는 default로 "require=false"를 꼭 명시해 줘야 한다.    
생략 가능한 어노테이션이다. 보통 String이나 int같은 단순 타입을 사용할 때에 생략되었다고 생각하면 된다.   

### @ModelAttribute
Http Body 내용과 HTTP 파라미터의 값들을 getter, setter, 생성자를 통해 주입하기 위해 사용한다.    
일반 변수의 경우 전달이 불가능하기 때문에 model 객체를 통해서 전달해야 한다.    
보통 @RequestParam을 사용해서 값을 받고, set을 사용해서 값을 넣어주는 방식을 사용하는데, 이 과정을 자동화시켜준다.    
생략 가능한 어노테이션이다.

### @RequestBody
클라이언트가 전송하는 Json 형태의 Http Body를 Java 객체로 변환 시켜주는 역할을 한다.     
Spring에서 관리하는 MessageConverter 중 하나인 MappingJackson2HttpMessageConverter를 통해 Java 객체로 변환된다.    

### @PathVariable
url에 변수를 전달해서 처리하는 방법이다. 주로 Rest API 방식일 때 사용한다.    

## 스프링 응답 방법
- String
- @ResponseBody
- @RestController

### String
spring + view template을 사용할 때 흔히 사용하는 타입이다. 
Model 안에 데이터를 key, value 값으로 담고, return 타입을 String 값으로 뷰의 이름을 지정해주면 뷰로 데이터가 전송된다.    
뷰에서는 해당 데이터의 key 값을 객체 이름으로 하여 그 안의 데이터를 조회한다.

### @ResponseBody
서버에서 클라이언트로 응답 데이터를 전송하기 위해 @ResponseBody 어노테이션을 사용하여 자바 객체를 HTTP 응답 
본문의 객체로 변환하여 Json 형태로 클라이언트에 전송한다. viewResolver를 무시하고 화면에 출력하는 방식이다.

### @RestController
리턴값에 자동으로 @ResponseBody가 붙게되어 별도 어노테이션을 명시해주지 않아도 HTTP 응답 데이터(body)에 자바 객체가 매핑되어 전달된다.    

## ThymeLeaf에서 어떤 요소를 onclick 시 이동한 url 에 변수를 추가하는 방법
```html
<td><a href="profile.html" th:href="@{/users/{userId}(userId=${user.id})}" th:text="${user.name}"></a></td>
```
a 태그 안에 이동할 url과 pathvariable, 보여줄 데이터를 명시한다.


## Get과 Post의 차이
GET은 클라이언트에서 서버로 어떠한 리소스로부터 정보를 요청하기 위해 사용되는 메서드이다.    
URL 주소 끝에 파라미터(쿼리 스트링)로 값이 전송된다.    
GET 요청은 파라미터에 다 노출되어버리기 때문에 중요한 정보를 다루면 안된다.    
POST는 클라이언트에서 서버로 리소스를 생성하거나 업데이트하기 위해 데이터를 보낼 때 사용되는 메서드이다.    
전송할 데이터를 HTTP 메세지 BODY 부분에 담아서 서버로 보낸다.    
POST 방식도 데이터를 암호화하지 않으면 body의 데이터를 볼 수 있기 때문에 그렇게 보안이 좋은 방법은 아니다.    

## WAS(Web Application Server)
HTTP 기반으로 동작하며, 웹 서버 기능을 포함한다. 프로그램 코드를 실행해서 애플리케이션 로직을 실행할 수 있으며 대표적으로 톰캣이 있다.    
보통 웹 서버와 같이 쓰이는데, WAS에서 애플리케이션 로직에만 전담할 수 있고 서버 장애 시 오류 화면도 출력할 수 있기 때문이다.    
    
## 서블릿
의미있는 비즈니스 로직을 뺀 서버에서 처리해야 하는 업무를 모두 지원한다.    
서버에서 처리해야 하는 업무는 다음과 같다.
1. 서버 TCP/IP 연결 대기, 소켓 연결
2. HTTP 요청 메시지를 파싱해서 읽기
3. POST 방식, URL 인지
4. Content-Type 확인
5. HTTP 바디 내용 파싱
6. 저장 프로세스 실행
7. __비즈니스 로직 실행__ -> 의미있음
8. HTTP 응답 메시지 생성 시작
9. TCP/IP에 응답 전달, 소켓 종료
    
개발자는 HttpServletRequest와 HttpServletResponse를 통해 HTTP 스펙을 편리하게 사용 가능하다.    
   
### 서블릿 컨테이너
서블릿을 지원하는 WAS, 서블릿 객체(싱글톤으로 관리)를 자동으로 생성, 호출 관리해주며 동시 요청을 위한 멀티쓰레드를 지원한다.    
  
## 멀티쓰레드
### 장점
- 동시요청 처리 가능
- 하나의 쓰레드가 지연되어도 나머지 쓰레드는 정상 동작

### 단점
- 쓰레드의 생성 비용은 매우 비싸다. 생성 시 시간이 많이 걸려 클라이언트에 응답 속도가 떨어진다.
- 컨텍스트 스위칭 비용 발생
- 쓰레드 생성에 제한이 없다 
  - 고객 요청이 너무 많으면 CPU, 메모리 임계점을 넘어서 서버가 다운될 수 있다.

### 쓰레드 풀
WAS는 보통 내부에 쓰레드 풀을 생성한다.(톰캣은 최대 200개로 기본 설정이 되어있다.)    
고객 요청이 오면 쓰레드 풀에서 쓰레드를 갖다 쓰고 반납하는 방식으로, 쓰레드 풀에 쓰레드가 없으면 대기나 거절을한다.    
이 방식은 쓰레드가 미리 생성되어 있으므로 쓰레드를 생성하고 종료하는 비용(CPU)이 절약되고, 응답 시간이 빠르다는 장점이 있다.    

## unmodifiableList
데이터를 추가 후 더 이상 데이터를 추가, 삭제를 막기 위해 Collections에서 제공하는 기능이다.     
원본 객체와의 참조를 끊지 않아 원본의 불변성을 보장하지 않는다.    
```
Collections.unmodifiableList(anotherList);
```

## copyOf (방어적 복사)
함수 호출로 생성된 객체가 원본 객체를 복사한 것이며, 참조를 끊는다.    
```
List<> list = List.copyOf(anotherList);
```

## final
변수에 사용 시 상수를 선언할 때 사용하며, 이후에 값을 바꿀 수 없고 get만 가능하다.    
매개변수에 사용 시 메소드 내에서 변경 불가능하다. 그러나 레퍼런스 타입은 외부에서 변경이 가능하기 때문에 불변 객체가 아닌 이상 불변성을 보장하지는 않는다.    
그럼에도 사용하는 이유는 메소드 내에서 원본이 변경이 되면 안된다는 것을 알려 예측 가능한 코드를 만들 수 있기 때문인 것 같다.

### IntelliJ 설정
Editor -> Code Style -> Java -> Code Generation 에서 make generated parameters final 에 체크하면 자동으로 매개변수에 final 키워드가 붙여진다.

## WebMvcController
특정 요청 url에 대해 컨트롤러 로직 없이 바로 뷰를 리턴하는 경우 ViewController를 사용해 view를 매핑할 수 있다.
```java
@Configuration
public class MvcConfig implements WebMvcConfigurer {

    @Override
    public void addViewControllers(final ViewControllerRegistry registry) {
        registry.setOrder(Ordered.HIGHEST_PRECEDENCE);
        registry.addViewController("/questions/form").setViewName("qna/form");
        registry.addViewController("/users/join").setViewName("user/form");
    }
}

```
WebMvcConfigurer를 implements하는 클래스에서 addViewControllers를 override 해서 특정 url에 html 파일을 바로 매핑할 수 있다.    
Spring 5 부터는 WebMvcConfigurerAdapter가 deprecated 되었고 WebMvcConfigurer 인터페이스만 구현하면 되게 바뀌었다. 이는 Java 8이 
클래스의 기능을 다루는 인터페이스에 기본 메서드(default)를 도입해서 추상클래스(adapter)를 사용하지 않아도 바로 구현이 가능하기 때문이다.

## MockMVC
### mock
테스트를 위해 실제 객체와 비슷한 모의 객체를 만드는 것을 mocking이라고 한다.    
웹 어플리케이션에서 컨트롤러를 테스트할 때, 서블릿 컨테이너를 모킹하기 위해서는 @WebMvcTest 또는 @AutoConfiureMockMvc를 이용하면 된다.

### @WebMvcTest
- @Controller, @RestController가 설정된 클래스들을 찾아 메모리에 생성한다.
- @Service, @Repository, @Component 가 붙은 객체들은 테스트 대상이 아닌 것으로 처리되어 생성되지 않는다.
- 실제 구동되는 어플리케이션과 똑같이 컨텍스트를 로드하는 @SpringBootTest 어노테이션보다 가볍게 테스트할 수 있다.

### @AutoConfigureMockMvc
- Mvc 컨트롤러 테스트를 할 수 있다.
- @Service, @Repository가 붙은 객체들도 모두 메모리에 올린다.
- @SrpingBootTest와 같이 사용하는 것을 권장한다.

### MockMvc 메서드
1. perform()
- 브라우저에서 서버에 URL을 요청하듯 컨트롤러를 실행 가능하다.
- MockMvcRequestBuilder의 정적 메서드를 이용해서 생성한다.
2. andExpect()
- 응답 결과를 검증할 수 있는 메서드
- MockMvcResultMatchers의 정적 메서드를 이용해서 ResultMatcher 객체를 생성한다.

[세부 설정 메소드 참고 사이트](https://goodteacher.tistory.com/257)


## EC2 배포
1. 인스턴스 생성
2. putty 를 사용하여 인스턴스 접속
3. 인스턴스에 개발 환경 구축
- 패키지의 정보를 최신 상태로 업데이트
```
sudo apt update
```
- 자바 파일을 실행하기 위한 jdk 설치
```
sudo apt install openjdk-11-jre-headless
```
- 배포할 프로젝트가 있는 git repository를 서버 인스턴스에 clone 한 후 build 진행
- 프로젝트 폴더 > build > libs 경로 안에 jar 파일 생성한 것을 확인
- jar 파일 실행
```
nohup java -jar 프로젝트명-0.0.1-SNAPSHOT.jar &
```
- nohup : 무중단 배포
- & : 백그라운드에서 실행
- bg : 실행중인 백그라운드 확인 명령어
- jobs: 실행중인 작업 확인 명령어

4. 보안 그룹 설정하기
- 인바운드 규칙 추가
- http 80, https 443, http 8080 설정

## 스프링부트 의존성 관리
```java
plugins {
	id 'java'
	id 'org.springframework.boot' version '2.7.10'
	id 'io.spring.dependency-management' version '1.0.15.RELEASE'
}
```
### Spring boot Gradle Plugin 
스프링부트 의존성 관리와 애플리케이션 패키징을 도와주는 도구이다.
java 플러그인이 적용됐다면, jar 파일 빌드가 가능해진다. io.spring.dependency-management 플러그인을 적용하면 org.springframework.boot 의 버전에 따라 의존성을 자동으로 관리해준다.    
라이브러리 의존성 추가 시 버전 명시를 하지 않아도 io.spring.dependency-management이 스프링부트에 맞는 라이브러리 버전을 자동으로 추가해준다.    
따라서 라이브러리들끼리 버전 충돌이 날 가능성이 적다.    

<br/>

# 📌 고민한 부분
## 1. 도메인 객체로서 User에게 password가 꼭 필요한가
도메인 객체로서 User에게 password는 필요한 것 같다. 
로그인 및 비밀번호 변경 시 사용자가 맞는지 확인하기 위해 password가 필요하기 때문이다.    
따라서, 데이터베이스에서 같은 User 테이블에 데이터가 저장되는 것이 맞으며 
데이터베이스의 테이블은 도메인 객체와 매핑 되어서 관리하는 것이 좋기 때문에 도메인 객체에 password가 필요하다고 생각한다.

### 1-2. 만약 필요하다면 password는 언제 필요한가
password는 로그인 및 비밀번호 변경을 하는 시점에만 필요한 것 같다.    
예를 들어, 사용자 프로필을 조회할 경우에는 패스워드를 보여주지 않기도 하고, 
사용자 목록을 조회할 때도 마찬가지이기 때문이다.    

### 1-3. 필요하다면 어떻게 안전하게 관리할 수 있는가
항상 필요한 것 같지는 않지만 사용되는 경우가 있기 때문에 DB에 암호화해서 저장하는 것이 보안상 좋을 것 같다.    

### 1-4. 특정시점에만 필요하다면 그것이 같은 역할을 하는 객체일까
아닌 것 같다. 특정 시점(화면을 조회하는 경우)에 필요한 객체(ResponseDto)를 만들어 사용하는 것이 나을 것 같다.    

## 2. LocaldateTime.now()를 어디에서 해야 하나
기존에는 request dto를 받아올 때 Localdatetime.now()를 해서 생성한 시간을 설정하고 있었으나 dto는 데이터를 전달하는 역할만 가져야 하므로 이 클래스에서 시간을 생성하는 것은 맞지 않다.    
따라서 도메인 객체가 생성될 때 now()를 하도록 변경해주었다.    
변수명도 date가 "article 생성 일자"라는 내용을 명확하게 알려주지 않아서 createdAt으로 변경했다.

## 3. @GetMapping("/"), @GetMapping(""), @GetMapping
Spring 6.0 버전의 달라지는 점 중 __URL에서 마지막으로 나오는 / 매칭해주는 trailing slash matching configuration을 기본적으로 지원하지 않는다__ 가 있다.     
```java
// 기존에는 아래 형식도 /home과 똑같이 매칭되었으나, 6.0부터는 매칭이 기본적으로 안 된다.
@GetMapping("/home/")
public String showHome(){
 return "home";
}
```

따라서, @GetMapping("")과 @GetMapping("/")이 다르게 동작할 가능성이 있으므로 오타로 인한 오류를 줄이고 싶다면 url을 생략하는 @GetMapping을 사용하는 것이 좋을 것 같다.

[Spring 6.0 달라지는 점](https://marrrang.tistory.com/m/101?category=925235)

<br/>

# 📌 이슈
## 스프링부트 실행이 안되는 문제
스프링부트 실행 시 아래와 같은 오류가 발생했다.
```
A problem occurred configuring root project 'cafe'.
> Could not resolve all files for configuration ':classpath'.
```
### 원인
스프링부트 3 이상에서는 자바 17 버전 이상이 필요한데 나는 자바 11을 사용해서 일어난 것이었다.

### 해결
스프링부트 버전을 2로 낮춰서 다시 실행했더니 해결되었다.

## Controller import가 안되는 문제
![controller](https://user-images.githubusercontent.com/57451700/229434555-a59ff4d0-386f-4b21-89b0-fead012cf721.png)
### 원인
클래스명과 컨트롤러 어노테이션 명이 같으면 생기는 오류
### 해결
클래스명을 바꿔서 정상적으로 import 했다.

## url에 String으로 보낼 때 users/{userId}로 보내져서 "존재하지 않은 회원" 예외가 발생
### 원인
WebMvcConfigurer를 사용하여 "/users/join"을 "user/form"에 매핑하고 실행하는 경우 UserController의 /users/{userId}로 먼저 매핑되어 "join"이라는 id를 가진 유저가 존재하지 않는다는 예외가 발생하였다.

### 해결
```java
@Configuration
public class MvcConfig implements WebMvcConfigurer {

    @Override
    public void addViewControllers(final ViewControllerRegistry registry) {
        registry.setOrder(Ordered.HIGHEST_PRECEDENCE); // 추가한 부분
        registry.addViewController("/questions/form").setViewName("qna/form");
        registry.addViewController("/users/join").setViewName("user/form");
    }
}
```
addViewControllers가 가장 먼저 매핑될 수 있도록 설정을 추가해서 해결하였다.

## 회원정보 수정하기 화면으로 이동 시 bootstrap이 적용되지 않는 문제
![issue](https://user-images.githubusercontent.com/57451700/230179616-62f4f51e-6b23-4f3a-9432-a890d26f76a2.png)

### 원인 
bootstrap의 경로에 users 가 들어가지는 바람에 bootstrap을 찾지 못한 것이었다. 경로에 users가 들어가는 이유는 잘 모르겠다.

### 해결
```html
<link href="/css/bootstrap.min.css" rel="stylesheet">
<link href="/css/styles.css" rel="stylesheet">
```
"../css/..." 로 되어있던 경로를 위와 같이 변경하여 해결했다. 
 
## h2 에서 User table 생성 오류
```
org.h2.jdbc.JdbcSQLSyntaxErrorException: Syntax error in SQL statement "create table [*]user (\000d\000aid varchar(200) not null,\000d\000apassword varchar(200) not null,\000d\000aname varchar(200) not null,\000d\000aemail varchar(200) not null,\000d\000aprimary key (id)\000d\000a)"; expected "identifier"; SQL statement:
create table user (
id varchar(200) not null,
password varchar(200) not null,
name varchar(200) not null,
email varchar(200) not null,
primary key (id)
)
```
### 원인
user 라는 단어가 sql의 키워드 중 하나라서 발생한 문제

### 해결
user_cafe 라는 이름의 테이블로 생성해서 해결했다.

## h2 연동하고 게시글 생성 시 id가 제대로 식별되지 않는 문제 발생
```
org.h2.jdbc.JdbcSQLIntegrityConstraintViolationException: NULL not allowed for column "ID"; SQL statement:
```
### 원인
h2에서 직접 create table article 할 때 auto_increment를 인식하지 못한 것 같다. [이것은 버전 문제이다.](https://stackoverflow.com/questions/70627366/hibernate-doesnt-auto-increment-id-of-entity-country-using-h2-data-base)    
h2 2.0 이상의 버전을 설치하면 일부 기능이 정상 동작하지 않는다.

### 해결1 - h2 2.0 이상을 사용할 경우
article table을 만들 때 id 에 auto_increment가 아닌 generated by default as identity로 넣어서 생성해서 해결했다. 

### 해결2
기존 h2를 삭제 후 1.4.200 버전을 설치할 후 auto_increment를 적용했더니 정삭적으로 작동하였다.