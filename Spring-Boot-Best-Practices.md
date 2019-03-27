In this article, I would like to discuss a few Spring boot best practices that we can use in our Spring boot applications.

# 1. Standard Project Structure for Spring Boot Projects

Here, I will show you recommended ways to create spring boot project structure so this will help beginners to maintain standard coding structure.

### Don't use the “default” Package
When a class does not include a package declaration, it is considered to be in the “default package”. The use of the “default package” is generally discouraged and should be avoided. It can cause particular problems for Spring Boot applications that use the @ComponentScan, @EntityScan, or @SpringBootApplication annotations since every class from every jar is read.

I recommend that you follow Java’s recommended package naming conventions and use a reversed domain name (for example, com.javaguides.projectname).

To know standard package naming conventions, check out - about Java Packages with Examples.
## Project Structure - First approach
Spring boot team generally recommend that you locate your main application class in a root package above other classes. The @SpringBootApplication annotation is often placed on your main class, and it implicitly defines a base “search package” for certain items. 

The following spring boot project structure shows a typical layout recommended by spring boot team:

diagram here

## Project Structure - Second approach
However, the above typical layout approach works well but some of the developers prefer to use the following packaging or project structure: 

diagram here

Read in detail how to create a standard project structure for Spring Boot Projects at https://www.javaguides.net/2019/01/standard-project-structure-for-spring-boot-projects.html

2. Using Java-based configuration - @Configuration
Spring Boot favors Java-based configuration. Although it is possible to use SpringApplication with XML sources, I generally recommend that your primary source be a single @Configuration class. Usually, the class that defines the main method is a good candidate as the primary @Configuration.

```java
@SpringBootApplication
public class Application {
    public static void main(String[] args) {
         SpringApplication.run(Application.class, args);
    }
}
```
## Importing Additional Configuration Classes
You need not put all your @Configuration into a single class. The @Import annotation can be used to import additional configuration classes.

For example:
```java
@Configuration
public class DataSourceConfig {
    @Bean
    public DataSource dataSource() {
        return new DriverManagerDataSource(...);
    }
}
```
Let's import above additional configuration into AppConfig class:
```java
@Configuration
@AnnotationDrivenConfig
@Import(DataSourceConfig.class) // <-- AppConfig imports DataSourceConfig
public class AppConfig extends ConfigurationSupport {
    @Autowired DataSourceConfig dataSourceConfig;

    @Bean
    public void TransferService transferService() {
        return new TransferServiceImpl(dataSourceConfig.dataSource());
    }
}
```
Multiple configurations may be imported by supplying an array of classes to the @Import annotation:
```java
@Configuration
@Import({ DataSourceConfig.class, TransactionConfig.class })
public class AppConfig extends ConfigurationSupport {
    // @Bean methods here can reference @Bean methods in DataSourceConfig or TransactionConfig
}
```
## 3. Using Auto-configuration
Spring Boot auto-configuration attempts to automatically configure your Spring application based on the jar dependencies that you have added. For example, if HSQLDB is on your classpath, and you have not manually configured any database connection beans, then Spring Boot auto-configures an in-memory database.

You need to opt-in to auto-configuration by adding the @EnableAutoConfiguration or @SpringBootApplication annotations to one of your @Configuration classes.

**You should only ever add one @SpringBootApplication or @EnableAutoConfiguration annotation. Spring boot team generally recommend that you add one or the other to your primary @Configuration class only.**

Read more about auto-configuration at https://docs.spring.io/spring-boot/docs/current-SNAPSHOT/reference/html/using-spring-boot.html#using-boot-auto-configuration

# 4. Use Spring Initializr for starting new Spring Boot projects
There are many ways to create a Spring Boot application. The simplest way is to use Spring Initializr at http://start.spring.io/, which is an online Spring Boot application generator.

diagram here

# 5. When to Use Constructor-based and setter-based DI in Spring or Spring boot applications

From spring Framework documentation, Since you can mix constructor-based and setter-based DI, it is a good rule of thumb to use constructors for mandatory dependencies and setter methods or configuration methods for optional dependencies. Note that use of the @Required annotation on a setter method can be used to make the property a required dependency.
Which of these DI methods is better purely depends on your scenario and some requirements. The following best practices may provide a guideline:
1. Use constructor-based DI for mandatory dependencies so that your bean is ready to use when it is first called. 
1. When your constructor gets stuffed with a large number of arguments, it's the figurative bad code smell. It's time to break your bean into smaller units for maintainability. 
1. Use setter-based DI only for optional dependencies or if you need to reinject dependencies later, perhaps using JMX. 
1. Avoid circular dependencies that occur when a dependency (say, bean B) of your bean (bean A) directly or indirectly depends on the same bean again (bean A), and all beans involved use constructor-based DI. You may use setter-based DI here. 
1. You can mix constructor-based and setter-based DI for the same bean, considering mandatory, optional, and circular dependencies. 

# 6. Using @Service Annotation
We basically write business logic in server layer so always use @Service annotation to annotated Service classes.
For example, UserService, CustomerService, EmployeeService etc.

# 7. Spring Bean Naming Conventions


