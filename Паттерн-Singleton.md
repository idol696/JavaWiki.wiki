# Паттерн Singleton в Java

## Что такое Singleton?
Singleton (Одиночка) — это порождающий паттерн проектирования, который гарантирует, что у класса будет только один экземпляр, и предоставляет к нему глобальную точку доступа.

## Основные характеристики Singleton:
- Единственный экземпляр класса.
- Глобальный доступ к этому экземпляру.
- Запрещено создание экземпляров извне (приватный конструктор).

## Разъяснение для новичков
Если представить Singleton в реальном мире, то можно сравнить его с президентом страны. В стране может быть только один президент одновременно, и все официальные запросы направляются к нему. Так же и в коде: Singleton гарантирует, что будет только один объект данного класса, и все используют его.

Этот паттерн удобен, если нужен общий ресурс, например, логирование или подключение к базе данных, чтобы избежать избыточных экземпляров.

## Реализация Singleton в Java

### 1. Ленивая инициализация (Lazy Initialization)
```java
public class Singleton {
    private static Singleton instance;
    
    private Singleton() {}
    
    public static Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```
**Минусы:** не потокобезопасно.

### 2. Потокобезопасный Singleton с `synchronized`
```java
public class Singleton {
    private static Singleton instance;
    
    private Singleton() {}
    
    public static synchronized Singleton getInstance() {
        if (instance == null) {
            instance = new Singleton();
        }
        return instance;
    }
}
```
**Минусы:** `synchronized` снижает производительность.

### 3. Потокобезопасный Singleton с Double-Checked Locking
```java
public class Singleton {
    private static volatile Singleton instance;
    
    private Singleton() {}
    
    public static Singleton getInstance() {
        if (instance == null) {
            synchronized (Singleton.class) {
                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```
**Плюсы:** повышенная производительность, так как `synchronized` вызывается только при первом создании экземпляра.

### 4. Реализация через `enum`
```java
public enum Singleton {
    INSTANCE;
    
    public void someMethod() {
        System.out.println("Singleton using enum");
    }
}
```
**Плюсы:** простая реализация, встроенная защита от сериализации и рефлексии.

## Похожие паттерны
- **Factory Method** – используется для создания объектов, но не ограничивает их количество.
- **Multiton** – позволяет создавать ограниченное количество экземпляров.
- **Dependency Injection (DI)** – вместо Singleton рекомендуют внедрять зависимости через DI-контейнеры (Spring, Guice).

## Вывод
Паттерн Singleton удобен, когда требуется один объект на всё приложение (например, логгер, пул соединений). Однако его использование нужно обоснованно выбирать, так как он может усложнять тестирование и нарушать принципы SOLID.

