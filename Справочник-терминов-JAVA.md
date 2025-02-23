# Java: Сокращения, термины и обозначения

## 1. Аббревиатуры и термины JVM, ODBC, JDA, JPA

### JVM (Java Virtual Machine)
**JVM** — виртуальная машина Java, исполняющая байт-код, сгенерированный компилятором.

### JDK (Java Development Kit)
**JDK** — набор инструментов для разработки Java-программ, включает компилятор (javac), отладчик (jdb), документацию (javadoc) и другие утилиты.

### JRE (Java Runtime Environment)
**JRE** — окружение выполнения Java, включающее JVM и стандартные библиотеки.

### JPA (Java Persistence API)
**JPA** — спецификация для работы с ORM (объектно-реляционным отображением), реализуется в Hibernate, EclipseLink и др.

### JDBC (Java Database Connectivity)
**JDBC** — API для работы с базами данных, позволяет выполнять SQL-запросы из Java-кода.

### ODBC (Open Database Connectivity)
**ODBC** — интерфейс взаимодействия с реляционными базами данных, используется в Windows.

### JTA (Java Transaction API)
**JTA** — API для управления транзакциями в Java-приложениях.

### JNDI (Java Naming and Directory Interface)
**JNDI** — API для работы с директориями и сервисами именования (например, LDAP).

## 2. Сокращения и обозначения в Java и Spring

### DI (Dependency Injection)
**DI** — внедрение зависимостей, управление зависимостями между объектами в приложении.

### IoC (Inversion of Control)
**IoC** — принцип инверсии управления, при котором фреймворк управляет созданием и жизненным циклом объектов.

### AOP (Aspect-Oriented Programming)
**AOP** — аспектно-ориентированное программирование, позволяет реализовывать кросс-срезные задачи, такие как логирование и управление транзакциями.

### POJO (Plain Old Java Object)
**POJO** — обычный Java-объект без зависимостей от специфических фреймворков.

### DTO (Data Transfer Object)
**DTO** — объект для передачи данных между слоями приложения.

### DAO (Data Access Object)
**DAO** — слой доступа к данным, абстрагирующий взаимодействие с базой данных.

### ORM (Object-Relational Mapping)
**ORM** — способ преобразования данных из реляционной БД в объектно-ориентированные структуры (например, Hibernate, JPA).

### REST (Representational State Transfer)
**REST** — архитектурный стиль взаимодействия клиент-сервер, использующий HTTP.

### SOAP (Simple Object Access Protocol)
**SOAP** — протокол взаимодействия между сервисами через XML-сообщения.

### JWT (JSON Web Token)
**JWT** — стандарт передачи данных для аутентификации и авторизации.

### MVC (Model-View-Controller)
**MVC** — шаблон проектирования, разделяющий приложение на модель, представление и контроллер.

### CRUD (Create, Read, Update, Delete)
**CRUD** — набор базовых операций для работы с данными.

## 3. Инъекции (Injects), Immutable и советы по неизменяемым коллекциям

### @Autowired
Аннотация Spring для автоматического внедрения зависимостей.

### @Inject
Аналог @Autowired, но из спецификации Java CDI.

### @Qualifier
Используется при наличии нескольких бинов одного типа для выбора нужного.

### Immutable Objects (Неизменяемые объекты)
Объекты, которые нельзя изменить после создания. Примеры:
- **String**
- **Integer, Double, Boolean**
- **LocalDate, LocalDateTime**

Пример создания неизменяемого объекта:
```java
public final class ImmutablePerson {
    private final String name;
    private final int age;
    
    public ImmutablePerson(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    public String getName() { return name; }
    public int getAge() { return age; }
}
```

### Unmodifiable Collections
Для создания неизменяемых коллекций можно использовать **Collections.unmodifiableList** и аналоги:
```java
List<String> list = List.of("one", "two", "three"); // Java 9+
List<String> unmodifiableList = Collections.unmodifiableList(new ArrayList<>(list));
```

## 4. Java Packages и Maven/Gradle артефакты

### Java Packages
Пакеты в Java организуют код и предотвращают конфликты имен. Примеры стандартных пакетов:
- **java.lang** — базовые классы (String, Math, System)
- **java.util** — коллекции, дата и время
- **java.io** — ввод-вывод
- **java.nio** — неблокирующий ввод-вывод
- **java.net** — работа с сетью

### Maven и Gradle
Артефакты в Java управляются через **Maven** и **Gradle**. Пример артефакта Spring Boot:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <version>3.0.0</version>
</dependency>
```

Gradle:
```gradle
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web:3.0.0'
}
```

## 5. Заключение
Этот справочник содержит основные термины, сокращения и принципы работы Java, Spring и сопутствующих технологий. Он поможет начинающим Java-разработчикам разобраться в ключевых концепциях и упростит подготовку к техническим собеседованиям.

