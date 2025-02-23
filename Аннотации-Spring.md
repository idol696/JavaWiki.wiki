# Аннотации Spring

Spring предоставляет множество аннотаций для упрощения конфигурации, инъекции зависимостей и настройки компонентов. Мы сгруппируем их по видам деятельности.

## 1. Аннотации для управления компонентами (Bean Management)

- `@Component` – общий стереотип для создания бина.
- `@Service` – используется для обозначения сервисного слоя.
- `@Repository` – указывает, что класс отвечает за взаимодействие с базой данных.
- `@Controller` – отмечает класс как контроллер в Spring MVC.
- `@RestController` – расширение `@Controller`, объединяющее его с `@ResponseBody`.
- `@Bean` – указывает, что метод создаёт бин, управляемый Spring.
- `@Configuration` – указывает, что класс содержит настройки Spring.
- `@Scope` – определяет область видимости бина (`singleton`, `prototype`, `request`, `session`, `application`).

## 2. Аннотации для внедрения зависимостей (Dependency Injection)

- `@Autowired` – автоматически внедряет зависимость.
  - `@Autowired(required = false)` – делает зависимость необязательной.
- `@Qualifier("beanName")` – указывает конкретный бин при множестве кандидатов.
- `@Primary` – задаёт бин по умолчанию, если несколько кандидатов.
- `@Value("${property}")` – внедрение значения из конфигурации.
- `@Lazy` – ленивое создание бина, загружается только при необходимости.

## 3. Аннотации для работы с конфигурацией

- `@PropertySource("classpath:config.properties")` – подключает внешний файл свойств.
- `@EnableConfigurationProperties` – активирует поддержку `@ConfigurationProperties`.
- `@ConfigurationProperties(prefix = "app")` – связывает параметры конфигурации с объектом.

## 4. Аннотации для аспектно-ориентированного программирования (AOP)

- `@Aspect` – объявляет класс аспектом.
- `@Before("execution(* com.example..*(..))")` – код выполняется перед вызовом метода.
- `@After("execution(* com.example..*(..))")` – выполняется после завершения метода.
- `@Around("execution(* com.example..*(..))")` – оборачивает вызов метода.
- `@AfterReturning` – выполняется после успешного выполнения метода.
- `@AfterThrowing` – выполняется при выбрасывании исключения.

## 5. Аннотации для веб-приложений (Spring MVC и REST)

- `@RequestMapping("/path")` – задаёт маршрут запроса.
  - `@GetMapping("/path")` – обрабатывает GET-запрос.
  - `@PostMapping("/path")` – обрабатывает POST-запрос.
  - `@PutMapping("/path")` – обрабатывает PUT-запрос.
  - `@DeleteMapping("/path")` – обрабатывает DELETE-запрос.
- `@RequestParam("param")` – принимает параметры запроса.
- `@PathVariable("id")` – извлекает переменную пути.
- `@ModelAttribute` – связывает параметры с объектом.
- `@RequestBody` – парсит тело запроса в объект.
- `@ResponseBody` – возвращает данные в ответе (обычно JSON).
- `@SessionAttributes("name")` – сохраняет объект в сессии.
- `@CrossOrigin` – разрешает кросс-доменные запросы.

## 6. Аннотации для работы с базой данных (Spring Data)

- `@Entity` – отмечает класс как сущность JPA.
- `@Table(name = "users")` – задаёт имя таблицы.
- `@Id` – обозначает первичный ключ.
- `@GeneratedValue(strategy = GenerationType.IDENTITY)` – указывает стратегию генерации ключа.
- `@Column(name = "email", nullable = false)` – задаёт параметры столбца.
- `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany` – задают связи между таблицами.
- `@Transactional` – указывает, что метод или класс выполняется в транзакции.
- `@Modifying` – аннотация для изменения данных через `@Query`.
- `@Query("SELECT u FROM User u WHERE u.email = :email")` – выполняет кастомный запрос.

## 7. Аннотации безопасности (Spring Security)

- `@Secured("ROLE_ADMIN")` – ограничивает доступ на уровне метода.
- `@PreAuthorize("hasRole('ROLE_USER')")` – проверяет права до выполнения метода.
- `@PostAuthorize("returnObject.owner == authentication.name")` – проверяет права после выполнения метода.
- `@EnableWebSecurity` – включает поддержку безопасности.
- `@EnableGlobalMethodSecurity(prePostEnabled = true)` – включает проверку прав на уровне методов.

## 8. Аннотации кэширования (Spring Cache)

- `@EnableCaching` – включает кэширование в приложении.
- `@Cacheable("users")` – кэширует результат метода.
- `@CachePut("users")` – обновляет кэш.
- `@CacheEvict("users")` – удаляет данные из кэша.

## 9. Аннотации для обработки событий

- `@EventListener` – подписывает метод на события Spring.
- `@TransactionalEventListener` – выполняет метод в контексте транзакции.
- `@Async` – выполняет метод асинхронно в отдельном потоке.

## 10. Аннотации для микросервисов (Spring Cloud)

- `@EnableDiscoveryClient` – включает регистрацию в сервис-реестре.
- `@FeignClient(name = "service-name")` – создаёт HTTP-клиент для REST-запросов.
- `@LoadBalanced` – включает балансировку нагрузки.
- `@HystrixCommand(fallbackMethod = "fallback")` – указывает метод для обработки сбоев.

### Заключение
Аннотации Spring помогают упростить код, автоматизировать рутинные задачи и улучшить читаемость. Их правильное использование позволяет создавать масштабируемые, надёжные и легко тестируемые приложения.

