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
the failure mode behind it, and a production-minded follow-up — not just a framework
definition.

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

| Part | What to say | Why it scores |
| --- | --- | --- |
| **Decision/guarantee** | State the rule, boundary, or guarantee first. | Shows you know what the system actually promises. |
| **Failure mode** | Explain what breaks when the rule is ignored. | Shows production experience, not memorisation. |
| **Follow-up** | Name the metric, test, or trade-off you would check next. | Shows judgment and operational maturity. |

Use concrete examples. If you mention `@Transactional`, explain the proxy boundary. If you
mention caching, explain invalidation and stampede risk. If you mention Kafka, explain
duplicates and idempotency. The goal is to prove that the annotation is not the design.

---

## 2. Core Spring Boot and application model

### Q1. What does `@SpringBootApplication` actually expand to, and why does package scanning matter?

**Decision/guarantee:** `@SpringBootApplication` is a composed annotation: it includes
`@SpringBootConfiguration` (a specialised `@Configuration`), `@EnableAutoConfiguration`,
and `@ComponentScan`. Component scanning starts at the package of the class declaring the
annotation and walks downward through subpackages. That gives you a predictable default:
put the main application class at the root package and keep feature packages beneath it.

**Failure mode:** If the main class lives in a narrow subpackage, beans in sibling or parent
packages are silently not scanned. Developers then "fix" the problem by adding random
`@ComponentScan` overrides, creating duplicate beans or unclear ownership. Another common
failure is scanning too broadly in large modular systems, which slows startup and pulls in
unwanted test or infrastructure beans.

**Follow-up:** I would ask where the application root package is, whether component scanning
is intentionally narrowed, and whether startup logs or `ApplicationContext` inspection show
missing or duplicate beans.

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

**Decision/guarantee:** Auto-configuration classes are imported through Boot's
auto-configuration import mechanism and guarded by conditions such as
`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`, and
`@ConditionalOnWebApplication`. Boot contributes infrastructure when the classpath and
environment suggest it is needed, but backs off when the application provides its own bean
or when conditions are not met.

**Failure mode:** The most common failure is "magic" debugging: developers see an unexpected
`DataSource`, `ObjectMapper`, security filter chain, or HTTP client and start excluding
auto-configurations blindly. That can hide the real cause, such as a stray dependency, a
profile-specific property, or a custom bean with the wrong type. Another failure is
assuming auto-configuration runs before all user config in a simplistic way; the real
behavior is condition evaluation.

**Follow-up:** I would turn on condition evaluation with `--debug` or
`debug=true`, inspect the auto-configuration report, check `@ConditionalOnMissingBean`
boundaries, and verify classpath dependencies before excluding anything.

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

**Decision/guarantee:** A starter is a curated dependency descriptor that pulls in a coherent
set of libraries and usually the auto-configuration needed to wire them. A BOM, or bill of
materials, manages compatible versions across that dependency graph. Starters solve "what
should I include?"; BOMs solve "which versions work together?"

**Failure mode:** Teams bypass starters and pin random versions, then hit classpath conflicts,
`NoSuchMethodError`, or incompatible Jackson/Hibernate/Spring Security combinations. Another
failure is adding multiple starters that bring overlapping infrastructure without
understanding the resulting auto-configurations.

**Follow-up:** I would inspect dependency management with `mvn dependency:tree` or Gradle
dependency insight, confirm Boot-managed versions, and justify any explicit override.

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

**Decision/guarantee:** Boot resolves configuration from multiple sources with a defined
precedence: command-line arguments and certain runtime sources can override environment
variables, which override config files, which override defaults. `@ConfigurationProperties`
binds a group of related settings into a typed structure, giving validation, cohesion, and
clear ownership. `@Value` is acceptable for a small, isolated value.

**Failure mode:** Scattered `@Value("${...}")` fields create invisible configuration
contracts and brittle defaults. Precedence confusion causes "works locally, fails in prod"
because an env var, profile file, or container argument overrides an expected value. Another
failure is mutable configuration beans shared across threads.

**Follow-up:** I would ask where the value is set in each environment, inspect
`/actuator/env` carefully in a safe environment, and prefer validated `@ConfigurationProperties`
for any non-trivial config group.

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

**Decision/guarantee:** The default Spring bean scope is singleton: one instance per
`ApplicationContext`. Other scopes include prototype, request, session, and application in
web contexts. Scope controls instance lifecycle and visibility, not concurrency. A singleton
bean is safe only if its state is safely shared or immutable.

**Failure mode:** Developers put mutable request-specific state in singleton fields, causing
data races, cross-user leakage, or nondeterministic bugs under load. Prototype scope is also
misused as a "thread-safety fix" when the real issue is shared mutable state or incorrect
lifecycle management.

**Follow-up:** I would inspect bean fields for mutable state, confirm whether the object is
stateless, and move request state to method locals, parameters, or properly scoped beans.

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

**Decision/guarantee:** Constructor injection makes required dependencies explicit, supports
immutability, enables easy unit testing, and lets the container fail fast when a dependency
is missing. A circular dependency usually means the object graph or domain boundary is wrong;
the preferred fix is redesign, not hiding the cycle.

**Failure mode:** Field injection hides dependencies and allows partially constructed objects
in tests. Circular dependencies often get "fixed" with `@Lazy`, setter injection, or
service-locator tricks, which mask the design smell. The cycle usually resurfaces as startup
fragility, unclear ownership, or transactional/lifecycle surprises.

**Follow-up:** I would ask what business responsibility each class owns, whether an event, a
third collaborator, or an extracted domain service can break the cycle, and whether the
dependency is truly required at construction time.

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

**Decision/guarantee:** In common Spring proxy-based AOP, `@Transactional` is applied when a
call crosses the proxy boundary. The proxy starts or joins a transaction according to
attributes, then commits or rolls back based on outcome. A self-invocation — `this.method()`
inside the same class — bypasses the proxy, so transactional, security, async, and cache
annotations on the target method may not apply.

**Failure mode:** Developers annotate a private/internal method, call it from another method
in the same bean, and assume a transaction exists. Writes may run outside the expected
transaction, rollbacks may not happen, or lazy-loading behaviour changes unexpectedly. The
bug is dangerous because code review often misses it.

**Follow-up:** I would check call paths, proxy mode, method visibility, and whether the
transaction boundary belongs in a separate collaborator with a clear public method.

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

**Decision/guarantee:** Propagation decides how a method participates in an existing
transaction (`REQUIRED`, `REQUIRES_NEW`, etc.). Isolation decides what concurrent anomalies
the database transaction protects against. Rollback rules decide which exceptions trigger
rollback. These are database and proxy semantics; they do not make remote calls atomic.

**Failure mode:** `REQUIRES_NEW` can surprise teams by committing audit records even when the
outer business transaction rolls back. Default rollback is typically for runtime exceptions;
checked exceptions may not roll back unless configured. Putting `@Transactional` on a
controller or making remote HTTP/Kafka calls inside a long DB transaction holds connections,
extends lock time, and creates partial side effects.

**Follow-up:** I would ask what must be atomic, what can be eventually consistent, where the
transaction ends, and whether remote calls should happen after commit via outbox or domain
event handling.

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

**Decision/guarantee:** `LAZY` defers association loading until accessed; it is usually the
safer default for collections and many to-one associations that are not always needed.
`EAGER` loads immediately and can explode query shape. N+1 happens when one query loads N
parents and each parent triggers an additional query for children. `join fetch` and
`EntityGraph` let you shape reads for a specific use case.

**Failure mode:** EAGER mappings create unpredictable query graphs and accidental large loads.
LAZY mappings cause N+1 in serializers, logs, or loops when developers access relations
outside a well-designed query. Join fetch on multiple collections can produce Cartesian
product explosions; EntityGraphs can also be overused without understanding the resulting SQL.

**Follow-up:** I would enable SQL logging in development, inspect actual queries, measure row
counts, and choose per-query fetch plans rather than making every association EAGER.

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

**Decision/guarantee:** Optimistic locking assumes conflicts are rare. It uses a version
field and fails at commit time when another transaction updated the same row. Pessimistic
locking assumes conflicts are likely or costly and acquires database locks during the read or
update. Optimistic locking scales better for most read-heavy systems; pessimistic locking can
be necessary for strict contention hotspots.

**Failure mode:** Optimistic locking without retry/UX handling causes user-visible
"update failed" errors. Pessimistic locking used broadly causes lock waits, deadlocks, and
throughput collapse. Developers also confuse Java synchronized blocks with database
concurrency control; they solve different problems.

**Follow-up:** I would ask about conflict rate, business cost of lost update, retry
strategy, lock timeout, and whether the invariant can be modeled as a single atomic SQL
statement instead.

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

**Decision/guarantee:** Spring Boot 3.x uses Jakarta EE APIs and has Java 17 as the
baseline. That means `javax.*` namespaces for Jakarta-managed APIs moved to `jakarta.*`, and
libraries must be compatible with that line. Boot 4.x exists in the current Spring Boot
line, but migration decisions should be based on the official release notes and your
dependency compatibility matrix, not assumptions copied from old Boot 2.x guides.

**Failure mode:** Teams upgrade the Boot version but leave old dependencies that still expect
`javax.persistence`, `javax.servlet`, or incompatible transitive APIs. The result is compile
errors, runtime classpath failures, or subtle behavior differences in validation, security,
and persistence. Another failure is treating "Boot upgrade" as a single dependency bump
instead of a platform migration.

**Follow-up:** I would check Java version, dependency compatibility, Jakarta namespace
migration, third-party starters, test coverage, and the official Boot migration guide before
estimating the work.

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

**Decision/guarantee:** Native images can offer faster startup and lower memory footprint,
which is useful for short-lived processes, CLI tools, serverless-style workloads, and some
scale-to-zero scenarios. They are a deployment trade-off, not a default performance upgrade
for every service.

**Failure mode:** Teams choose native images for long-running services without measuring the
actual bottleneck. Build times increase, observability/profiling workflows change, dynamic
reflection/resource access can require hints, and some libraries behave differently. You can
win startup time and lose developer feedback speed or runtime flexibility.

**Follow-up:** I would benchmark JVM vs native with the same workload, measure startup,
steady-state throughput, memory, build pipeline cost, and verify observability and library
compatibility.

```bash
# Example build flow; exact plugin/config depends on project setup
./mvnw -Pnative native:compile
./target/library-service
```

### Q13. How do you choose between `@SpringBootTest`, `@WebMvcTest`, `@DataJpaTest`, and mock bean annotations?

**Decision/guarantee:** Test slices load only the part of the application needed for a
specific layer. `@SpringBootTest` loads a broader context for integration behavior.
`@WebMvcTest` focuses on MVC/web layer components. `@DataJpaTest` focuses on JPA mapping and
repository behavior. Mock bean annotations replace collaborators, but they should be used
carefully because excessive mocking can hide wiring and contract problems.

**Failure mode:** Teams use `@SpringBootTest` for everything and get slow, flaky suites. Or
they mock every dependency in slice tests and prove nothing about serialization, validation,
SQL, transaction boundaries, or security filters. Another common migration issue: Boot 3.4+
introduced `@MockitoBean` as the modern replacement direction in Spring Boot's testing
support; older codebases may still use `@MockBean`, so I check the project's Boot version
before renaming annotations.

**Follow-up:** I would ask what behavior the test is proving, what should be real, what can
be mocked, and whether the suite has the right pyramid balance.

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

**Decision/guarantee:** Spring Security processes requests through a chain of servlet filters
before they reach the controller. Authentication establishes who the caller is; authorization
decides whether that identity can perform an action. In JWT-based APIs, a filter typically
validates token signature, expiry, issuer/audience, and claims, then builds an authenticated
`SecurityContext`.

**Failure mode:** Teams treat JWT as "logged in" without validating expiry, issuer, audience,
signature, or claim mapping. Another failure is putting business authorization only in UI
code or controller conditionals instead of enforcing it consistently in the security chain
and service/domain rules. Logging raw tokens is a serious secret leak.

**Follow-up:** I would ask where token validation happens, how claims map to authorities, how
token rotation/revocation is handled, and what happens on expired or malformed tokens.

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

**Decision/guarantee:** Actuator exposes operational endpoints for health, metrics, info, and
diagnostics. Liveness answers "should the process be restarted?" Readiness answers "should it
receive traffic?" They are different decisions. Health details and sensitive endpoints must be
protected because they can leak internal topology, credentials, or environment data.

**Failure mode:** Teams point liveness and readiness at the same deep dependency check. A
temporary database outage then causes mass restarts, making the incident worse. Another
failure is exposing `/actuator/env`, `/actuator/configprops`, heap dumps, or detailed health
to the public internet, leaking secrets or sensitive system details.

**Follow-up:** I would inspect probe configuration, endpoint exposure, auth/network rules, and
whether health groups separate liveness from readiness.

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

**Decision/guarantee:** Metrics tell you rates, errors, saturation, and latency distributions.
Logs tell you discrete events. Traces tell you where time went across service boundaries.
Correlation IDs tie related events together. Micrometer is the metrics facade in the Spring
ecosystem; tracing integrations propagate context through HTTP and messaging boundaries.

**Failure mode:** Teams log everything but cannot answer "which dependency caused p99
latency?" Or they have metrics without labels/cardinality discipline, creating expensive
monitoring. Missing correlation/trace propagation makes cross-service incidents impossible to
debug because each log line looks isolated.

**Follow-up:** I would check for request IDs, trace propagation headers, RED/USE metrics,
structured logs, and whether dashboards show latency percentiles rather than only averages.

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

**Decision/guarantee:** Graceful shutdown allows the server to stop accepting new requests and
gives in-flight requests a configured window to complete. With container orchestration, it
should be coordinated with readiness probes, SIGTERM handling, and load balancer drain time.

**Failure mode:** The process receives SIGTERM, drops active requests immediately, or closes
dependencies before in-flight work finishes. Another failure is assuming graceful shutdown
solves long-running background jobs, Kafka consumer rebalances, or non-idempotent writes.
It does not.

**Follow-up:** I would check `server.shutdown=graceful`, shutdown timeout, probe behavior,
deployment drain settings, and whether long tasks are moved to durable queues.

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 20s
```

### Q18. How do you design idempotency for APIs and message consumers?

**Decision/guarantee:** Idempotency means repeating the same logical operation has the same
effect as performing it once. For APIs, this is often implemented with an idempotency key and
a durable uniqueness constraint or stored result. For consumers, it means deduplicating by
event/business ID or making the write naturally idempotent.

**Failure mode:** Retries after timeouts create duplicate charges, duplicate emails, or
duplicate rows. Consumers that "just process Kafka messages" reapply side effects when
offsets replay or publishers redeliver. In-memory dedupe caches are not durable and fail on
restart.

**Follow-up:** I would ask what the business key is, where dedupe is stored, how long it is
retained, and whether the operation can be made upsert/compare-and-set instead of blindly
insert.

```sql
create table payment_request (
  idempotency_key varchar(128) primary key,
  request_hash varchar(64) not null,
  status varchar(32) not null,
  created_at timestamptz not null default now()
);
```

### Q19. When do you use the transactional outbox, and how do you handle Kafka duplicates, consumer lag, poison messages, and DLQ?

**Decision/guarantee:** The transactional outbox solves the dual-write problem: write domain
state and an outbox record in the same database transaction, then publish asynchronously.
Kafka consumers should assume at-least-once delivery unless proven otherwise. Consumer lag,
poison messages, and DLQ handling are operational design choices, not afterthoughts.

**Failure mode:** Publishing directly to Kafka inside a DB transaction can lose or duplicate
events relative to the committed state. Duplicate delivery causes repeated side effects when
consumers are not idempotent. Consumer lag hides growing backlog until SLOs break. Poison
messages block partitions or infinite-retry loops; DLQs without replay/runbook become message
graveyards.

**Follow-up:** I would check outbox relay ordering, event IDs, dedupe strategy, lag metrics,
retry budget, DLQ alerting, and replay procedure.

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

**Decision/guarantee:** Caching trades freshness and complexity for latency and load
reduction. A correct cache design defines key, TTL, invalidation, consistency tolerance, and
fallback behavior. For hot keys, stampede protection (singleflight/locks/jittered TTL) is as
important as hit rate.

**Failure mode:** Caches without invalidation serve stale or unauthorized data. Stampedes
occur when a hot key expires and many requests rebuild it simultaneously, crushing the DB.
If Redis is treated as mandatory with no fallback, a cache outage becomes a total service
outage. If fallback is naive, the DB gets a thundering herd.

**Follow-up:** I would ask about TTL, cache-aside vs write-through, stale-while-revalidate,
request coalescing, circuit breaker/fallback, and what data is safe to serve stale.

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

**Decision/guarantee:** A connection pool is a concurrency throttle, not a performance
multiplier. HikariCP pool size should be based on database capacity, query time, transaction
duration, and downstream contention. High p99 latency with low CPU often means waiting: on
database connections, locks, remote calls, GC pauses, I/O, or thread pool exhaustion.

**Failure mode:** Teams increase pool size blindly. More connections can increase DB context
switching, lock contention, and queueing, making latency worse. Another failure is ignoring
`connectionTimeout`, `maxLifetime`, and leak detection. Low CPU can fool teams into scaling
application pods when the real bottleneck is PostgreSQL, a slow external dependency, or a
blocked pool.

**Follow-up:** I would inspect HikariCP metrics (`active`, `pending`, `timeout`), database
locks/slow queries, thread dumps, GC logs, and trace spans around remote calls.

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

**Decision/guarantee:** Senior engineers design for change and failure. They use
expand-and-contract migrations so old and new code can coexist. They define service
boundaries by business capability and data ownership, not by layers. They treat framework
features as tools, not architecture. A senior answer explains invariants, rollout safety,
observability, and failure recovery.

**Failure mode:** Big-bang schema changes break rolling deployments. Services split by
technical layer create chatty distributed monoliths. Shared databases across "microservices"
couple deployments and incidents. Framework users can recite annotations but cannot explain
why a transaction boundary, cache, or retry is safe.

**Follow-up:** I would ask: what invariant must never be violated, who owns the data, how do
we roll back, what metric tells us the change is safe, and what is the smallest reversible
step?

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
