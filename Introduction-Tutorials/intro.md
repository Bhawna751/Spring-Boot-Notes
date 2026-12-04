<details>
    <summary>SPRING BOOT OVERVIEW</summary>
    Spring Boot helps you to create stand-alone, production-grade Spring-based applications that you can run. 

- Why Spring Boot
    - While working with Spring Framework, you might have noticed the following points:
        - Provide all the compatible libraries for the specific Spring version and configure them.
        - Majority of the time we configure the DataSource, EntityManagerFactory, TransactionManager, Spring MVC beans in the same way most of the times.
    - Spring boot automates that.
- Spring Boot is a framework on top of spring which ease the bootstrapping and development of new Spring application.
- Provide default code and annotation configuration to quick start.
- It buils protection grade application i.e. available for development ASAP.
- It follows "Opinionated Defaults Configuration" approach to avoid lot of boilerplate code and configuration to improve development.
- **ADVANTAGE:**
    - easy to integrate Spring Boot Application with its Spring Ecosystem like Spring JDBC, Sprin ORM, Spring Data, Spring Security etc.
    - Provides Embedded HTTP servers like Tomcat, Jetty etc to develop and test our web application very easily.
    - Provides plugins to develop and test apps very easily using build tools like Maven and Gradle.
- **DRAWBACKS:**
    - Converting existing Spring framework app into Spring Boot is time consuming.
- [Spring Initializer](https://start.spring.io/)
</details>


<details>
    <summary>Introduction to Spring IoC Containers and Beans</summary>

**IoC:** core design principle where the control of creating, configuring, and managing application objects (beans) is transferred from your code to spring framework.

- DI: specialized form of IoC, objects define their dependencies only through constructor arguments, arguments to a factory method, or properties that are set on the object instance after it is constructed or returned form a factory method.
    
</details>


<details>
    <summary>Beans and Context</summary>

- The `org.springframework.beans` and `org.springframework.context` packages are the basis for spring framework's IoC container.
- the `BeanFactory` interface provides an advanced config mechanism, managing any type of object.
- `ApplicationContext` is a sub-interface of `BeanFactory`:
      - easier integration with spring's AOP features
      - message resource handling
      - event publication
      - application layer specific contexts such as `WebApplicationContext` for use in applications.
</details>


<details>
    <summary>First Spring Boot Application</summary>

    - Prerequisites:
    - Maven/Gradle
- Adding classpath dependencies:

  **Maven:**
    - most spring boot applications use the `spring-boot-starter-parent` in the `parent` section of the POM.
    - it also provides `dependency-management` section so that you can omit `version` tags for "blessed" dependencies.
    - `spring-boot-starter-web` is used since we are developing a web application.
    - The `mvn dependency:tree` command prints a tree representation of your project dependencies.

- Writing the code:
  ```java
  package com.example;

  @RestController
  @SpringBootApplication
  public class MyApplication{
      @RequestMapping("/")
      String home() {
          return "Hello World";
      }
      public static void main(String[] args){
          SpringApplication.run(MyApplication.class, args);
      }
  }
  ```
  
  - `@RestControlelr` (stereotype annotation) provides hints that the class plays a specific role. In this case, our class is a web `@Controller`, so spring considers it when handling incoming web requests.
  - `@RequestMapping` provides "routing" information. It tells spring that any HTTP request with the `/` path should be mapped to the `home` method.
  - `@RestController` annotation tells spring to render the resulting string directly back to the caller.
  - `@SpringBootApplication` (meta-annotation), it combines `@SpringBootConfiguration`, `@EnableAutoConfiguration` and `@ComponentScan`.
  - `@EnableAutoConfiguration` tells spring boot to "guess" how you want to configure spring based on the dependencies you have added.
  - the `main()` method:
          entry point --> `run` --> `SpringApplication` starts spring --> starts auto-configured tomcat server.
  -  `MyApplication.class` is passed as an argument to `run` to tell `SpringApplication` which is the primary Spring component.
  -  **Tip:**
````
If you do not want to use @SpringBootApplication, the @EnableAutoConfiguration and @ComponentScan annotations that it imports defines that behavior so you can also use those instead.
````

</details>

 



