---
title: "Week 6 — Interview Questions & Answers"
track: "spring"
week: 6
order: 7
type: "module"
hours: 8
summary: "Current Spring Boot interview questions with answer patterns: auto-configuration, proxies, transactions, JPA performance, security, tests, observability, messaging, and production failure scenarios."
tags: ["interview", "spring-boot", "auto-configuration", "transactions", "jpa", "security", "observability", "microservices", "scenarios"]
---

# Week 6 — Interview Questions & Answers

**Goal by Friday:** answer advanced Spring Boot interview questions with a clear decision,
what can go wrong in production, and a smart follow-up.
The goal is to show real understanding, not memorized definitions.

---

## Plain-English glossary

- **Auto-configuration**: Spring Boot looks at your project and sets up common parts for you automatically.
- **Bean**: An object that Spring creates, connects, and manages for you.
- **Bean scope**: A rule that decides how many copies of a bean exist and how long they live.
- **Proxy**: A wrapper Spring puts around a bean so it can add behavior before or after your method runs.
- **Transaction**: A group of database changes that should succeed together or fail together, like a hotel booking where room and payment must both go through.
- **Propagation**: A rule that decides whether a method joins an existing transaction or starts a new one.
- **Isolation**: A database setting that controls what one transaction can see while another is still changing data.
- **Optimistic locking**: A conflict check that assumes clashes are rare and detects them at save time using a version number.
- **Pessimistic locking**: A conflict check that locks the database row early so others must wait.
- **Jakarta**: The modern Java enterprise API standard; in Spring Boot 3.x, many old `javax.*` names became `jakarta.*`.
- **Native image**: A compiled version of your app that starts fast, but can be harder to build and debug.
- **Actuator**: A Spring Boot feature that exposes health and operations endpoints for your app.
- **Micrometer**: A metrics library (a tool that records numbers like request count and timing) used by Spring.
- **p99 latency**: The time that 99 out of 100 requests finish faster than; only 1 in 100 is slower.
- **Outbox**: A database table where you save an event record in the same transaction as your business data, then publish it later.
- **DLQ (dead-letter queue)**: A separate queue where messages go after repeated failures, so they do not block normal processing.

---

## How this list was assembled (29 Nov 2026)

This module reflects recurring themes in current 2026 interview guides and
candidate-reported prompts across product, service, fintech, and enterprise employers.
It is not a transcript of any one company's interview loop. The questions were selected to
cover what senior interviewers repeatedly probe: Spring Boot internals, transactional
boundaries, JPA performance, security, test design, observability, messaging reliability,
and production debugging. Where a source is candidate-reported, treat it as a signal of
topic frequency, not a verified script.

---

## 1. How to answer in a senior interview

A strong answer has three parts:

| Part | What to say | Why it helps |
| --- | --- | --- |
| **Decision/guarantee** | State the rule or promise first. | Shows you know what the system really does. |
| **Failure mode** | Explain what breaks when the rule is ignored. | Shows real production experience. |
| **Follow-up** | Name the metric, test, or trade-off to check next. | Shows good judgment. |

Use simple, concrete examples.
If you mention `@Transactional`, explain the proxy (wrapper) boundary.
If you mention caching, explain stale data and stampede risk.
If you mention Kafka, explain duplicates and idempotency (safe repeated processing).
The goal is to prove that the annotation is not the design.

---

## 2. Core Spring Boot and application model

### Q1. What does `@SpringBootApplication` actually expand to, and why does package scanning matter?

**In short:** This annotation is a shortcut that tells Spring where to look for your code and what to set up.

**Decision/guarantee:** `@SpringBootApplication` combines three things.
`@SpringBootConfiguration` marks the main config class.
`@EnableAutoConfiguration` turns on Boot's automatic setup.
`@ComponentScan` tells Spring to look for beans in the current package and its subpackages.
Put your main class in the root package so Spring can find everything below it.

**Failure mode:** If the main class is in a deep subpackage, Spring may miss beans in sibling packages.
People often add extra scan settings to fix it, which can create duplicate or confusing beans.
Scanning too much can also slow startup and pull in unwanted classes.

**Follow-up:** I would check the root package, look at startup logs, and confirm which beans Spring actually loaded.

```java
package com.example.library; // root package

@SpringBootApplication
public class LibraryApplication {
    public static void main(String[] args) {
        SpringApplication.run(LibraryApplication.class, args);
    }
}
```

### Q2. How does Spring Boot auto-configuration work, and how do you debug it when the wrong bean appears?

**In short:** Boot adds useful setup when it sees the right signs, but it steps back when you provide your own.

**Decision/guarantee:** Auto-configuration (Boot's automatic setup) uses conditions.
Examples are `@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`, and `@ConditionalOnWebApplication`.
Boot checks the classpath (the libraries on your app's path) and your settings.
If conditions match, it creates beans. If you already defined your own bean, Boot often backs off.

**Failure mode:** People see the wrong `DataSource` (database connection setup), `ObjectMapper`, or security config and start excluding things randomly.
That hides the real cause, like a stray dependency or wrong property.
The real issue is usually condition evaluation, not magic.

**Follow-up:** I would turn on the condition report, check which conditions matched, and inspect dependencies before excluding anything.

```properties
# application.properties
debug=true
logging.level.org.springframework.boot.autoconfigure=DEBUG
```

```java
@AutoConfiguration
@ConditionalOnClass(DataSource.class)
@ConditionalOnMissingBean(DataSource.class)
class CustomDataSourceAutoConfiguration {
    @Bean
    DataSource dataSource() {
        return new HikariDataSource();
    }
}
```

### Q3. What is the difference between a starter and the BOM, and what problem do they solve?

**In short:** A starter picks the libraries you need; a BOM makes sure their versions work well together.

**Decision/guarantee:** A starter is a ready-made dependency bundle.
It usually includes libraries and the auto-configuration that wires them.
A BOM (bill of materials, a version list) controls compatible versions across dependencies.
Starters answer "what should I add?" BOMs answer "which versions are safe?"

**Failure mode:** Teams skip starters and pin random versions.
Then they get classpath conflicts or errors like `NoSuchMethodError`.
Adding overlapping starters can also bring confusing extra setup.

**Follow-up:** I would run `mvn dependency:tree` or Gradle dependency insight and check which versions Boot manages.

```xml
<dependencyManagement>
  <dependencies>
    <dependency>
      <groupId>org.springframework.boot</groupId>
      <artifactId>spring-boot-dependencies</artifactId>
      <version>3.5.0</version>
      <type>pom</type>
      <scope>import</scope>
    </dependency>
  </dependencies>
</dependencyManagement>

<dependencies>
  <dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
  </dependency>
</dependencies>
```

### Q4. How does Spring Boot configuration precedence work, and when should you prefer `@ConfigurationProperties` over `@Value`?

**In short:** Boot reads settings from many places in a fixed order, and grouped typed config is easier to manage than scattered values.

**Decision/guarantee:** Boot has a clear precedence (priority order) for config sources.
Command-line args and some runtime sources can override environment variables.
Environment variables can override config files. Config files override defaults.
Use `@ConfigurationProperties` for a group of related settings.
It gives type safety, validation, and one clear place to look.
Use `@Value` only for a small, isolated setting.

**Failure mode:** Many `@Value("${...}")` fields create hidden config rules.
Precedence confusion causes "works on my machine, fails in prod."
Mutable config objects can also cause thread-safety problems.

**Follow-up:** I would check where the value is set in each environment and inspect `/actuator/env` in a safe environment.
For any real config group, I prefer validated `@ConfigurationProperties`.

```java
@ConfigurationProperties(prefix = "billing.retry")
@Validated
public record BillingRetryProperties(
        @Min(1) int maxAttempts,
        @NotNull Duration backoff) { }
```

```yaml
billing:
  retry:
    max-attempts: 3
    backoff: PT200MS
```

### Q5. What are Spring bean scopes, and why are singleton beans not automatically thread-safe?

**In short:** Scope controls how many bean instances exist; it does not make shared data safe.

**Decision/guarantee:** The default bean scope (lifecycle rule) is singleton: one instance per `ApplicationContext` (Spring's container).
Other scopes include prototype, request, session, and application.
A singleton bean is safe only when it has no mutable shared state, or its state is protected correctly.

**Failure mode:** Putting request-specific data in a singleton field causes bugs under load.
Users can see each other's data, or values can get mixed up.
Prototype scope is not a magic fix for bad shared state.

**Follow-up:** I would check bean fields for mutable state.
I would keep request data in method variables, parameters, or a properly scoped bean.

```java
@Service
public class TaxCalculator {
    // OK: stateless dependency
    private final TaxRuleClient client;

    public TaxCalculator(TaxRuleClient client) {
        this.client = client;
    }

    public Money calculate(Order order) {
        int cents = 0; // request-local state
        return client.apply(order, cents);
    }
}
```

### Q6. Why is constructor injection preferred, and how do you handle circular dependencies?

**In short:** Constructor injection makes dependencies obvious, and a cycle usually means the design needs cleanup.

**Decision/guarantee:** Constructor injection means required dependencies are passed in when the object is created.
It makes dependencies explicit, supports immutable fields, and makes testing easier.
If a required dependency is missing, Spring fails fast at startup.
A circular dependency (A needs B, B needs A) is usually a design smell.

**Failure mode:** Field injection hides dependencies and makes tests harder.
People hide cycles with `@Lazy` or setters, but the design problem stays.
The cycle often comes back as startup or lifecycle bugs.

**Follow-up:** I would ask what each class is responsible for.
I would try extracting a third class or using an event to break the cycle.

```java
@Service
public class InvoiceService {
    private final PaymentGateway gateway;
    private final InvoiceRepository repository;

    public InvoiceService(PaymentGateway gateway, InvoiceRepository repository) {
        this.gateway = gateway;
        this.repository = repository;
    }
}
```

---

## 3. Transactions, JPA, and data correctness

### Q7. What is the real boundary of `@Transactional`, and why does self-invocation break it?

**In short:** `@Transactional` works when a call goes through Spring's proxy; calling your own method inside the same class skips that proxy.

**Decision/guarantee:** In normal Spring AOP (aspect-oriented programming, adding behavior around methods), Spring uses a proxy (wrapper).
When a call crosses the proxy boundary, Spring starts or joins a transaction based on the settings.
At the end, it commits (saves) or rolls back (undoes) the changes.
A self-invocation like `this.method()` stays inside the same object, so it bypasses the proxy.

**Failure mode:** Developers put `@Transactional` on an internal method and call it with `this`.
They think a transaction exists, but it does not.
Writes may commit at the wrong time, or rollbacks may not happen.
This bug is easy to miss in code review.

**Follow-up:** I would check the call path, proxy mode, and method visibility.
If the boundary matters, I would move the method to another bean with a clear public method.

```java
@Service
public class LoanService {
    private final LoanRepository loans;
    private final AuditService audit;

    public LoanService(LoanRepository loans, AuditService audit) {
        this.loans = loans;
        this.audit = audit;
    }

    @Transactional
    public void closeLoan(long id) {
        loans.markClosed(id);
        audit.recordClosed(id); // separate bean, proxy boundary is crossed
    }
}
```

### Q8. How do propagation, isolation, rollback rules, and controller/remote-call anti-patterns interact?

**In short:** Transaction settings control database behavior, but they cannot make an external HTTP or Kafka call atomic with your database.

**Decision/guarantee:** Propagation (transaction-joining rule) decides how a method behaves when a transaction already exists.
Examples include `REQUIRED` and `REQUIRES_NEW`.
Isolation (concurrency visibility rule) controls what concurrent transactions can see.
Rollback rules decide which exceptions undo the transaction.
These rules are about the database and the Spring proxy, not remote systems.

**Failure mode:** `REQUIRES_NEW` can commit audit data even when the outer business transaction rolls back.
By default, many checked exceptions do not trigger rollback unless you configure it.
Calling an external API inside a long database transaction keeps DB connections busy and can cause partial side effects.

**Follow-up:** I would ask what must be atomic (all-or-nothing).
I would move remote calls after commit, or use an outbox (a table for events to publish later).

```java
@Service
public class PaymentService {
    @Transactional
    public void capture(PaymentCommand cmd) {
        accountRepository.debit(cmd.accountId(), cmd.amount());
        // Do NOT call external gateway here while holding DB tx open.
        outbox.save(PaymentCapturedEvent.of(cmd));
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void auditFailure(String reason) {
        auditRepository.save(new AuditEntry(reason));
    }
}
```

### Q9. How do you diagnose and fix JPA N+1 queries, and when do you use LAZY, EAGER, join fetch, or EntityGraph?

**In short:** N+1 means one query loads a list, then each item causes another query; fix it by loading the data you need up front.

**Decision/guarantee:** `LAZY` means "load this related data later, only when accessed."
`EAGER` means "load it right away."
For example, loading 100 orders and then fetching each order's items one by one creates 1 + 100 queries.
That is N+1. `join fetch` and `EntityGraph` let you load needed relations in a planned query.

**Failure mode:** EAGER mappings load too much data by surprise.
LAZY mappings can cause N+1 when code loops over relations or serializers touch them.
Fetching multiple collections with join fetch can create a huge row explosion.

**Follow-up:** I would turn on SQL logging in dev, inspect actual queries, and measure row counts.
I prefer LAZY by default and shape reads per use case.

```java
@EntityGraph(attributePaths = {"items", "items.product"})
@Query("select o from Order o where o.status = :status")
List<Order> findByStatus(@Param("status") OrderStatus status);
```

```java
@Query("""
    select o from Order o
    join fetch o.customer
    where o.id = :id
    """)
Optional<Order> findDetail(@Param("id") long id);
```

### Q10. Optimistic vs pessimistic locking: which one do you choose, and what fails in production?

**In short:** Optimistic locking checks for conflicts at save time; pessimistic locking blocks others early with a database lock.

**Decision/guarantee:** Optimistic locking (version-based conflict check) assumes conflicts are rare.
It adds a version field. If another transaction changed the row, the update fails at commit.
Pessimistic locking (early database lock) assumes conflicts are likely or costly.
It locks the row while you work on it.
Optimistic locking usually scales better. Pessimistic locking fits hot contention spots.

**Failure mode:** Optimistic locking without retry or a good user message causes confusing failures.
Pessimistic locking everywhere causes waiting, deadlocks, and slow throughput.
A Java `synchronized` block does not replace database locking.

**Follow-up:** I would ask how often conflicts happen and how costly a lost update is.
I would also check retry strategy, lock timeout, and whether one atomic SQL statement can solve it.

```java
@Entity
public class Inventory {
    @Id Long id;

    @Version
    long version;

    int available;
}
```

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select i from Inventory i where i.sku = :sku")
Optional<Inventory> findForUpdate(@Param("sku") String sku);
```

---

## 4. Modern Boot, testing, and security

### Q11. What matters in Boot 3.x/4.x migration, especially Jakarta and Java baseline?

**In short:** A Boot 3.x upgrade is a platform move: Java and package names change, so dependencies must be compatible.

**Decision/guarantee:** Spring Boot 3.x uses Jakarta (modern Java enterprise APIs) and requires Java 17 or newer.
Many packages moved from `javax.*` to `jakarta.*`, such as persistence and validation.
Boot 4.x is part of the current Boot line, but upgrades should follow official release notes and dependency checks.
Do not treat it as a simple version bump.

**Failure mode:** Teams upgrade Boot but keep old libraries that still expect `javax.*`.
That causes compile errors, runtime classpath errors, or subtle behavior changes.
Another mistake is upgrading without checking third-party starters and tests.

**Follow-up:** I would check Java version, dependency compatibility, Jakarta namespace changes, and third-party starter support.
I would estimate work using the official migration guide and real test results.

```java
// Boot 3.x / Jakarta era
import jakarta.persistence.Entity;
import jakarta.persistence.Id;
import jakarta.validation.constraints.NotBlank;

@Entity
public class Book {
    @Id Long id;
    @NotBlank String title;
}
```

### Q12. When are GraalVM native images a good fit for Spring Boot, and what are the trade-offs?

**In short:** Native images start fast and use less memory, but they are not the best choice for every service.

**Decision/guarantee:** A native image (an ahead-of-time compiled app binary) can start quickly and reduce memory use.
That helps for CLI tools, short-lived jobs, or scale-to-zero workloads.
For long-running services, the JVM (Java Virtual Machine, the normal Java runtime) may still be the better choice.
Measure before deciding.

**Failure mode:** Teams pick native images without measuring the real bottleneck.
Builds get slower, debugging changes, and some libraries need extra reflection/resource hints.
You may gain fast startup but lose developer speed or runtime flexibility.

**Follow-up:** I would compare JVM vs native with the same workload.
I would measure startup, steady-state throughput, memory, build time, and observability support.

```bash
# Example build flow; exact plugin/config depends on project setup
./mvnw -Pnative native:compile
./target/library-service
```

### Q13. How do you choose between `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`, and mock bean annotations?

**In short:** Pick the smallest test that proves the behavior you care about, and do not mock everything by default.

**Decision/guarantee:** Test slices load only part of the app.
`@SpringBootTest` loads a bigger context for integration behavior.
`@WebMvcTest` focuses on web/controller behavior.
`@DataJpaTest` focuses on JPA (Java Persistence API, Java's database mapping standard) and repository behavior.
Mock beans replace collaborators, but too much mocking can hide real wiring problems.

**Failure mode:** Using `@SpringBootTest` for every case makes tests slow and flaky.
Mocking every dependency can prove nothing about validation, JSON, SQL, or security filters.
Annotation names also change across Boot versions; Boot 3.4+ moved toward `@MockitoBean`, so I check the project version first.

**Follow-up:** I would ask what behavior the test should prove and what must be real.
I want a balanced test pyramid, not one giant test style.

```java
@WebMvcTest(controllers = BookController.class)
class BookControllerTest {
    @Autowired MockMvc mvc;

    @MockitoBean
    BookService service;

    @Test
    void returnsBook() throws Exception {
        when(service.getById(1L)).thenReturn(new BookDto(1L, "Dune"));
        mvc.perform(get("/api/books/1")).andExpect(status().isOk());
    }
}
```

### Q14. How does the Spring Security filter chain work, and where does JWT fit?

**In short:** Every request passes through security filters first; JWT is just one way to prove who the caller is.

**Decision/guarantee:** Spring Security uses a filter chain (a sequence of checks before your controller runs).
Authentication answers "who are you?"
Authorization answers "are you allowed to do this?"
With JWT (JSON Web Token, a signed token carrying claims), a filter usually checks signature, expiry, issuer, audience, and claims.
Then it builds an authenticated `SecurityContext`.

**Failure mode:** Teams trust a JWT without checking expiry, issuer, audience, or signature.
They also put authorization only in UI or controller `if` statements.
Logging raw tokens can leak secrets.

**Follow-up:** I would ask where token validation happens, how claims map to roles, and how expired or bad tokens are handled.
I would also check token rotation or revocation if the system needs it.

```java
@Bean
SecurityFilterChain api(HttpSecurity http, JwtAuthFilter jwt) throws Exception {
    return http
        .csrf(csrf -> csrf.disable())
        .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/actuator/health/**").permitAll()
            .requestMatchers("/api/admin/**").hasRole("ADMIN")
            .anyRequest().authenticated())
        .addFilterBefore(jwt, UsernamePasswordAuthenticationFilter.class)
        .build();
}
```

---

## 5. Observability, operations, and production resilience

### Q15. How do you use Actuator health checks correctly, and how do you prevent secret leakage?

**In short:** Health checks tell your platform what to restart or what to route traffic to, so they must be simple and safe.

**Decision/guarantee:** Actuator (Spring Boot's operations endpoints) exposes health, metrics, info, and other diagnostics.
Liveness means "is this process alive, or should it be restarted?"
Readiness means "can this app take traffic right now?"
They are different questions.
Sensitive Actuator endpoints must be protected because they can leak secrets or internal details.

**Failure mode:** Teams use the same deep check for liveness and readiness.
A temporary database outage then causes mass restarts and makes things worse.
Exposing endpoints like `/actuator/env` or detailed health publicly can leak credentials or system info.

**Follow-up:** I would check probe config, endpoint exposure, auth/network rules, and separate liveness from readiness.

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "health,info,prometheus"
  endpoint:
    health:
      show-details: "never"
  health:
    probes:
      enabled: true
```

### Q16. What observability signals matter in a Spring Boot service: metrics, traces, logs, and correlation IDs?

**In short:** Metrics show numbers, logs show events, traces show where time went, and correlation IDs connect related records.

**Decision/guarantee:** Metrics (numeric measurements over time) tell you request rate, errors, saturation, and latency.
Logs tell you what happened at specific moments.
Traces show a request's path across services.
Correlation IDs help tie logs and traces together.
Micrometer (Spring's metrics facade, a common recording layer) is commonly used for metrics.
Percentiles are useful; for example, p99 latency means 99 out of 100 requests finish faster than that value.

**Failure mode:** Teams have logs but cannot answer "which dependency made p99 slow?"
Or they create too many metric labels and make monitoring expensive.
Missing trace propagation makes cross-service debugging painful.

**Follow-up:** I would check for trace headers, structured logs, RED/USE metrics, and latency percentiles instead of only averages.

```java
@RestController
class OrderController {
    private final ObservationRegistry registry;
    private final OrderService service;

    OrderController(ObservationRegistry registry, OrderService service) {
        this.registry = registry;
        this.service = service;
    }

    @GetMapping("/api/orders/{id}")
    OrderDto get(@PathVariable long id) {
        return Observation.createNotStarted("order.read", registry)
                .lowCardinalityKeyValue("endpoint", "order.get")
                .observe(() -> service.get(id));
    }
}
```

### Q17. What does graceful shutdown guarantee in Spring Boot, and what does it not guarantee?

**In short:** Graceful shutdown gives in-flight requests time to finish, but it does not magically make every background job safe.

**Decision/guarantee:** Graceful shutdown means the server stops taking new requests and waits a bit for active requests to finish.
It should work together with readiness probes, SIGTERM handling, and load balancer drain time.
It is a controlled stop, not a guarantee for all work.

**Failure mode:** The app gets SIGTERM and drops active requests immediately.
Or it closes dependencies before in-flight work is done.
Teams also wrongly assume graceful shutdown fixes long background jobs, Kafka rebalances, or non-idempotent writes.

**Follow-up:** I would check `server.shutdown=graceful`, the shutdown timeout, probe behavior, and deployment drain settings.
Long tasks should go to a durable queue.

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```

### Q18. How do you design idempotency for APIs and message consumers?

**In short:** Idempotency means doing the same operation again does not create a second unwanted effect.

**Decision/guarantee:** For APIs, a common pattern is an idempotency key (a unique request ID from the client).
Store it with a unique database constraint or saved result.
For message consumers, deduplicate by event/business ID or make the write naturally idempotent (safe to repeat).
For example, charging the same payment twice should not happen just because the client retried.

**Failure mode:** Retries after timeouts create duplicate charges, emails, or rows.
Kafka consumers may see the same message again during replay or redelivery.
In-memory dedupe caches are lost on restart.

**Follow-up:** I would ask what the business key is, where dedupe is stored, how long it is kept, and whether an upsert can replace blind inserts.

```sql
create table payment_request (
  idempotency_key varchar(128) primary key,
  request_hash varchar(64) not null,
  status varchar(32) not null,
  created_at timestamptz not null default now()
);
```

### Q19. When do you use the transactional outbox, and how do you handle Kafka duplicates, consumer lag, poison messages, and DLQ?

**In short:** Use an outbox when database changes and event publishing must stay in sync, and assume message delivery can repeat.

**Decision/guarantee:** The transactional outbox (an event table written in the same DB transaction) solves the dual-write problem.
You save business data and the outbox record together.
A separate process publishes the event later.
Kafka consumers should assume at-least-once delivery unless proven otherwise.
That means duplicates are normal and must be handled.

**Failure mode:** Publishing to Kafka directly inside a DB transaction can lose events or publish events for rolled-back data.
Duplicate messages cause repeated side effects when consumers are not idempotent.
Consumer lag (how far behind consumers are) can quietly grow until SLOs (service-level objectives, promised performance targets) break.
Poison messages (bad messages that always fail) can block processing; a DLQ (dead-letter queue) without alerts and replay becomes a graveyard.

**Follow-up:** I would check outbox relay, event IDs, dedupe strategy, lag metrics, retry limits, DLQ alerts, and replay runbooks.

```java
@Transactional
public void placeOrder(PlaceOrderCommand cmd) {
    Order order = orders.save(Order.from(cmd));
    outbox.save(OutboxEvent.pending(
        "order.placed",
        order.getId().toString(),
        json.write(order)
    ));
}
```

```java
@KafkaListener(topics = "order.placed")
public void onOrderPlaced(ConsumerRecord<String, String> record) {
    if (processedEvents.exists(record.key())) return; // idempotent consumer
    handler.handle(record.value());
    processedEvents.mark(record.key());
}
```

### Q20. How do you design caching safely, and what do you do about cache stampede or Redis outage?

**In short:** A cache makes reads faster, but you must plan for stale data, hot-key stampedes, and cache outages.

**Decision/guarantee:** Caching trades freshness and extra complexity for lower latency and less load.
A good cache design defines the key, TTL (time to live, how long data stays cached), invalidation, and fallback behavior.
For hot keys, protect against stampede (many requests rebuilding the same expired key at once).
Use jittered TTL, locks, or request coalescing (letting one request rebuild while others wait or use stale data).

**Failure mode:** Bad invalidation serves stale or wrong data.
A stampede can crush the database when a hot key expires.
If Redis is treated as required with no fallback, cache failure becomes a full outage.
A naive fallback can also overload the database.

**Follow-up:** I would ask what data can be stale, what TTL is safe, and how invalidation works.
I would also check circuit breakers, fallback behavior, and stampede protection.

```java
@Cacheable(cacheNames = "bookById", key = "#id", unless = "#result == null")
public BookDto getBook(long id) {
    return repository.findById(id).map(mapper::toDto).orElse(null);
}
```

```yaml
spring:
  cache:
    type: redis
  data:
    redis:
      timeout: 200ms
```

### Q21. How do you size HikariCP, and how do you debug high p99 latency with low CPU?

**In short:** A bigger connection pool is not always faster; high p99 with low CPU usually means your app is waiting on something.

**Decision/guarantee:** HikariCP (Spring Boot's common database connection pool) limits how many DB connections your app uses at once.
Pool size should match database capacity, query time, and transaction length.
p99 latency means 99 out of 100 requests are faster than that number.
When p99 is high but CPU is low, the app is often waiting on DB connections, locks, I/O, remote calls, or GC (garbage collection, Java memory cleanup).

**Failure mode:** Teams increase pool size blindly.
Too many connections can overload the database and make latency worse.
Ignoring timeouts and leak detection hides stuck connections.

**Follow-up:** I would check HikariCP metrics like `active`, `pending`, and timeout counts.
I would also inspect slow queries, DB locks, thread dumps, GC logs, and trace spans.

```yaml
spring:
  datasource:
    hikari:
      maximum-pool-size: 20
      minimum-idle: 5
      connection-timeout: 2000
      max-lifetime: 1800000
      leak-detection-threshold: 5000
```

### Q22. What separates senior engineers from framework users when discussing migrations, service boundaries, and ownership?

**In short:** Senior engineers think about safety, ownership, and rollback; they do not just name annotations.

**Decision/guarantee:** Senior engineers design for change and failure.
For schema changes, they use expand-and-contract (add new structure, migrate safely, remove old structure later).
They draw service boundaries around business capabilities and data ownership.
They treat framework features as tools, not the design itself.
A good answer explains invariants (rules that must always stay true), rollout safety, observability, and recovery.

**Failure mode:** Big-bang schema changes break rolling deployments.
Splitting services by technical layer creates chatty systems that still behave like one monolith.
Shared databases across services couple deployments and incidents.
Knowing annotations without knowing failure modes leads to unsafe decisions.

**Follow-up:** I would ask: what invariant must never break, who owns the data, how do we roll back, and what metric tells us the change is safe?
I would also look for the smallest reversible step.

```sql
-- Expand: add nullable/new column
alter table books add column isbn_v2 varchar(32);

-- Migrate: backfill in batches
update books set isbn_v2 = isbn where isbn_v2 is null;

-- Contract: after all readers/writers use isbn_v2
alter table books drop column isbn;
```

---

## 6. Sources used for this revision (checked 29 Nov 2026)

| Source | Type | Notes |
| --- | --- | --- |
| [JavaMakeUse — Spring Boot Interview Questions and Answers (2026 Edition)](https://www.javamakeuse.com/2026/10/spring-boot-interview-questions-and.html) | Interview guide | Useful for recurring Boot fundamentals: auto-configuration, starters, config, Actuator, slices, Boot 3.x/Jakarta, native image trade-offs. |
| [JavaMakeUse — Microservices Interview Questions for Java Developers](https://www.javamakeuse.com/2026/10/microservices-interview-questions-for.html) | Interview guide | Useful for distributed-system themes: boundaries, sync vs async, resilience patterns, saga, gateway, observability, config. |
| [Medium/ProdRescue — 50 Senior Spring Boot Microservices Questions for 2026](https://medium.com/engineering-playbook/spring-boot-microservices-interview-questions-for-senior-developers-50-questions-for-2026-8de79877af81) | Interview guide | Useful for senior production scenarios: transactions, outbox, idempotency, retries, circuit breakers, Kafka duplicates/lag/poison messages, caching, health checks, graceful shutdown, migrations, tracing. |
| [Glassdoor — Spring Boot Java interview questions](https://www.glassdoor.com/Interview/spring-boot-java-interview-questions-SRCH_KO0,16.htm) | Candidate-reported prompts | Candidate-reported source; used as a signal of recurring interview topics. Direct page content was not fully accessible during this revision because Glassdoor returned a bot-verification page. |
| [Glassdoor — Infosys Java Spring Boot Developer interview questions](https://www.glassdoor.com/Interview/Infosys-Java-Spring-Boot-Developer-Interview-Questions-EI_IE7927.0,7_KO8,34.htm) | Candidate-reported prompts | Candidate-reported source; used as a signal of employer-specific topic frequency. Direct page content was not fully accessible during this revision because Glassdoor returned a bot-verification page. |

---

## 7. Practical section — mock interview lab

### 7.1 Lab: run a 60-minute senior mock interview

Use this module as a live drill, not passive reading. Pick 6 questions: two core Spring,
two data/transaction, and two production/operations. Answer each in 90 seconds, then spend
90 seconds on failure modes and follow-ups.

```text
Round 1 (Core):        Q2 auto-config, Q7 transaction proxy
Round 2 (Data):        Q9 N+1/fetch plan, Q10 locking
Round 3 (Production):  Q19 outbox/Kafka, Q21 HikariCP/high p99 low CPU
```

**Lab output:** record yourself or write concise answers. For every question, confirm you
said: decision/guarantee, failure mode, and follow-up.

### 7.2 Break-it drills

| # | Drill | What it teaches |
| --- | --- | --- |
| 1 | Move `@Transactional` to a self-invoked private method and observe behavior. | Proxy boundaries are real. |
| 2 | Add an EAGER collection and hit a list endpoint. | Fetch shape becomes accidental. |
| 3 | Expose Actuator details publicly in a local demo, then lock it down. | Observability can leak secrets. |
| 4 | Publish to Kafka inside a DB transaction and simulate DB rollback. | Dual-write bugs are easy to create. |
| 5 | Disable Redis and send traffic to a cache-aside endpoint. | Fallback can become a stampede. |
| 6 | Set HikariCP max pool very high against a small DB. | More connections can reduce throughput. |
| 7 | Run old and new app versions against a destructive migration. | Expand-and-contract is a deployment safety rule. |

### 7.3 Deliverable

Create a personal interview sheet named `week-6-interview-notes.md` in your own workspace
(not in this repository as part of this exercise) with:

- [ ] 10 questions you can answer confidently in under 2 minutes.
- [ ] 5 questions where you only know the definition; write the missing failure mode.
- [ ] 3 production stories from your experience, each with context, decision, trade-off, and
      outcome.
- [ ] One debugging checklist for "high p99, low CPU".
- [ ] One checklist for "safe schema rollout during rolling deploy".

### 7.4 Self-check

1. Can you explain why `@Transactional` did not apply without saying "Spring bug"?
2. When would you choose optimistic locking, and what user-facing retry behavior follows?
3. What is the difference between liveness and readiness, and what breaks when they are the same?
4. Why is an outbox safer than publishing Kafka events directly inside a business transaction?
5. If p99 latency spikes but CPU is low, what are the first three metrics or traces you inspect?

---

## 8. Cheat sheet

| Topic | Senior answer in one line |
| --- | --- |
| Auto-configuration | Conditions + classpath + back-off; debug with condition report before excluding. |
| `@Transactional` | Proxy boundary, not magic; self-invocation and remote calls are common traps. |
| JPA performance | Default to LAZY, shape reads with EntityGraph/join fetch, measure SQL. |
| Locking | Optimistic for rare conflicts, pessimistic for hot invariants, never blanket-lock. |
| Security | Filter chain authenticates/authorizes; validate JWT claims and protect Actuator. |
| Tests | Use slices for speed and focus; use `@SpringBootTest` for true integration confidence. |
| Observability | Metrics + logs + traces + correlation IDs; percentiles over averages. |
| Messaging | Assume duplicates; use outbox/idempotency; monitor lag, DLQ, replay. |
| Caching | Define TTL/invalidation/fallback; protect against stampede and Redis outage. |
| Production debugging | High p99 low CPU usually means waiting — pool, locks, I/O, downstream, GC. |
