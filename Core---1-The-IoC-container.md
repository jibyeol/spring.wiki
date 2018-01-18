# 1. Core Technologies
* IoC(Inversion of Control) 컨테이너
* AOP(Aspect-Oriented Programming)


# 1. The IoC container
## 1.1 Spring IoC 컨테이너와 Bean에 대한 소개
 IoC는 Dependency Injection(DI)이라고도 한다. 이것은 객체가 생성자 인수, 팩토리 메소드에 대한 인수 또는 팩토리 메소드에서 생성되거나 리턴된 객체 인스턴스에 설정된 특성을 통해서만 종속성, 즉 작업하는 다른 객체를 정의하는 프로세스이다. 컨테이너는 Bean을 작성할 때 이러한 종석성을 주입한다. 이 과정은 근본적으로 반전이므로 Inversion of Control(IoC)이다. IoC에서 클래스를 직접 생성하거나 Service Locator 패턴과 같은 메커니즘을 사용하여 종속성의 인스턴스 또는 위치를 제어한다.

`org.springframework.beans` 및 `org.springframework.context`패키지는 Spring Framework의 IoC 컨테이너의 기초이다. `BeanFactory` 인터페이스는 모든 유형의 개체를 관리할 수 있는 고급 구성 메커니즘을 제공한다. `ApplicationContext`는 `BeanFactory`의 하위 인터페이스이다. 이것은 Spring's AOP 특징들과 통합하기 쉽다. (국제화를 위한) 메세지 자원 처리, 이벤트 발행; `WebApplicationContext`처럼 웹 응용 프로그램에서 사용하기 위한 것과 같은 응용 프로그램 계층 별 컨텍스트가 있다.

즉, `BeanFactory` 구성 프레임 워크 및 기본 기능을 제공하고 `ApplicationContext` 엔터프라이즈 별 기능을 추가한다. `ApplicationContext`는 `BeanFactory` Spring의 완전한 집합체 이며 Spring의 IoC 컨테이너에 대한 설명에서 이 장에서 독점적으로 사용된다.

Spring에서는 애플리케이션의 백본을 형성하고 Spring IoC 컨테이너에 의해 관리되는 객체를 Bean이라고 부른다. Bean은 Spring IoC 컨테이너에 의해 인스턴스화, 어셈블링 및 관리되는 객체이다. 그렇지 않으면 빈은 단순히 응용 프로그램의 많은 객체 중 하나이다. 빈들과 그 사이의 의존성은 컨테이너가 사용하는 컨피규레이션 메타 데이터에 반영된다.

## 1.2 Container overview
인터페이스 `org.springframework.context.ApplicationContext`는 Spring IoC 컨테이너를 나타내면서 앞서 언급한 bean을 인스턴스화, 구성 및 어셈블할 책임이 있다. 컨테이너는 구성 메타 데이터를 읽음으로써 인스턴스화, 구성 및 어셈블할 객체에 대한 지침을 가져온다. 구성 메타데이터는 XML, Java 어노테이션 또는 Java 코드로 표시된다. 이 도구를 사용하면 응용 프로그램을 구성하는 객체와 그러한 객체 간 풍부한 상호 종속성을 표현할 수 있다.

`ApplicationContext` 인터페이스의 여러 구현은 Spring과 함께 즉시 제공된다. 독립 실행형 응용 프로그램에서는 `ClassPathXmlApplicationContext` 또는 `FileSystemXmlApplicationContext`의 인스턴스를 만드는 것이 일반적이다. XMl은 컨피규레이션 메타데이터를 정의하기 위한 전통적인 형식이었지만 컨테이너에 Java 주석이나 코드를 메타데이터 형식으로 사용하도록 지시할 수 있다. 이러한 XML 형식은 적은 양의 XML 구성을 제공함으로써 선언적으로 추가 메타 데이터 형식을 지원한다.

대부분 애플리케이션 시나리오에서 명시적 사용자 코드는 Spring IoC 컨테이너의 하나 이상의 인스턴스를 인스턴스화 할 필요가 없다. 예를 들어, 웹 응용 프로그램 시나리오에서 응용 프로그램의 `web.xml`파일에 있는 상용구 설명자 XML의 간단한 8줄 정도의 대충 일반적으로 충분하다. 만약 너가 SST를 사용한다면 마우스 클릭이나 키 스트로크를 거의 사용하지 않고 설정을 쉽게 작성할 수 있다.

다음 다이어그램은 Spring 작동 원리를 개괄적으로 보여준다. 응용프로그램 클래스는 구성 메타 데이터와 결합되어 `ApplicationContext` 작성되고 초기화된 후 완전히 구성되고 실행 가능한 시스템 또는 응용 프로그램을 갖게된다.
![그림1. Spring IoC 컨테이너](https://docs.spring.io/spring/docs/5.0.2.RELEASE/spring-framework-reference/images/container-magic.png)

### 1.2.1 Configuration metadata
앞의 다이어그램에서 볼 수 있듯이, Spring IoC 컨테이너는 구성 메타 데이터의 형태를 사용한다. 이 구성 메타 데이터는 애플리케이션 개발자가 Spring 컨테이너에게 애플리케이션의 객체를 인스턴스화, 구성 및 어셈블하도록 지시하는 방법을 나타낸다.

Configuration metadata는 전통적으로 간단하고 직관적인 XML형식으로 제공되며, 이 장의 대부분은 Spring IoC 컨테이너의 주요 개념과 기능을 전달하는데 사용된다.

> XML 기반 metadata는 configuration metadata의 유일한 허용형식이 아니다. Spring IoC 컨테이너 자체는 configuration metadata가 실제로 작성된 형식과 완전히 분리되어있다. 요즘 많은 기발자들이 Spring 애플리케이션을 위한 Java 기반 configuration을 선택한다.

* Annotation based configuration : Spring 2.5는 annotation 기반 설정 metadata에 대한 지원을 도입했다.
* Java based configuration : Spring 3.0 부터는 Spring JavaConfig 프로젝트가 제공하는 많은 기능들이 핵심 Spring 프레임워크의 일부가 되었다. 따라서 XML 파일이 아닌 Java를 사용하여 응용프로그램 클래스 외부의 Bean을 정의할 수 있다. `@Configuration`, `@Bean`, `@Import` 및 `@DependsOn`을 참조하자!

Spring 설정은 컨테이너가 관리해야하는 하나 이상의 빈 정의로 구성된다. XML 기반 configuration metadata는 이러한 bean을 `<beans/>` 최상위 요소 `<bean/>` 내부의 요소로 구성하여 표시한다. Java 기반 configuration metadata는 `@Configuration` 클래스의 `@Bean` 메소드를 사용한다.

이 bean 정의는 응용프로그램을 구성하는 실제 객체에 해당한다. 일반적으로 서비스 계층 객체, 데이터 액세스 객체(DAO), Struct `Action` 인스턴스와 같은 프레젠테이션 객체, Hibernate `SessionFactories`, JMS의 `Queues` 등과 같은 인프라 객체 등을 정의한다. 일반적으로 도메인 객체를 만들고 로드하는 것은 DAO와 비즈니스 로직의 책임이기 때문에 컨테이너에 세분화된 도메인 객체를 구성하지 않는다. 그러나 AspectJ와 Spring의 통합을 사용하여 IoC 컨테이너의 제어 범위 밖에서 생성 된 객체를 구성할 수 있다.

다음 예제는 XML based configuration metadata의 기본 구조를 보여준다.
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="..." class="...">
        <!-- 이 bean에 대한 공동 작업자 및 구성은 여기에 -->
    </bean>

    <bean id="..." class="...">
        <!-- 이 bean에 대한 공동 작업자 및 구성은 여기에 -->
    </bean>

    <!-- 더 많은 bean 정의는 여기에 -->

</beans>
```
이 `id` 속성은 개별 bean 정의를 식별하는데 사용하는 문자열이다. `class` 속성은 빈의 유형을 정의하고 정규화된 클래스 이름을 사용한다. id 속성의 값은 공동 작업 객체를 나타낸다. 공동 작업 객체를 참조하기 위한 XML은 이 예제에 표시되지 않았다. -- 종속성(Dependencies) 참조

### 1.2.2 Instantiating a container

Spring IoC 컨테이너를 인스턴스화하는 것은 간단하다. `ApplicationContext` 생성자에 제공되는 위치 경로는 실제로 컨테이너가 Java `CLASSPATH` 등의 로컬 파일 시스템과 같은 다양한 외부 리소스의 configuration metadata를 로드할 수 있도록하는 리소스 문자열이다.
```
ApplicationContext context = new ClassPathXmlApplicationContext("services.xml", "daos.xml");
```
> Spring의 IoC 컨테이너에 대해 배우고 나면 `Resource`, URI 구문에서 정의된 위치에서 InputStream을 읽는 편리한 메커니즘을 제공하는 Resources(2장)에서 설명한 Spring의 추상화에 대해 더 알고 싶을 것이다. 특히 `Resource` 경로는 응용 프로그램 컨텍스트 및 리소스 경로(2.7)에서 설명한대로 응용 프로그램 컨텍스트를 구성하는데 사용된다.

다음 예시는 서비스 계층 객체 (`services.xml`) 구성 파일이다.
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

    <!-- services -->

    <bean id="petStore" class="org.springframework.samples.jpetstore.services.PetStoreServiceImpl">
        <property name="accountDao" ref="accountDao"/>
        <property name="itemDao" ref="itemDao"/>
        <!-- 이 bean에 대한 추가 공동 작업자 및 구성은 여기에 -->
    </bean>

    <!-- 서비스 bean 정의는 여기에 -->

</beans>
```
다음 예시는 데이터 액세스 객체 `daos.xml`을 보여준다.
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="accountDao"
        class="org.springframework.samples.jpetstore.dao.jpa.JpaAccountDao">
        <!-- 이 bean에 대한 추가 공동 작업자 및 구성은 여기에 -->
    </bean>

    <bean id="itemDao" class="org.springframework.samples.jpetstore.dao.jpa.JpaItemDao">
        <!-- 이 bean에 대한 추가 공동 작업자 및 구성은 여기에 -->
    </bean>

    <!-- 데이터 접근 객체 정의는 여기에 -->

</beans>
```
앞의 예시에서 서비스 계층은 클리스 `PetStoreServiceImpl`와 유형 `JpaAccountDao` 및 `JpaItemDao`(JPA 객체 / 관계형 매핑 표준에 기반한) 두 개의 데이터 액세스 객체로 구성된다. `property name` 요소는 자바 beans 속성의 이름을 참조하고, `ref 요소는 다른 빈 정의의 이름을 나타낸다. 이 요소 `id`와 `ref`요소 사이의 연결은 공동 작업 객체 간의 종석성을 나타낸다. 객체의 종속성(1.4)을 구성하는 세부사항을 참조하자.

**Composing XML-based configuration metadata**
bean 정의가 여거 XML 파일에 걸쳐있는 것이 유용할 수 있다. 각 개별 XML configuration file은 종종 architecture의 논리 계청 또는 모듈을 나타낸다.

application context 생성자를 사용하여 모든 XML 조각에서 bean 정의를 로드할 수 있다. 이 생성자는 `Resource` 이전 섹션에서 설명한 것처럼 여러 위치를 사용한다. 또는 `<import/>` 요소의 하나 이상의 어커런스를 사용하여 다른 파일의 bean 정의를 로드한다.
예
```
<beans>
    <import resource="services.xml"/>
    <import resource="resources/messageSource.xml"/>
    <import resource="/resources/themeSource.xml"/>

    <bean id="bean1" class="..."/>
    <bean id="bean2" class="..."/>
</beans>
```
앞의 예에서 외부 bean정의는 세 개의 파일에서 로드된다 : `services.xml`, `messageSource.xml`, `themeSource.xml`. 모든 위치 경로는 importing을 수행할 때 정의 파일에 상대적이라서 `services.xml`는 가져 오기를 수행하는 파일과 동일한 디렉토리 또는 클래스 경로 위치에 있어야하며 `messageSource.xml` 및 `themeSource.xml`은 `resources` 위치 아래의 자원 위치에 있어야합니다. 보다시피, 맨 앞의 슬래시(/)는 무시되지만, 이 경로는 상대 경로이므로 슬래시를 전혀 사용하지 않는 것이 좋다. 최상위 `<beans/>` 요소를 포함하여 가져올 파일의 내용은 Spring schema에 따라 유효한 XML bean 정의여야 한다.

> "../" 이렇게 상대 경로를 사용하여 상위 디렉토리의 파일을 참조하는 것이 가능하지만, 권장하지 않는다. 이렇게하면 현재 application program 외부에 있는 파일에 대한 종석성이 만들어진다. 특히, 이 참조는 "classpath:" URLs (예를 들어, "classpath:../services.xml") 권장되지 않는다. 여기서 런타임 확인 프로세스는 "가장 가까운" 클래스 경로 루트를 선택하고 부모 디렉토리를 조사한다. 클래스 경로 구성 변경으로 인해 다른 디렉토리가 잘못 선택될 수 있다.

> 상태 경로 대신 정규화 된 자원 위치를 항상 사용할 수 있다. (예 : "file:C:/config/services.xml" 또는 "classpath:/config/services.xml") 그러나 application의 configuration을 특정 절대 위치에 연결한다는 점에 유의하자. 일반적으로 런타임시 JVM 시스템 속성에 대해 확인되는 "${...}" 자리 표시자를 통해 절대 위치에 대한 간접 참조를 유지하는 것이 바람직하다.

import 지시문은 bean 네임 스페이스 자체에서 제공하는 기능이다. 일반 Bean 정의를 뛰어 넘는 추가 구성 기능은 "context" 및 "util" 네임 스페이스와 같이 Spring에서 제공하는 XML 네임 스페이스 중에서 선택할 수 있다.

**The Groovy Bean Definition DSL**
 외부화 된 configuration metadata에 대한 또 다른 예로서 Bean 정의는 Grails framework에서 알려진 바와 같이 Spring의 Groovy Bean definition DSL로 표현될 수 있다. 일반적으로 이러한 구성은 다음과 같은 구조의 ".groovy" 파일에 있다.
```
beans {
    dataSource(BasicDataSource) {
        driverClassName = "org.hsqldb.jdbcDriver"
        url = "jdbc:hsqldb:mem:grailsDB"
        username = "sa"
        password = ""
        settings = [mynew:"setting"]
    }
    sessionFactory(SessionFactory) {
        dataSource = dataSource
    }
    myService(MyService) {
        nestedBean = { AnotherBean bean ->
            dataSource = dataSource
        }
    }
}
```
이 설정 스타일은 XML bean 정의와 거의 동일하며 Spring의 XML 설정 네임 스페이스를 지원한다. 또한 "importBeans" 지시문을 통해 XML Bean 정의 파일을 가져올 수 있다.

### 1.2.3 Using the container
`ApplicationContext`는 다른 bean과 그 의존성의 레지스트리를 관리할 수 있는 고급 팩토리의 인터페이스이다. 메소드 `T getBean(String name, Class<T> requiredType)`를 사용해서 bean의 인스턴스를 검색할 수 있다.

`ApplicationContext`는 다음과 같이 bean정의를 읽고 액세스할 수 있다.
```
// beans 생성 및 구성
ApplicationContext context = new ClassPathXmlApplicationContext("services.xml", "daos.xml");

// 구성된 인스턴스 검색
PetStoreService service = context.getBean("petStore", PetStoreService.class);

// 인스턴스 사용
List<String> userList = service.getUsernameList();
```
Groovy 설정을 사용하면 부트 스트래핑이 매우 비슷해보이며 Groovy를 인식하는 다른 컨텍스트 구현 클래스(XML Bean 정의도 이해할 수 있음)가 있다.
```
ApplicationContext context = new GenericGroovyApplicationContext("services.groovy", "daos.groovy");
```
가장 유연한 변형은 `GenericApplicationContext`이며 리더 위임자와 함께 사용된다. XML 파일용 `XmlBeanDefinitionReader` 사용:
```
GenericApplicationContext context = new GenericApplicationContext();
new XmlBeanDefinitionReader(context).loadBeanDefinitions("services.xml", "daos.xml");
context.refresh();
```
또는 Grooby 파일의 경우 `GroovyBeanDefinitionReader`를 사용:
```
GenericApplicationContext context = new GenericApplicationContext();
new GroovyBeanDefinitionReader(context).loadBeanDefinitions("services.groovy", "daos.groovy");
context.refresh();
```
이러한 리더 위임자는 동일한 `ApplicationContext`에서 혼합되고 매칭되어 원할 경우 다양한 구성 소스의 bean정의를 읽을 수 있다.

그런 다음 `getBean`을 사용하여 bean의 인스턴스를 검색할 수 있다. `ApplicationContext` 인터페이스는 bean을 검색하기 위한 몇 가지 다른 메소드가 있지만, 이상적인 application 코드에서는 이를 사용해서는 안된다. 사실, application 코드는 `getBean()` 메소드에 대한 호출을 전혀 가지지 않아야 하므로 Spring API에 전혀 의존하지 않는다. 예를 들어 Spring의 웹 프레임워크와의 통합은 컨트롤러 및 JSF 관리 bean과 같은 다양한 웹 프레임워크 구성요소에 대한 종속성 주입을 제공하므로 metadata(예 : autowiring annotation)를 통해 특정 bean에 대한 종속성을 선언할 수 있다.

## 1.3 Bean overview
Spring IoC 컨테이너는 하나 이상의 Bean을 관리한다. 이러한 bean은 사용자가 컨테이너에 제공하는 configuration metadata(예 : XML `<bean/>` 정의 형식)로 작성된다.

컨테이너 내부에서 이러한 bean 정의는 `BeanDefinition`(다른 정보들 사이에서) 다음 메타데이터를 포함하는 객체로 표현됩니다.
* 패키지 수식 클래스 명 : 일반적으로 정의되고 있는 bean의 실제의 구현 클래스
* bean이 컨테이너에서 작동하는 방법 (범위, 수명주기 콜백 등)을 나타내는 bean 행동 구성 요소
* bean이 작업을 수행하는데 필요한 다른 bean에 대한 참조; 이러한 참조는 collaborators 또는 dependencies이라고도 한다.
* 새로 생성된 객체에 설정할 기타 구성 설정 (예 : 연결 풀을 관리하는 bean에서 사용할 연결 수 또는 풀의 크기 제한)

이 metadata는 각 bean 정의를 구성하는 속성 세트로 변환된다.

Table 1. The bean definition
* class : Instantiating beans
* name : Naming beans
* scope : Bean scopes
* constructor arguments : Dependency Injection
* properties : Dependency Injection
* autowiring mode : Autowiring collaborators
* lazy-initialization mode : Initialization callbacks
* initialization method : Initialization callbacks
* destruction method : Destruction callbacks

특정 bean을 생성하는 방법에 대한 정보가 들어있는 bean 정의 외에도 `ApplicationContext` 구현은 사용자가 컨테이너 외부에서 작성한 기존 객체의 등록을 허용합니다. 이것은 `BeanFactory` 구현 `DefaultListableBeanFactory`를 리턴하는 `getBeanFactory()` 메소드를 통해 `ApplicationContext`의 `BeanFactory`에 액세스함으로써 이루어진다. `DefaultListableBeanFactory`는 `registerSingleton(..)` 및 `registerBeanDefinition(..)` 메소드를 통해 등록을 지원한다. 그러나 일반적인 application은 metadata bean 정의를 통해 정의된 bean에서만 작동한다.

> Bean metadata와 수동으로 제공되는 싱글 톤 인스턴스는 자동 와이어링 및 기타 introspection(내성?) 단계에서 컨테이너가 컨테이너에 대해 적절히 추론 할 수 있도록 가능한 빨리 등록해야한다. 기존 메타 데이터 및 기존 싱글 톤 인스턴스를 재정의하는 것은 어느 정도 지원되지만 런타임에 새 bean 등록 (factory에 대한 라이브 액세스와 동시에)은 공식적으로 지원되지 않으며 bean 컨테이너에서 동시 액세스 예외 및 / 또는 일관성없는 상태가 발생할 수 있다.

### 1.3.1 Naming beans
모든 빈에는 하나 이상의 식별자가 있다. 이러한 식별자는 Bean을 호스팅하는 컨테이너내에서 고유해야한다. bean은 대개 단 하나의 식별자를 가지고 있지만, 하나 이상의 식별자가 필요한 경우 여분의 식별자는 별칭으로 간주될 수 있다.

XML 기반 configuration metadata에서 `id` 그리고/또는 `name` 속성을 사용하여 Bean 식별자를 지정한다. 이 `id` 속성을 사용하면 정확히 하나의 id를 지정할 수 있다. 일반적으로 이러한 이름은 영숫자('myBean', 'fooService' 등)이지만 특수 문자도 포함할 수 있다. bean에 다른 별명을 도입하려는 경우, `name` 속성에 쉼표(`,`), 세미콜론(`;`) 또는 공백으로 구분하여 지정할 수 있다. Spring 3.1 이전의 버전에서 `id` 속성은 가능한 문자를 제한하는 `xsd:ID` 유형으로 정의되었다. 3.1부터는 `xsd:string` 유형으로 정의된다. bean `id` 고유성은 여전히 컨테이너에 의해 시행되지만 XML 파서는 더이상 필요하지 않다.

빈에 대한 이름이나 ID를 제공할 필요는 없다. 이름이나 ID가 명시적으로 제공되지 않으면 컨테이너는 해당 bean에 대해 고유한 이름을 생성한다. 그러다 `ref` 요소 또는 Service Locator 스타일 조회를 사용하여 이름으로 빈을 참조하려는 경우 이름을 제공해야 한다. 이름을 제공하지 않는 이유는 내부 빈을 사용하고 collaborators(공동 작업)을 자동주입 하는 것과 관련된다.

> [Bean Naming Conventions]
> 규칙은 bean 이름 지을 때 인스턴스 이름과 같은 표준 Java 규칙을 사용하는 것이다. 즉, bean 이름은 소문자로 시작하고 이후로 camel-cased를 사용한다. 이런 이름의 예는 (따옴표 없이) 'accountManager', 'accountService', 'userDao', 'loginController' 등이다.
> Bean의 이름을 계속 지정하면 구성을보다 쉽게 ​​읽고 이해할 수 있으며 Spring AOP를 사용하는 경우 이름과 관련된 콩 세트에 조언을 적용 할 때 많은 도움이된다.

> Classpath에서 컴포넌트 스캔을 사용하면, 위의 규칙에 따라 이름없는 컴포넌트에 대한 bean 이름을 생성한다. 기본적으로 간단한 클래스 이름을 사용하고 초기 문자를 소문자로 변환한다. 그러나 두 개 이상의 문자가 있고 첫 번째 문자와 두 번째 문자가 대문자인 경우는 원래의 대소문자가 보존된다. 이것들은 `java.beans.Introspector.decapitalize`(Spring이 여기서 사용하고 있는)와 같은 규칙이다.

*Aliasing a bean outside the bean definition*
Bean 정의 자체에서, `id` 속성에 지정된 최대 하나의 이름과 `name` 속성의 다른 이름의 조합을 사용하여 Bean에 둘 이상의 이름을 제공할 수 있다. 이 이름은 동일한 Bean에 대한 동등한 별명이 될 수 있으며, application의 각 구성 요소가 해당 구성 요소 자체에 고유한 bean 이름을 사용하여 공통 종속성을 참조하도록 허용하는 것과 같은 일부 상황에 유용하다.

그러나 bean이 실제로 정의된 모든 별명을 지정하는 것이 항상 적절한 것은 아니다. 때로는 다른 곳에서 정의된 bean에 대한 별명을 소개하는 것이 바람직하다. 이는 대개 구성이 각 서브 시스템 사이에서 분할되는 대형 시스템에서 각 시스템마다 고유한 오브젝트 정의 세트를 갖는 경우이다. XML 기반 configuration metadata에서 `<alias/>` 요소를 사용하여 이를 수행할 수 있다.
```
<alias name="fromName" alias="toName"/>
```
이 경우, 같은 컨테이너에 있는 Bean `fromName`은 별명 정의를 사용한 후 `toName`으로 참조될 수 있다.

예를 들어, 서브 시스템 A의 configuration metadata는 `subsystemA-dataSource`라는 이름으로 DataSource를 참조할 수 있다. 서브시스템 B의 configuration metadata는 `subsystemA-dataSource` 라는 이름을 통해 DataSource를 참조할 수 있다. 이 두 서브 시스템을 모두 사용하는 주 응용 프로그램을 작성할 때 주 응용 프로그램은 `myApp-dataSource` 라는 이름을 통해 DataSource를 참조합니다. 세 개의 이름 모두가 MyApp 구성 메타 데이터에 추가하는 동일한 객체를 참조하게하려면 다음 별칭 정의를 사용합니다.
```
<alias name="subsystemA-dataSource" alias="subsystemB-dataSource"/>
<alias name="subsystemA-dataSource" alias="myApp-dataSource" />
```
이제 각 구성 요서와 기본 응용 프로그램은 고유하고 다른 정의와 충돌하지 않도록 보장된 이름을 사용하여 dataSource를 참조할 수 있지만 실제로 동일한 bean을 참조한다.

### 1.3.2 Instantiating beans
bean 정의는 본질적으로 하나 이상의 객체를 생성하는 방법입니다. 컨테이너는 물을 때 명명 된 bean에 대한 레서피를보고, 그 bean 정의로 캡슐화 된 configuration metadata를 사용하여 실제 객체를 생성 (또는 획득)합니다.

XML based configuration metadata를 사용하는 `class`경우 `<bean/>` 요소의 속성에서 인스턴스화할 객체의 유형(또는 클래스)을 지정한다. 내부적으로 `BeanDefinition` 인스턴스의 `Class` 속성인 이 `class`속성은 대개 필수이다. (예를들어, see 'Instantiation using an instance factory method' and 'Bean definition inheritance'.) 다음 두 가지 방법으로 `Class` 속성을 사용해라.
* 일반적으로 컨테이너 자체가 생성자를 반영하여 bean을 직접 생성하는 경우에 생성될 bean 클래스를 지정하는 것은 `new` 연산자를 사용하는 Java 코드와 다소 동일하다.
* 드문 경우이지만 컨테이너가 빈을 생성하기 위해 클래스의 `static` 팩토리 메소드를 호출하는 경우, 객체를 생성하기 위해 호출 될 `static` 팩토리 메소드를 포함하는 실제 클래스를 지정합니다. `static` 팩토리 메소드의 호출로부터 돌려 주어진 오브젝트 형은, 같은 클래스 또는 다른 클래스 일 가능성이 있습니다.

[Inner class names]
`static` 중첩 클래스에 대한 bean 정의를 구성하려면 중첩 클래스의 2진 이름을 사용해야한다.
예를 들어서 `com.example`패키지의 `Foo`라는 클래스가 있으면 이 `Foo` 클래스에 `Bar`라는 `static` 중첩 클래스가 있는 경우 Bean 정의의 'class' 속성 값 `com.example.Foo$Bar`이다.
이름에 `$` 문자를 사용하여 중첩 클래스 이름을 외부 클래스 이름과 구분한다.

*Instantiation with a constructor*
생성자 접근법으로 빈을 생성하면 모든 정상 클래스가 Spring에서 사용 가능하고 호환 가능하다. 즉, 개발중인 클래스는 특정 인터페이스를 구현하거나 특정 방식으로 코딩 할 필요가 없다. 간단히 bean 클래스를 지정하면 충분하다. 그러나 특정 bean에 대해 사용하는 IoC 유형에 따라 기본 (비어있는) 생성자가 필요할 수 있다.

Spring IoC 컨테이너는 관리하고자하는 클래스를 사실상 관리할 수 있다; 진정한 JavaBeans를 관리하는 것에 국한되지않는다. 대부분의 Spring 사용자는 기본 생성자(인수 없음)와 적절한 setter 및 getter를 컨테이너의 속성 다음에 모델링 한 실제 JavaBeans를 선호한다. 컨테이너에 exootic non-bean-styyle 클래스를 가질 수도 있다. 예를 들어, 절대적으로 JavaBean 스펙을 따르지 않는 레거시 연결 풀을 사용해야하는 경우, Spring도 이를 관리 할 수 ​​있다.

XML-based configuration metadata를 사용하면 다음과 같이 Bean 클래스를 지정할 수 있다.
```
<bean id="exampleBean" class="examples.ExampleBean"/>

<bean name="anotherExample" class="examples.ExampleBeanTwo"/>
```
생성자에 인수를 제공하는 메커니즘(필요한 경우) 및 객체가 생성된 후에 객체 인스턴스 속성을 설정하는 방법에 대한 자세한 내용은 Injection Dependencies를 참조하라~

*Instantiation with a static factory method*
static factory method로 작성한 bean을 정의할 때 `class` 속성을 사용하여 `static` factory method를 포함하는 클래스를 지정하고 `factory-method` 속성을 사용하여 팩토리 메소드 자체의 이름을 지정한다. 이 메소드를 호출하고 (나중에 설명 된 선택적 인수 사용) 라이브 객체를 반환 할 수 있어야한다. 이 객체는 이후 생성자를 통해 만들어진 것처럼 취급된다. 그러한 bean 정의를 사용하는 한가지 방법은 레거시 코드로 `static` 팩토리를 호출하는 것이다.

다음 bean 정의는 factory-method를 호출하여 bean을 생성하도록 지정한다. 이 정의는 반환 된 객체의 유형 (클래스)을 지정하지 않으며 factory 메소드를 포함하는 클래스 만 지정한다. 이 예제에서 `createInstance()` 메서드는 정적 메서드 여야한다.
```
<bean id="clientService"
    class="examples.ClientService"
    factory-method="createInstance"/>
```
```
public class ClientService {
    private static ClientService clientService = new ClientService();
    private ClientService() {}

    public static ClientService createInstance() {
        return clientService;
    }
}
```
팩토리 메소드에 인수 (선택적)를 제공하고 팩토리에서 오브젝트가 리턴 된 후 오브젝트 인스턴스 등록 정보를 설정하는 메커니즘에 대한 자세한 내용은 종속성 및 구성을 자세하게 참조해라.

*Instantiation using an instance factory method*
정적 팩토리 메소드를 통한 인스턴스화와 유사하게, 인스턴스 팩토리 메소드를 사용한 인스턴스화는 컨테이너에서 기존에 존재하는 빈의 비 정적 메소드를 호출하여 새 빈을 작성한다. 이 메커니즘을 사용하려면 `class`속성을 공백으로 남겨두고 속성 `factory-bean`에서 오브젝트를 작성하기 위해 호출 할 인스턴스 메소드를 포함하는 현재 (또는 상위 / 조상) 컨테이너에서 Bean의 이름을 지정하십시오. `factory-method`속성 을 사용해 팩토리 메소드 자체의 이름을 설정 합니다.
```
<!-- the factory bean, which contains a method called createInstance() -->
<bean id="serviceLocator" class="examples.DefaultServiceLocator">
    <!-- inject any dependencies required by this locator bean -->
</bean>

<!-- the bean to be created via the factory bean -->
<bean id="clientService"
    factory-bean="serviceLocator"
    factory-method="createClientServiceInstance"/>
```
```
public class DefaultServiceLocator {

    private static ClientService clientService = new ClientServiceImpl();

    public ClientService createClientServiceInstance() {
        return clientService;
    }
}
```
하나의 팩토리 클래스는 다음과 같이 하나 이상의 팩토리 메소드를 가질 수 있다.
```
<bean id="serviceLocator" class="examples.DefaultServiceLocator">
    <!-- inject any dependencies required by this locator bean -->
</bean>

<bean id="clientService"
    factory-bean="serviceLocator"
    factory-method="createClientServiceInstance"/>

<bean id="accountService"
    factory-bean="serviceLocator"
    factory-method="createAccountServiceInstance"/>
```
```
public class DefaultServiceLocator {

    private static ClientService clientService = new ClientServiceImpl();

    private static AccountService accountService = new AccountServiceImpl();

    public ClientService createClientServiceInstance() {
        return clientService;
    }

    public AccountService createAccountServiceInstance() {
        return accountService;
    }
}
```
이 접근법은 factory bean 자체가 의존성 주입 (DI)을 통해 관리되고 구성 될 수 있음을 보여준다. 종속성 및 구성을 자세히 참조해라.
> Spring 문서에서, factory bean 은 인스턴스 나 정적 팩토리 메소드를 통해 객체를 생성 할 Spring 컨테이너에 구성된 bean을 참조한다 . 대조적으로, FactoryBean(대소 문자를주의하십시오)는 특정 스프링 FactoryBean을 나타냅니다.

## 1.4 Dependencies
일반적인 엔터프라이즈 애플리케이션은 단일 객체 (또는 Spring 용어의 bean)로 구성되지 않습니다. 가장 간단한 응용 프로그램조차도 최종 사용자가 일관된 응용 프로그램으로 보는 것을 제시하기 위해 함께 작동하는 몇 가지 개체가 있습니다. 이 다음 절에서는 독립 실행 형 Bean 정의의 정의에서 목표를 달성하기 위해 오브젝트가 협업하는 완전히 실현 된 응용 프로그램으로 이동하는 방법에 대해 설명합니다.

### 1.4.1 Dependency Inejction
DI(Dependency Injection)는 생성자 인수, 팩토리 메서드에 대한 인수 또는 구성 또는 팩토리 메소드로부터 반환 된 후에 개체 인스턴스에 설정되는 속성을 통해서만 개체가 종속성, 즉 작업하는 다른 개체를 정의하는 프로세스입니다. 그런 다음 컨테이너 는 Bean을 작성할 때 이러한 종속성 을 주입 합니다. 이 프로세스는 근본적으로 반비례하므로 클래스 직접 작성 또는 Service Locator 패턴 을 사용하여 Bean 자체의 종속성 위치 또는 인스턴스를 제어하는 ​​Bean 자체의 Inversion of Control (IoC) 입니다.

DI 원리로 코드가 더 깨끗하고 객체가 종속성을 제공받을 때 디커플링이 더 효과적입니다. 객체는 의존성을 찾지 않으며 의존성의 위치 나 클래스를 알지 못합니다. 따라서 종속성이 인터페이스 또는 추상 기본 클래스에있을 때 클래스 테스트가 쉬워 져 단위 테스트에서 스텁 또는 모의 구현을 사용할 수 있습니다.

DI는 Constructor 기반 종속성 주입 과 Setter 기반 종속성 주입 이라는 두 가지 주요 변종에 존재합니다 .

*Constructor-based dependencyy injection*

생성자 기반 DI는 컨테이너가 여러 종속 변수를 나타내는 여러 개의 인수로 생성자를 호출함으로써 수행됩니다. Bean을 생성하기위한 특정 인수를 가진 `static`팩토리 메소드를 호출하는 것은 거의 동일하며, 이 논의는 생성자와 `static`팩토리 메소드 에 대한 인수를 유사하게 취급합니다. 다음 예제는 생성자 삽입으로만 종속성 주입 될 수있는 클래스를 보여줍니다. 이 클래스에 특별한 것은 없으며 컨테이너 고유의 인터페이스, 기본 클래스 또는 주석에 의존하지 않는 POJO입니다.
```
public class SimpleMovieLister {

    // the SimpleMovieLister has a dependency on a MovieFinder
    private MovieFinder movieFinder;

    // a constructor so that the Spring container can inject a MovieFinder
    public SimpleMovieLister(MovieFinder movieFinder) {
        this.movieFinder = movieFinder;
    }

    // business logic that actually uses the injected MovieFinder is omitted...
}
```

*Constructor argument resolution*

생성자 인수 분석 일치는 인수의 유형을 사용하여 발생합니다. bean 정의의 생성자 인수에 잠재적 인 모호성이 없으면 bean 정의에서 생성자 인수가 정의되는 순서는 bean이 인스턴스화 될 때 해당 인수가 적절한 생성자에 제공되는 순서입니다. 다음 클래스를 고려하십시오.
```
package x.y;

public class Foo {

    public Foo(Bar bar, Baz baz) {
        // ...
    }
}
```
잠재적 모호성은 존재하지 않는 것을 가정 `Bar`하고 `Baz`클래스는 상속에 의해 관련이 없습니다. 따라서 다음과 같은 구성이 잘 작동하므로 생성자 인수 인덱스 그리고/또는 유형을 명시 적으로 `<constructor-arg/>` 요소 에 지정할 필요가 없습니다.
```
<beans>
    <bean id="foo" class="x.y.Foo">
        <constructor-arg ref="bar"/>
        <constructor-arg ref="baz"/>
    </bean>

    <bean id="bar" class="x.y.Bar"/>

    <bean id="baz" class="x.y.Baz"/>
</beans>
```
다른 bean이 참조 될 때, 그 타입은 알려지고 일치가 발생할 수있다 (앞의 예제에서와 같이). Spring이 값의 타입을 결정할 수 없기 때문에  `<value>true</value>` 처럼 간단한 타입이 사용될 때, 도움없이 타입별로 일치시킬 수 없습니다. 다음 클래스를 고려하십시오.
```
package examples;

public class ExampleBean {

    // Number of years to calculate the Ultimate Answer
    private int years;

    // The Answer to Life, the Universe, and Everything
    private String ultimateAnswer;

    public ExampleBean(int years, String ultimateAnswer) {
        this.years = years;
        this.ultimateAnswer = ultimateAnswer;
    }
}
```
*Constructor argument type matching*

앞의 시나리오에서 컨테이너는 `type` 속성을 사용하여 생성자 인수의 유형을 명시 적으로 지정하면 단순 유형과 일치하는 유형 을 사용할 수 있습니다.
```
<bean id="exampleBean" class="examples.ExampleBean">
    <constructor-arg type="int" value="7500000"/>
    <constructor-arg type="java.lang.String" value="42"/>
</bean>
```

*Constructor argument index*

이 index속성을 사용하여 생성자 인수 인덱스를 명시 적으로 지정 하십시오 .
```
<bean id="exampleBean" class="examples.ExampleBean">
    <constructor-arg index="0" value="7500000"/>
    <constructor-arg index="1" value="42"/>
</bean>
```
여러 간단한 값의 모호성을 해결하는 것 외에도 인덱스를 지정하면 생성자가 동일한 유형의 인수가 두 개인 모호성이 해결됩니다. 점을 유의 인덱스가 0을 기반으로합니다 .

*Constructor argument name*

또한 값의 모호성 제거를 위해 생성자 매개 변수 이름을 사용할 수 있습니다.
```
<bean id="exampleBean" class="examples.ExampleBean">
    <constructor-arg name="years" value="7500000"/>
    <constructor-arg name="ultimateAnswer" value="42"/>
</bean>
```
이 작업을 수행하려면 Spring이 생성자에서 매개 변수 이름을 찾을 수 있도록 디버그 플래그를 사용하도록 코드를 컴파일해야합니다. 디버그 플래그로 코드를 컴파일 할 수 없다면 @ConstructorProperties JDK 어노테이션을 사용 하여 생성자 인수의 이름을 명시 적으로 지정할 수 있습니다 . 샘플 클래스는 다음과 같이 보일 것입니다.
```
package examples;

public class ExampleBean {

    // Fields omitted

    @ConstructorProperties({"years", "ultimateAnswer"})
    public ExampleBean(int years, String ultimateAnswer) {
        this.years = years;
        this.ultimateAnswer = ultimateAnswer;
    }
}
```

*Setter-based dependency injection*

Setter 기반 DI는 빈을 인스턴스화하기 위해 인수가없는 생성자 또는 인수가없는 `static` 팩토리 메소드를 호출 한 후 bean에서 setter 메소드를 호출하는 컨테이너에 의해 수행됩니다 .

다음 예제에서는 순수한 setter 주입을 사용하여 종속성 주입만 할 수있는 클래스를 보여줍니다. 이 클래스는 일반적인 Java입니다. 이것은 컨테이너 관련 인터페이스, 기본 클래스 또는 주석에 대한 의존성이없는 POJO입니다.
```
public class SimpleMovieLister {

    // the SimpleMovieLister has a dependency on the MovieFinder
    private MovieFinder movieFinder;

    // a setter method so that the Spring container can inject a MovieFinder
    public void setMovieFinder(MovieFinder movieFinder) {
        this.movieFinder = movieFinder;
    }

    // business logic that actually uses the injected MovieFinder is omitted...
}
```
이 `ApplicationContext`클래스는 관리하는 빈에 대한 생성자 기반 및 세터 기반 DI를 지원합니다. 또한 생성자 방식을 통해 이미 일부 종속성이 주입 된 후에도 setter 기반 DI를 지원합니다. `PropertyEditor` 인스턴스와 함께 사용하여 하나의 형식에서 다른 형식으로 속성을 변환하는 `BeanDefinition` 형식으로 종속성을 구성합니다. 그러나 대부분의 Spring 사용자는 이러한 클래스를 직접적으로 사용하지 않고, XML bean 정의, 애노테이션 컴포넌트(`@Component`, `@Controller`와 같은 애노테이션이 정의된 클래스) 또는 Java 기반의 `@Configuration` 클래스의 `@Bean` 메소드를 더 선호한다. 이러한 소스는 내부적으로 `BeanDefinition`의 인스턴스로 변환되어 전체 Spring IoC 컨테이너 인스턴스를 로드하는 데 사용된다.

*[Constructor-based or setter-based DI]*

생성자 기반 및 세터 기반 DI를 혼합 할 수 있으므로 필수 종속성 및 세터 메서드 또는 선택적 종속성에 대한 구성 메서드로 생성자를 사용하는 것이 좋습니다 . setter 메소드 에서 @Required 어노테이션을 사용하면 속성을 필수 종속성으로 만들 수 있습니다.

Spring 팀은 일반적으로 애플리케이션 구성 요소를 불변 객체로 구현하고 필요한 종속성이 null이 아닌지 확인하기 위해 생성자 삽입을 옹호합니다. 또한 생성자 삽입 구성 요소는 완전히 초기화 된 상태에서 항상 클라이언트 (호출) 코드로 반환됩니다. 부수적으로, 많은 수의 생성자 인수는 나쁜 코드 냄새 이며, 클래스가 너무 많은 책임을 갖고 있으며 적절한 관심을 분리하기 위해 리팩토링되어야 함을 의미합니다.

세터 주입은 주로 클래스 내에서 적절한 기본값을 할당 할 수있는 선택적 종속성에 대해서만 사용해야합니다. 그렇지 않으면 코드에서 종속성을 사용하는 모든 곳에서 null이 아닌 검사를 수행해야합니다. setter 주입의 한 가지 이점은 setter 메소드가 해당 클래스의 객체를 나중에 재구성하거나 다시 주입 할 수있게 만드는 것입니다. 따라서 JMX MBeans 를 통한 관리는 세터 주입에 대한 매력적인 사용 사례입니다.

특정 클래스에 가장 적합한 DI 스타일을 사용하십시오. 때로는 소스가없는 제 3 자 클래스를 다룰 때 선택이 이루어집니다. 예를 들어 제 3 자 클래스가 어떠한 setter 메소드도 노출시키지 않으면 생성자 주입이 DI의 유일하게 사용 가능한 형태 일 수 있습니다.

*Dependency resolution process*

컨테이너는 다음과 같이 Bean 의존성 분석을 수행합니다.
* `ApplicationContext`는 모든 bean을 설명하는 구성 메타 데이터로 작성되고 초기화됩니다. 구성 메타 데이터는 XML, Java 코드 또는 주석을 통해 지정 될 수 있습니다.
* 각각의 빈의 의존성은 프로퍼티, 생성자 인자, 또는 정적 생성자 메소드 대신에 정적 팩토리 메소드에 대한 인수의 형태로 표현됩니다. 이러한 종속성은 bean이 실제로 작성 될 때 bean에 제공됩니다 .
* 각 속성 또는 생성자 인수는 설정하려는 값의 실제 정의이거나 컨테이너의 다른 bean에 대한 참조입니다.
* 값인 각 속성 또는 생성자 인수는 지정된 형식에서 해당 속성 또는 생성자 인수의 실제 유형으로 변환됩니다. 기본 스프링에 의해 같은 모든 int, long, String, boolean등과 같은 내장 타입, 문자열로 제공되는 값을 변환 할 수 있습니다.

Spring 컨테이너는 컨테이너가 생성 될 때 각 bean의 설정을 검증한다. 그러나 bean 속성 자체는 bean 이 실제로 작성 될 때까지 설정되지 않습니다. 컨테이너가 생성 될 때 Beans는 singleton-scope이고 미리 인스턴스화되도록 설정된 (기본값) 빈들이 생성됩니다. 범위는 Bean scopes 에서 정의됩니다 . 그렇지 않으면 Bean은 요청 될 때만 생성됩니다. 빈의 생성은 잠재적으로 빈의 그래프가 생성되도록합니다. 빈의 의존성과 그 종속성의 종속성 (등등)이 생성되고 할당되기 때문입니다. 이러한 종속성들 사이의 해상도 불일치는 늦게, 즉 영향을받는 빈의 처음 생성시에 나타날 수 있습니다.

*[Circular dependencies]*

주 생성자 주입을 사용하는 경우 확인할 수없는 순환 종속성 시나리오를 만들 수 있습니다.

예 : 클래스 A는 생성자 삽입을 통해 클래스 B의 인스턴스를 요구하고 클래스 B는 생성자 주입을 통해 클래스 A의 인스턴스를 필요로합니다. 클래스 A와 B가 서로 주입되도록 Bean을 구성하면 Spring IoC 컨테이너는 런타임에이 순환 참조를 감지하고 `BeanCurrentlyInCreationException`를 throw합니다 .

한 가지 가능한 솔루션은 생성자가 아닌 설정자가 구성하도록 일부 클래스의 소스 코드를 편집하는 것입니다. 또는 생성자 주입을 피하고 setter 주입 만 사용하십시오. 즉, 권장되지는 않지만 setter 주입을 사용하여 순환 종속성을 구성 할 수 있습니다.

일반적인 경우 (순환 의존성이 없음)와 달리, 빈 A와 빈 B 사이의 순환 종속성은 완전히 초기화되기 전에 bean 중 하나가 다른 것으로 주입되도록합니다 (고전적인 닭 / 계란 시나리오).

-------

일반적으로 Spring이 올바른 일을 할 수 있다고 믿을 수 있습니다. 컨테이너가 로드 될 때 존재하지 않는 bean에 대한 참조 및 순환 종속성과 같은 구성 문제점을 감지합니다. Spring은 속성을 설정하고 빈이 실제로 생성 될 때 가능한 한 늦게 의존성을 해결합니다. 즉, 올바르게 로드 된 Spring 컨테이너는 나중에 객체 또는 그 의존성 중 하나를 생성하는 데 문제가있는 경우 객체를 요청할 때 예외를 생성 할 수 있습니다. 예를 들어, bean은 누락되었거나 유효하지 않은 특성으로 인해 예외를 던집니다. 잠재적으로 일부 구성 문제의 가시성이 지연되는 이유는 다음과 같습니다.`ApplicationContext`의 구현은 기본적으로 싱글 톤 빈을 미리 인스턴스화합니다. 이러한 bean이 실제로 필요하기 전에 이들 bean을 생성하기위한 약간의 초기 시간과 메모리를 필요로하면서, 나중에는 아니고 `ApplicationContext`가 생성 될 때 구성 문제를 발견하게됩니다. 싱글 톤 빈이 미리 초기화되지 않고 지연 초기화 될 수 있도록이 기본 동작을 여전히 재정의 할 수 있습니다.

순환 종속성이없는 경우, 하나 이상의 협업 bean이 종속 bean에 주입 될 때, 각 협업 bean은 종속 bean에 주입되기 전에 완전히 구성됩니다. 즉, bean A가 bean B에 의존성을 가지면 Spring IoC 컨테이너는 bean A에 setter 메소드를 호출하기 전에 bean B를 완전히 구성합니다. 즉, bean은 인스턴스화됩니다 (인스턴스화되지 않은 단일 객체가 아닌 경우). 의존성이 설정되고 관련 라이프 사이클 메소드 (예 : 구성된 init 메소드 또는 InitializingBean 콜백 메소드 )가 호출됩니다.

*Examples of dependency injection*

다음 예제는 setter 기반 DI에 XML 기반 구성 메타 데이터를 사용합니다. Spring XML 설정 파일의 작은 부분은 몇 가지 bean 정의를 지정한다.
```
<bean id="exampleBean" class="examples.ExampleBean">
    <!-- setter injection using the nested ref element -->
    <property name="beanOne">
        <ref bean="anotherExampleBean"/>
    </property>

    <!-- setter injection using the neater ref attribute -->
    <property name="beanTwo" ref="yetAnotherBean"/>
    <property name="integerProperty" value="1"/>
</bean>

<bean id="anotherExampleBean" class="examples.AnotherBean"/>
<bean id="yetAnotherBean" class="examples.YetAnotherBean"/>
```
```
public class ExampleBean {

    private AnotherBean beanOne;

    private YetAnotherBean beanTwo;

    private int i;

    public void setBeanOne(AnotherBean beanOne) {
        this.beanOne = beanOne;
    }

    public void setBeanTwo(YetAnotherBean beanTwo) {
        this.beanTwo = beanTwo;
    }

    public void setIntegerProperty(int i) {
        this.i = i;
    }
}
```
앞의 예제에서 setter는 XML 파일에 지정된 속성과 일치하도록 선언됩니다. 다음 예제에서는 생성자 기반 DI를 사용합니다.
```
<bean id="exampleBean" class="examples.ExampleBean">
    <!-- constructor injection using the nested ref element -->
    <constructor-arg>
        <ref bean="anotherExampleBean"/>
    </constructor-arg>

    <!-- constructor injection using the neater ref attribute -->
    <constructor-arg ref="yetAnotherBean"/>

    <constructor-arg type="int" value="1"/>
</bean>

<bean id="anotherExampleBean" class="examples.AnotherBean"/>
<bean id="yetAnotherBean" class="examples.YetAnotherBean"/>
```
```
public class ExampleBean {

    private AnotherBean beanOne;

    private YetAnotherBean beanTwo;

    private int i;

    public ExampleBean(
        AnotherBean anotherBean, YetAnotherBean yetAnotherBean, int i) {
        this.beanOne = anotherBean;
        this.beanTwo = yetAnotherBean;
        this.i = i;
    }
}
```
Bean 정의에 지정된 생성자 인수는의 `ExampleBean` 생성자에 대한 인수로 사용됩니다.

이제 생성자를 사용하는 대신 Spring이 `static` 팩토리 메소드를 호출하여 객체의 인스턴스를 반환하도록 지시 한이 예제의 변형을 고려해보십시오.
```
<bean id="exampleBean" class="examples.ExampleBean" factory-method="createInstance">
    <constructor-arg ref="anotherExampleBean"/>
    <constructor-arg ref="yetAnotherBean"/>
    <constructor-arg value="1"/>
</bean>

<bean id="anotherExampleBean" class="examples.AnotherBean"/>
<bean id="yetAnotherBean" class="examples.YetAnotherBean"/>
```
```
public class ExampleBean {

    // a private constructor
    private ExampleBean(...) {
        ...
    }

    // a static factory method; the arguments to this method can be
    // considered the dependencies of the bean that is returned,
    // regardless of how those arguments are actually used.
    public static ExampleBean createInstance (
        AnotherBean anotherBean, YetAnotherBean yetAnotherBean, int i) {

        ExampleBean eb = new ExampleBean (...);
        // some other operations...
        return eb;
    }
}
```
`static` factory 메소드 에 대한 인수는 `<constructor-arg/>` 구성 요소를 통해 제공되며 실제로 생성자가 사용 된 것과 완전히 동일합니다. factory 메소드가 리턴하는 클래스의 유형은 `static` factory 메소드를 포함하는 클래스와 동일한 유형일 필요는 없지만, 이 예에서는 그렇습니다. 인스턴스 (정적이지 않은) 팩토리 메소드는 본질적으로 동일한 방식으로 사용됩니다 ( factory-bean속성 대신 속성을 사용하는 것 외에 class). 따라서 여기서는 세부 사항을 설명하지 않습니다.

### 1.4.2 Dependencies and configuration in detail
이전 섹션에서 언급했듯이 bean 속성 및 생성자 인수를 다른 관리 Bean (공동 작업자)에 대한 참조 또는 인라인으로 정의 된 값으로 정의 할 수 있습니다. Spring의 XML 기반 설정 메타 데이타는이 목적을 위해 `<property />`와 `<constructor-arg />` 요소 내의 하위 요소 유형을 지원한다.

*Straight values (primitives, Strings, and so on)*

요소의 `value`속성은 `<property/>`속성 또는 생성자 인수를 사람이 읽을 수있는 문자열 표현으로 지정합니다. Spring의 변환 서비스는 이 값을 `String`에서 실제 유형의 등록 정보 또는 인수 로 변환하는 데 사용됩니다 .
```
<bean id="myDataSource" class="org.apache.commons.dbcp.BasicDataSource" destroy-method="close">
    <!-- results in a setDriverClassName(String) call -->
    <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
    <property name="url" value="jdbc:mysql://localhost:3306/mydb"/>
    <property name="username" value="root"/>
    <property name="password" value="masterkaoli"/>
</bean>
```
다음 예제에서는 보다 간결한 XML 구성을 위해 p-namespace를 사용합니다 .
```
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:p="http://www.springframework.org/schema/p"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
    http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="myDataSource" class="org.apache.commons.dbcp.BasicDataSource"
        destroy-method="close"
        p:driverClassName="com.mysql.jdbc.Driver"
        p:url="jdbc:mysql://localhost:3306/mydb"
        p:username="root"
        p:password="masterkaoli"/>

</beans>
```
위의 XML은 보다 간결합니다. 그러나 IntelliJ IDEA 또는 Bean 정의를 작성할 때 자동 속성 완성을 지원하는 STS ( Spring Tool Suite ) 와 같은 IDE를 사용하지 않는 한, 오타가 디자인 시간이 아닌 런타임에 발견 됩니다. 이러한 IDE 지원을 적극 권장합니다.

다음 `java.util.Properties`과 같이 인스턴스를 구성 할 수도 있습니다 .
```
<bean id="mappings"
    class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">

    <!-- typed as a java.util.Properties -->
    <property name="properties">
        <value>
            jdbc.driver.className=com.mysql.jdbc.Driver
            jdbc.url=jdbc:mysql://localhost:3306/mydb
        </value>
    </property>
</bean>
```
Spring 컨테이너는 JavaBeans `PropertyEditor` 메커니즘 을 사용하여 `<value/>`요소 내부의 텍스트를 `java.util.Properties`인스턴스 로 변환합니다. 이것은 좋은 지름길이며, Spring 팀이 `value` 속성 스타일보다 중첩 된 `<value />` 요소 사용을 선호하는 몇 가지 장소 중 하나입니다.

*The idref element*

이 `idref`요소는 컨테이너에있는 다른 bean 의 id (문자열 값 - 참조가 아님)를 `<constructor-arg/>`또는 `<property/>` 요소 로 전달하는 오류를 방지하는 방법 일뿐 입니다.

```
<bean id="theTargetBean" class="..."/>

<bean id="theClientBean" class="...">
    <property name="targetName">
        <idref bean="theTargetBean"/>
    </property>
</bean>
```
위의 Bean 정의 스니펫은 (런타임에) 다음 스니펫과 정확하게 동일합니다.
```
<bean id="theTargetBean" class="..." />

<bean id="client" class="...">
    <property name="targetName" value="theTargetBean"/>
</bean>
```
`idref` 태그를 사용하면 컨테이너가 전개시 참조 된 이름의 bean이 실제로 존재하는지 검증 할 수 있으므로 첫 번째 양식은 두 번째 양식보다 바람직합니다. 두 번째 변형에서 클라이언트 bean의 `targetName` 특성에 전달 된 값에 대해 유효성 검사가 수행되지 않습니다. 오타는 클라이언트 빈이 실제로 인스턴스화 될 때만 발견 될 수 있습니다 (치명적인 결과가 발생할 가능성이 높음). `client` bean이 프로토 타입 bean 인 경우,이 오타와 결과 예외는 컨테이너가 전개 된 후에 오랫동안 발견 될 수 있습니다.

> `idref` 요소의 `local` 속성은 더 이상 정규 `bean` 참조에 대한 값을 제공하지 않으므로 4.0 beans xsd에서 지원되지 않습니다. 4.0 스키마로 업그레이드 할 때 기존 `idref local` 참조를 `idref bean`으로 변경하기 만하면됩니다.

`<idref />` 요소가 값을 가져 오는 일반적인 장소 (최소한 Spring 2.0 이전 버전에서)는 `ProxyFactoryBean` bean 정의에서 AOP 인터셉터의 설정에있다. 인터셉터 이름을 지정할 때 `<idref />` 요소를 사용하면 인터셉터 ID의 철자가 잘못 쓰는 것을 방지 할 수 있습니다.

*References to other beans (collaborators)*

`ref` 요소는 `<constructor-arg />` 또는 `<property />` 정의 요소 내부의 마지막 요소입니다. 여기에서 bean의 지정된 프로퍼티의 값을 컨테이너가 관리하는 다른 bean (collaborator)에 대한 참조로 설정한다. 참조 된 bean은 특성이 설정 될 bean의 종속성이며 필요에 따라 특성이 설정되기 전에 필요에 따라 초기화됩니다. (공동 작업자가 싱글 톤 bean 인 경우 컨테이너에 의해 이미 초기화 될 수 있습니다.) 모든 참조는 궁극적으로 다른 객체에 대한 참조입니다. 범위 지정 및 유효성 검증은 `bean`, `local` 또는 `parent` 속성을 통해 다른 오브젝트의 ID / 이름을 지정하는지 여부에 따른다.

`<ref />` 태그의 bean 속성을 통해 대상 빈을 지정하는 것이 가장 일반적인 형식이며, 동일한 XML 파일에 있는지 여부에 관계없이 동일한 컨테이너 또는 상위 컨테이너에있는 모든 bean에 대한 참조를 작성할 수 있습니다. bean 속성의 값은 대상 bean의 `id` 속성과 같을 수도 있고 대상 bean의 `name` 속성에있는 값 중 하나 일 수도 있습니다.
```
<ref bean="someBean"/>
```
`parent` 속성을 통해 대상 bean을 지정하면 현재 컨테이너의 상위 컨테이너에있는 bean에 대한 참조가 작성됩니다. `parent` 속성의 값은 대상 bean의 `id` 속성 또는 대상 bean의 `name` 속성에있는 값 중 하나와 같을 수 있으며 대상 bean은 현재 bean의 부모 컨테이너에 있어야합니다. 이 bean 참조 변종은 주로 컨테이너의 계층 구조가 있고 상위 bean과 동일한 이름을 가진 프록시를 사용하여 상위 컨테이너에 기존 bean을 랩하려는 경우에 사용됩니다.
```
<!-- in the parent context -->
<bean id="accountService" class="com.foo.SimpleAccountService">
    <!-- insert dependencies as required as here -->
</bean>
```
```
<!-- in the child (descendant) context -->
<bean id="accountService" <!-- bean name is the same as the parent bean -->
    class="org.springframework.aop.framework.ProxyFactoryBean">
    <property name="target">
        <ref parent="accountService"/> <!-- notice how we refer to the parent bean -->
    </property>
    <!-- insert other configuration and dependencies as required here -->
</bean>
```

> `ref` 요소의 `local` 속성은 더 이상 정규 bean 참조에 대한 값을 제공하지 않으므로 4.0 beans xsd에서 지원되지 않습니다. 4.0 스키마로 업그레이드 할 때 `ref bean`에 대한 기존의 `ref local` 참조를 변경하기 만하면됩니다.

*Inner beans*

`<property />` 또는 `<constructor-arg />` 요소 내의 `<bean />` 요소는 이른바 inner bean을 정의합니다.
```
<bean id="outer" class="...">
    <!-- instead of using a reference to a target bean, simply define the target bean inline -->
    <property name="target">
        <bean class="com.example.Person"> <!-- this is the inner bean -->
            <property name="name" value="Fiona Apple"/>
            <property name="age" value="25"/>
        </bean>
    </property>
</bean>
```
내부 bean 정의는 정의 된 id 나 이름을 요구하지 않는다; 지정된 경우, 컨테이너는 이러한 값을 식별자로 사용하지 않습니다. 컨테이너는 생성시 `scope`플래그도 무시합니다. 내부 bean은 항상 익명이며 항상 외부 bean으로 작성됩니다. 내부 빈을 내부 빈을 내부 bean을 내부 bean을 다른 bean과 결합시키지 않고 독립적으로 액세스 할 수는 없습니다.

예를 들어 싱글 톤 빈에 포함 된 요청 범위의 내부 빈에 대해 사용자 정의 범위에서 파괴 콜백을 수신 할 수 있습니다. 내부 빈 인스턴스의 생성은 포함하는 Bean에 연결되지만 파괴 콜백으로 허용됩니다. 요청 범위의 수명주기에 참여할 수 있습니다. 이는 일반적인 시나리오는 아닙니다. 내부 빈은 일반적으로 포함 빈의 범위를 단순히 공유합니다.

*Collections*

`<list />`, `<set />`, `<map />` 및 `<props />` 요소에서 Java Collection 유형 `List`, `Set`, `Map` 및 `Properties`의 속성과 인수를 각각 설정합니다.
```
<bean id="moreComplexObject" class="example.ComplexObject">
    <!-- results in a setAdminEmails(java.util.Properties) call -->
    <property name="adminEmails">
        <props>
            <prop key="administrator">administrator@example.org</prop>
            <prop key="support">support@example.org</prop>
            <prop key="development">development@example.org</prop>
        </props>
    </property>
    <!-- results in a setSomeList(java.util.List) call -->
    <property name="someList">
        <list>
            <value>a list element followed by a reference</value>
            <ref bean="myDataSource" />
        </list>
    </property>
    <!-- results in a setSomeMap(java.util.Map) call -->
    <property name="someMap">
        <map>
            <entry key="an entry" value="just some string"/>
            <entry key ="a ref" value-ref="myDataSource"/>
        </map>
    </property>
    <!-- results in a setSomeSet(java.util.Set) call -->
    <property name="someSet">
        <set>
            <value>just some string</value>
            <ref bean="myDataSource" />
        </set>
    </property>
</bean>
```
맵 키 또는 값 또는 설정 값의 값은 다시 다음 요소 중 하나 일 수 있습니다.
```
bean | ref | idref | list | set | map | props | value | null
```

*Collection merging*

Spring 컨테이너는 콜렉션들의 병합을 지원한다. 응용 프로그램 개발자는 상위 스타일 `<list />`, `<map />`, `<set />` 또는 `<props />` 요소를 정의하고 하위 스타일 `<list />`, `<map />`, `<set />` 또는 `<props />` 요소는 부모 컬렉션의 값을 상속하고 재정의합니다. 즉, 하위 컬렉션의 값은 부모 컬렉션에 지정된 값을 재정의하는 하위 컬렉션 요소와 함께 부모 및 자식 컬렉션의 요소를 병합 한 결과입니다.

병합에 대한이 절에서는 부모 - 자식 빈 메커니즘에 대해 설명합니다. 부모 bean bean 정의에 익숙하지 않은 독자는 계속하기 전에 관련 섹션을 읽길 원할 수 있습니다.

다음 예제에서는 컬렉션 병합을 보여줍니다.
```
<beans>
    <bean id="parent" abstract="true" class="example.ComplexObject">
        <property name="adminEmails">
            <props>
                <prop key="administrator">administrator@example.com</prop>
                <prop key="support">support@example.com</prop>
            </props>
        </property>
    </bean>
    <bean id="child" parent="parent">
        <property name="adminEmails">
            <!-- the merge is specified on the child collection definition -->
            <props merge="true">
                <prop key="sales">sales@example.com</prop>
                <prop key="support">support@example.co.uk</prop>
            </props>
        </property>
    </bean>
<beans>
```
자식 bean 정의의 `adminEmails` 속성의 `<props />` 요소에 `merge = true` 속성을 사용했음을 주목하십시오. `child` bean이 분석되고 컨테이너에 의해 인스턴스화 될 때, 결과 인스턴스에는 하위 `adminEmails` `Properties` 컬렉션과 상위 `adminEmails` `Properties` 컬렉션의 병합 결과를 포함하는 `adminEmails` `Properties` 콜렉션이 있습니다.
```
administrator=administrator@example.com
sales=sales@example.com
support=support@example.co.uk
```
하위 `Properties` 컬렉션의 값 집합은 부모 `<props />`의 모든 속성 요소를 상속하며 하위 값이 상위 컬렉션의 값보다 우선합니다.

이 병합 동작은 `<list />`, `<map />` 및 `<set />` 컬렉션 유형과 유사하게 적용됩니다. `<list />` 요소의 특정 경우 목록 컬렉션 형식과 관련된 의미, 즉 값의 정렬 된 컬렉션 개념이 유지됩니다. 부모의 값은 모든 자식 목록의 값 앞에옵니다. `Map`, `Set` 및 `Properties` 컬렉션 유형의 경우 정렬이 없습니다. 따라서 컨테이너가 내부적으로 사용하는 연관된 `Map`, `Set` 및 `Properties` 구현 유형의 기본이되는 컬렉션 유형에는 순서 지정 의미가 적용되지 않습니다.

*Limitations of collection merging*

다른 컬렉션 유형 (예 :`Map` 및 `List`)을 병합 할 수 없으며 이렇게하려고하면 적절한 `Exception`이 발생합니다. `merge` 속성은 하위 상속 된 하위 정의에 지정해야합니다. 상위 콜렉션 정의에서 `merge` 속성을 지정하는 것은 불필요하며 원하는 병합을 초래하지 않습니다.

*Strongly-typed collection*

Java 5에서 제네릭 형식을 도입하면 강력하게 형식화 된 컬렉션을 사용할 수 있습니다. 즉, `String` 요소 만 포함 할 수있는 `Collection` 유형을 선언 할 수 있습니다 (예). Spring에 의존성을 가진 타입의 `Collection`을 bean에 삽입하는 경우 Spring의 타입 변환 지원을 활용하여 강력한 타입의 `Collection` 인스턴스의 요소가 추가되기 전에 적절한 타입으로 변환되도록 할 수 있습니다 컬렉션.

```
public class Foo {

    private Map<String, Float> accounts;

    public void setAccounts(Map<String, Float> accounts) {
        this.accounts = accounts;
    }
}
```
```
<beans>
    <bean id="foo" class="x.y.Foo">
        <property name="accounts">
            <map>
                <entry key="one" value="9.99"/>
                <entry key="two" value="2.75"/>
                <entry key="six" value="3.99"/>
            </map>
        </property>
    </bean>
</beans>
```
foo `bean`의 `accounts` 등록 정보가 주입 준비가되면 강력한 형식의 `Map<String, Float>`의 요소 유형에 대한 제네릭 정보가 리플렉션에 의해 사용 가능합니다. 따라서 Spring의 타입 변환 인프라는 다양한 값 요소를 `Float` 유형으로 인식하고 문자열 값인 `9.99`, `2.75` 및 `3.99`는 실제 `Float` 유형으로 변환됩니다.

*Null and empty string values*

Spring은 프로퍼티 등을위한 빈 인자를 빈 문자열로 취급한다. 다음 XML 기반 구성 메타 데이터 조각은 전자 메일 속성을 빈 문자열 값 ( "")으로 설정합니다.
```
<bean class="ExampleBean">
    <property name="email" value=""/>
</bean>
```
앞의 예제는 다음 Java 코드와 동일합니다.
```
exampleBean.setEmail("");
```
`<null />` 요소는 `null` 값을 처리합니다. 예 :
```
<bean class="ExampleBean">
    <property name="email">
        <null/>
    </property>
</bean>
```
위의 구성은 다음 Java 코드와 동일합니다.
```
exampleBean.setEmail(null);
```

*XML shortcut with the p-namespace*

p-namespace를 사용하면 중첩 된 `<property />` 요소 대신 `Bean` 요소의 특성을 사용하여 속성 값 및 / 또는 공동 작업 빈을 설명 할 수 있습니다.

Spring은 XML 스키마 정의를 기반으로하는 네임 스페이스로 확장 가능한 구성 형식을 지원합니다. 이 장에서 설명하는 bean 구성 형식은 XML 스키마 문서에 정의되어 있습니다. 그러나 p-namespace는 XSD 파일에 정의되어 있지 않으며 Spring의 핵심에만 존재합니다.

다음 예제는 동일한 결과로 해석되는 두 개의 XML 조각을 보여줍니다. 첫번째는 표준 XML 형식을 사용하고 두번째는 p-namespace를 사용합니다.
```
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:p="http://www.springframework.org/schema/p"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean name="classic" class="com.example.ExampleBean">
        <property name="email" value="foo@bar.com"/>
    </bean>

    <bean name="p-namespace" class="com.example.ExampleBean"
        p:email="foo@bar.com"/>
</beans>
```
이 예는 bean 정의에서 email이라는 p-namespace의 속성을 보여줍니다. 이것은 Spring에게 프라퍼티 선언을 포함하도록 지시한다. 앞서 언급했듯이 p-namespace에는 스키마 정의가 없으므로 속성 이름에 속성 이름을 설정할 수 있습니다.

이 다음 예제는 다른 bean에 대한 참조를 갖는 두 개의 bean 정의를 추가로 포함합니다.
```
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:p="http://www.springframework.org/schema/p"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean name="john-classic" class="com.example.Person">
        <property name="name" value="John Doe"/>
        <property name="spouse" ref="jane"/>
    </bean>

    <bean name="john-modern"
        class="com.example.Person"
        p:name="John Doe"
        p:spouse-ref="jane"/>

    <bean name="jane" class="com.example.Person">
        <property name="name" value="Jane Doe"/>
    </bean>
</beans>
```
보시다시피이 예제는 p-namespace를 사용하는 속성 값뿐만 아니라 속성 형식을 선언하는 특수 형식을 사용합니다. 첫 번째 bean 정의가 bean `john`에서 bean `jane`에 대한 참조를 작성하기 위해 `<property name = "spouse"ref = "jane"/>`을 사용하는 반면, 두 번째 bean 정의는 속성으로 `p:spouse-ref="jane"`을 사용합니다 똑같은 것. 이 경우 배우자는 속성 이름이고 `-ref` 부분은 이것이 곧은 값이 아니라 다른 bean에 대한 참조임을 나타냅니다.

> p-namespace는 표준 XML 형식만큼 유연하지 않습니다. 예를 들어 속성 참조를 선언하는 형식은 `Ref`로 끝나는 속성과 충돌하지만 표준 XML 형식은 그렇지 않습니다. 3 가지 방법을 동시에 사용하는 XML 문서를 생성하지 않으려면 사용자의 접근 방식을주의 깊게 선택하고이를 팀 구성원에게 알리는 것이 좋습니다.

*XML shortcut with the c-namespace*

p-namespace를 가진 XML 바로 가기와 비슷하게, Spring 3.1에서 새로 소개 된 c-namespace는 중첩 된 constructor-arg 요소 대신 생성자 인수를 구성하기위한 인라인 속성의 사용을 허용합니다.

c:namespace로 생성자 기반 종속성 삽입 예제를 살펴 보자.
```
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:c="http://www.springframework.org/schema/c"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean id="bar" class="x.y.Bar"/>
    <bean id="baz" class="x.y.Baz"/>

    <!-- traditional declaration -->
    <bean id="foo" class="x.y.Foo">
        <constructor-arg ref="bar"/>
        <constructor-arg ref="baz"/>
        <constructor-arg value="foo@bar.com"/>
    </bean>

    <!-- c-namespace declaration -->
    <bean id="foo" class="x.y.Foo" c:bar-ref="bar" c:baz-ref="baz" c:email="foo@bar.com"/>

</beans>
```