---
title: "Week 8 — Interview Questions & Answers"
track: "java"
week: 8
order: 9
type: "module"
hours: 8
summary: "Current Java interview questions with answer patterns: records, sealed hierarchies, pattern matching, virtual threads, JVM diagnosis, concurrency, collections, and company-flavoured scenario prompts."
tags: ["interview", "java-21", "java-25", "records", "sealed", "virtual-threads", "jvm", "concurrency", "scenarios"]
---

# Week 8 — Interview Questions & Answers

**Goal by Friday:** you can take any Java question, state the decision you would make, name
the guarantee the language or JVM gives you, and describe what breaks when the assumption
changes — out loud, in under two minutes, without notes.

**This is not a question bank to memorise.** Interviewers are not testing whether you have
seen a question before; they are testing whether you know which trade-off you made and what
happens when the context changes. Strong answers **answer the decision, the guarantee, and the failure mode**
in that order, then invite the follow-up. A weak answer recites a definition and stops.

| Part of the answer | What the interviewer is actually listening for |
| --- | --- |
| Decision | "I chose X here because the constraint is Y." |
| Guarantee | The language/JVM contract: what is ordered, visible, checked, or immutable |
| Failure mode | "This breaks when... I would detect it with..." |
| Follow-up | A question of your own that shows where the boundary is |

---

## 1. What changed by 2026

| Fact | What it means in an interview |
| --- | --- |
| **Java 21 (September 2023) is an LTS and is still common in production.** | Expect questions framed on 21: virtual threads, record patterns, sealed types, pattern matching for `switch`. Know what is final there. |
| **Java 25 (September 2025) is the mature current LTS target.** | It carries stable modern features such as scoped values (JEP 506). It is the safer answer when asked what you would deploy today. |
| **Java 27 (September 2026) is the newest LTS at the time of this revision.** | Know that it exists and check the JEP list before adopting it; a brand-new LTS is not automatically your production target. |
| Six-month feature releases are **not** LTS. | Do not present a feature release as a deployment target, and never claim a preview feature is production-ready because it compiled with `--enable-preview`. |
| The interview bar moved from syntax to reasoning. | "What is a record?" is now a Warm-up. "Why is your record not actually immutable, and what does the compact constructor guarantee?" is the real question. JVM and concurrency diagnosis are no longer optional. |

**Practical rule:** answer in the version the team says it runs, then name the modern
alternative and the JDK that introduced it. "On Java 21 I would use a `ReentrantLock` here;
on 24+ JEP 491 removes the pinning problem that made `synchronized` risky." That sentence is
worth more than a perfect definition.

---

## 2. Language and data-structure questions (Q1–Q8)

### Q1. `==`, `equals`, and `hashCode`: when do you use each?

**Answer:** Use `==` for primitives and for genuine identity (enums, singletons, "is this the
same object?"); use value equality for objects, and always override `hashCode` when you
override `equals`.

```java
String a = new String("x");
String b = new String("x");
a == b                  // false: two distinct objects
a.equals(b)             // true: same value
Objects.equals(a, b)    // null-safe value comparison
```

**Trade-off:** `Objects.equals` costs one method call and removes a whole class of NPEs;
identity comparison is faster but almost never the business rule. **Failure mode:** override
only `equals` and a `HashMap` will put equal objects in different buckets, so `get` returns
`null` for a key you just inserted. Use `@Override` and a record where you can — the compiler
generates a consistent pair. **Follow-up trap:** "Is `equals` symmetric for subclasses?"
`getClass()` checks break with proxies; `instanceof` checks break symmetry if a subclass adds
state. Choose deliberately and document it; records sidestep the problem because they are final.

### Q2. Why must a `HashMap` key be immutable? What makes a good key?

**Answer:** A hash-based container files a key by the hash it had at insertion time; if the
key's hash changes afterwards, the entry is still in the old bucket and effectively lost.

```java
public record AccountKey(UUID tenant, String accountNo) {
    public AccountKey {
        Objects.requireNonNull(tenant, "tenant");
        accountNo = Objects.requireNonNull(accountNo, "accountNo").strip();
    }
}

// For components that are not immutable, copy at the boundary:
public record Window(Instant from, List<String> regions) {
    public Window {
        regions = List.copyOf(regions);   // rejects null elements too
    }
}
```

**Trade-off:** `String`, `UUID`, `Long`, and records of immutable components make excellent
keys; mutable arrays and entities do not. **Failure mode:** `Map<byte[], V>` uses array
*identity*, not contents — two equal-looking arrays are different keys. Wrap them in a type
with `Arrays.equals`/`Arrays.hashCode`, or use an immutable `List<Byte>`. **Follow-up trap:**
"I mutated the key inside a `HashSet`, and now `contains` is false but iteration still shows
it." That is the expected symptom; `remove` will fail for the same reason. Re-inserting a
fresh key object is the only remedy — never mutate a key after insertion.

### Q3. Walk me through `HashMap.get` and what happens on a collision.

**Answer:** `HashMap` spreads the key's hash, masks it into a power-of-two bucket array, walks
that bucket's nodes comparing hashes then `equals`, and treeifies long buckets to bound the
worst case.

```java
int h = key.hashCode();
h ^= (h >>> 16);                     // spread high bits down
int i = (table.length - 1) & h;      // power-of-two length => cheap mask
// walk bucket i: compare hash, then key.equals(k)
```

**Trade-off:** a power-of-two table makes indexing a mask instead of a modulo, but it depends
on a good spread function; the default load factor of `0.75` trades space for fewer resizes.
A bucket becomes a red-black tree at 8 nodes **when the table is at least 64 slots**; it is
untreeified at 6. **Failure mode:** attacker-controlled keys with colliding hashes turn lookups
into O(n) chains before treeification; concurrent writes during resize can lose updates.
`ConcurrentHashMap` is the answer there — it refuses `null` keys and values and synchronises
per bin rather than the whole map. **Follow-up trap:** "Why is `String` such a common key?"
Immutable, well-distributed hash, and the hash is cached after the first computation.

### Q4. What does PECS mean, and where have you used it?

**Answer:** *Producer `extends`, Consumer `super`*: use `? extends T` when you only read `T`
values out of a collection, and `? super T` when you only write `T` values into it.

```java
public static <T> void copy(List<? super T> dst, List<? extends T> src) {
    for (T item : src) {          // producer: read T (or a subtype)
        dst.add(item);            // consumer: accept T (or a supertype)
    }
}

List<Number> numbers = new ArrayList<>();
copy(numbers, List.of(1, 2, 3));   // Integer is a Number: safe
```

**Trade-off:** wildcards buy call-site flexibility at the cost of a restricted local API.
**Failure mode:** you cannot `add` to a `List<? extends Number>` except `null`, and you cannot
read a definite `Integer` out of a `List<? super Integer>` — only `Object`. If you need both
read and write, use an invariant `List<T>`. **Follow-up trap:** "Why not `List<Object>` as the
destination?" A `List<Integer>` is not a `List<Object>`; generics are invariant precisely to
prevent adding a `String` into that `List<Integer>`. PECS preserves type safety without
throwing that flexibility away.

### Q5. Are records immutable? What does the compact constructor do?

**Answer:** A record's components are `final` and its generated accessors, `equals`,
`hashCode`, and `toString` are derived from them — but the record is only **shallowly**
immutable if a component is an array or a mutable collection.

```java
public record Money(BigDecimal amount, Currency currency) {
    public Money {
        Objects.requireNonNull(amount, "amount");
        Objects.requireNonNull(currency, "currency");
        if (amount.scale() > currency.getDefaultFractionDigits())
            amount = amount.setScale(currency.getDefaultFractionDigits(), RoundingMode.HALF_EVEN);
    }
}

public record Basket(List<String> skus) {
    public Basket { skus = List.copyOf(skus); }   // defensive copy in the compact form
}
```

**Guarantee:** in a compact constructor the parameters are reassigned, and whatever they hold
at the end is implicitly assigned to the fields. You do not write `this.amount = ...`.
**Trade-off:** `List.copyOf` rejects null *elements*, so use `Collections.unmodifiableList(new
ArrayList<>(...))` if nulls are legitimate. **Failure mode:** returning the original list from
`skus()` — then external code mutates "immutable" state. **Follow-up trap:** "Can a record
extend a class, or add instance fields?" No to both; it is implicitly `final` and its state is
exactly its components. It can implement interfaces (including `sealed` ones), declare static
members, and add methods.

### Q6. Why use a sealed hierarchy instead of an enum or the Visitor pattern?

**Answer:** A sealed type enumerates every permitted implementation, so an exhaustive `switch`
expression over it is checked by the compiler — adding a new variant breaks the build at every
place that must handle it.

```java
public sealed interface PaymentResult permits Approved, Declined, TimedOut {}

public record Approved(String authCode) implements PaymentResult {}
public record Declined(String reason) implements PaymentResult {}
public record TimedOut(Duration after) implements PaymentResult {}

String message = switch (result) {
    case Approved a  -> "approved: " + a.authCode();
    case Declined d  -> "declined: " + d.reason();
    case TimedOut t  -> "retry after " + t.after();
};
```

**Trade-off:** the hierarchy is closed to third parties; that is a feature for domain models
and a liability for extension points. `permits` can be omitted when all implementations are in
the same compilation unit. **Failure mode:** adding `default -> ...` defeats the compiler check,
so a new permitted type is silently mishandled. In Java 21 the compiler inserts a synthetic
default that throws `MatchException` if an unexpected subtype reaches the switch at runtime.
**Follow-up trap:** "What if one permitted class is `non-sealed`?" Exhaustiveness can no longer
be proven from the hierarchy alone; you must add a `default` or pattern for that open branch.

### Q7. Pattern matching and `null`: what does this switch print?

**Answer:** It prints `absent`. A pattern never matches `null`, and a Java 21 pattern switch
throws `NullPointerException` on a null selector unless you write an explicit `case null`.

```java
Object value = null;
switch (value) {
    case String s -> System.out.println(s.toUpperCase());
    case null     -> System.out.println("absent");
    default       -> System.out.println("other");
}

if (value instanceof String s && !s.isBlank()) {
    System.out.println(s);   // s is in scope here, only on the successful branch
}
```

**Guarantee:** a pattern variable is definitely assigned exactly when the pattern succeeded,
which is why `&& s.isBlank()` is safe and `||` would not be. **Trade-off:** `case null,
default ->` lets you collapse both cases, but then you lose the distinction. Record patterns
destructure nested state (`case Point(int x, int y)`) and also never match `null`. **Failure
mode:** assuming `case String s` covers null and getting an NPE in production from an upstream
API that returned null. **Follow-up trap:** "Does `case Object o` match null?" No — you still
need `case null`.

### Q8. Switch expression versus switch statement — why does it matter?

**Answer:** A switch expression is an expression: with arrow labels it has no fall-through,
it produces one value, and it must be exhaustive over an enum or sealed type.

```java
int surcharge = switch (tier) {
    case STANDARD -> 0;
    case PRIORITY -> 5;
    case URGENT   -> {
        int base = 10;
        yield base + riskFee;   // yield exits the switch case, not the method
    }
};
```

**Trade-off:** the expression form forces you to handle every case, which is a compile-time
guarantee but means adding an enum constant breaks the build — exactly what you want in a
pricing rule. **Failure mode:** the legacy colon form still falls through, and a `default`
on an enum hides newly added constants. **Follow-up trap:** "What is the difference between
`yield` and `return`?" `yield` produces the switch expression's value and execution continues
after it; `return` exits the enclosing method. Confusing them is a classic compile error.

---

## 3. Concurrency questions (Q9–Q14)

### Q9. Explain virtual threads: carriers, unmounting, and when they help.

**Answer:** A virtual thread is a JVM-managed thread that is mounted on a carrier (a
ForkJoinPool worker by default) only while it runs Java code, and unmounts when it blocks on a
JDK blocking operation so the carrier can run something else.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (Request r : requests) {
        executor.submit(() -> handle(r));   // one virtual thread per task; no pool of 10,000 OS threads
    }
}   // close waits for the submitted tasks
```

**Guarantee:** the JVM, not your code, schedules virtual threads, and blocking I/O releases
the carrier. **Trade-off:** they solve *blocking-I/O concurrency*, not CPU throughput; a tight
compute loop still consumes a carrier. **Failure mode:** attaching a platform-thread mindset —
pooling them, holding `synchronized` monitors across I/O on older JDKs, or stuffing large
per-thread state in `ThreadLocal`. **Follow-up trap:** "Do virtual threads replace
`CompletableFuture`?" No. Virtual threads let you keep straightforward blocking code;
`CompletableFuture` composes asynchronous stages. They solve different problems and are often
used together.

### Q10. `synchronized` and pinning: what changed in JDK 24 (JEP 491)?

**Answer:** On Java 21–23 a virtual thread that blocked while holding or waiting for a Java
monitor stayed mounted on its carrier — it *pinned* the carrier, defeating unmounting. JEP 491
in JDK 24 changed monitor handling so a virtual thread blocking on a `synchronized` monitor can
unmount and let the carrier run another task.

```java
// On Java 21–23, do not hold synchronized across blocking I/O:
private final ReentrantLock lock = new ReentrantLock();
lock.lock();
try {
    // short critical section only; call the remote service outside the lock
} finally {
    lock.unlock();
}
```

**Trade-off:** `synchronized` is simpler to read, but a long critical section is dangerous
regardless of the JDK. **Failure mode:** with several carriers pinned by threads waiting on the
same monitor, the scheduler cannot compensate; throughput collapses and can deadlock in
practice. **Follow-up trap:** "Is pinning gone entirely?" For Java monitors in Java code, JEP
491 removes it; native frames (JNI) and some JVM operations can still pin. On 21–23 you could
observe it with `-Djdk.tracePinnedThreads=full`; if you are on that baseline, move I/O out of
the monitor or use `ReentrantLock`.

### Q11. Should you pool virtual threads? How do you protect a 20-connection database?

**Answer:** Do not pool virtual threads — create one per task. Bound the *scarce* resource
instead, with a `Semaphore` sized to the connection pool, and fail fast when it is exhausted.

```java
var permits = new Semaphore(20);                  // matches HikariCP maximumPoolSize
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (Request r : requests) {
        executor.submit(() -> {
            if (!permits.tryAcquire(200, MILLISECONDS)) {
                return Response.tooManyRequests();  // backpressure, not a queue of 10,000
            }
            try (var con = dataSource.getConnection()) {
                return query(con, r);
            } finally {
                permits.release();
            }
        });
    }
}
```

**Guarantee:** at most 20 tasks hold a connection at once, so the database sees a load it can
serve. **Trade-off:** rejected requests during a burst; that is preferable to a timeout storm
that exhausts every layer. **Failure mode:** 10,000 virtual threads all waiting on 20
connections, each holding a transaction open while waiting on network I/O. **Follow-up trap:**
"Why not just use a fixed pool of 20 threads?" That also caps unrelated, non-database work and
keeps 10,000 tasks queued as platform-thread requests; the semaphore bounds exactly the
resource that is scarce while letting virtual threads handle the rest.

### Q12. What does `volatile` guarantee, and why does `count++` still race?

**Answer:** `volatile` guarantees visibility and ordering for that variable; it does **not**
make a compound read-modify-write atomic.

```java
private volatile boolean running = true;   // fine: single writer, visibility needed
public void stop() { running = false; }

private final AtomicLong count = new AtomicLong();
// Or LongAdder when this is a hot, contended metric:
private final LongAdder hits = new LongAdder();
```

**Guarantee:** a write to a volatile field happens-before every subsequent read of it, so a
stop flag is eventually observed. **Trade-off:** `AtomicLong` uses CAS and can waste CPU under
contention; `LongAdder` is better for counters, worse when you need a single linearisable
value at every instant. **Failure mode:** `volatile int count; count++;` still loses updates —
two threads can read the same value and write back the same increment. **Follow-up trap:** "Does
a `volatile List<T>` make its elements volatile?" No; only the reference. Use an immutable
snapshot in a volatile reference, or `AtomicReferenceArray`/`VarHandle` for element-level
semantics.

### Q13. Describe happens-before and give three ways to establish it.

**Answer:** Happens-before is a partial order: if a write happens-before a read, the read is
guaranteed to see that write and everything ordered before it — without it, the JVM may reorder
or cache freely.

| Edge | Example |
| --- | --- |
| Program order within one thread | `x = 1; volatileFlag = true;` |
| Volatile write → later volatile read of the same field | Publishing a configuration snapshot |
| Monitor unlock → later lock of the same monitor | `synchronized` blocks |
| `Thread.start()` / `join()` | Handing work to a thread and collecting the result |
| Executor submission / `Future.get()` | Writing a task object before `submit`, reading the result after `get` |
| Transitivity | Chain the edges above across threads |

```java
private volatile Config config = Config.DEFAULT;   // safe publication of an immutable object

void reload(Config fresh) {
    config = Objects.requireNonNull(fresh);        // all writes inside Config are visible
}
```

**Failure mode:** publishing a mutable object through a plain field; another thread can see a
partially constructed object. `final` fields are safely published if `this` does not escape
during construction. **Follow-up trap:** "Two threads write two separate volatile fields; if I
read both, do I see a consistent pair?" No — use one volatile reference to an immutable
snapshot so the pair is published atomically.

### Q14. What is the trap in this `CompletableFuture` pipeline?

**Answer:** `supplyAsync` with no executor uses the common `ForkJoinPool`; blocking there
starves unrelated work, and `thenApply` runs on whichever thread completed the stage —
possibly a request thread.

```java
ExecutorService io = Executors.newFixedThreadPool(32);   // bounded, dedicated

CompletableFuture<Receipt> receipt =
    CompletableFuture.supplyAsync(() -> gateway.charge(payment), io)   // blocking work: own pool
        .thenCompose(this::persist)                                    // async step: no nested CF
        .orTimeout(2, TimeUnit.SECONDS)                                // always bound the wait
        .exceptionally(ex -> Receipt.failed(ex.getMessage()));         // never hand out a failed CF
```

**Guarantee:** the blocking call runs on a pool you sized, and the failure path produces a
value. **Trade-off:** a dedicated pool needs its own bound and shutdown policy; this is where
virtual threads often simplify the design. **Failure mode:** `thenApply` where `thenCompose`
was needed leaves a `CompletableFuture<CompletableFuture<T>>`; `.join()` throws a
`CompletionException` rather than the original cause; `allOf` completes with `Void` and does
not give you the individual results; `cancel(true)` does not interrupt a task that ignores
interrupts. **Follow-up trap:** "If both stages are blocking I/O, why not just use virtual
threads?" Prefer virtual threads for straightforward sequential blocking code; use
`CompletableFuture` for genuine fan-out, racing, and composition.

---

## 4. JVM and runtime questions (Q15–Q18)

### Q15. Which garbage collector would you choose, and how would you diagnose pauses?

**Answer:** Start with the default (G1 on server-class JVMs), switch to ZGC for very large
heaps or strict tail latency, and measure before changing anything — a collector change does
not fix a leak.

| Collector | Choose it when | Watch for |
| --- | --- | --- |
| **G1** | General-purpose service; reasonable pause targets | Humongous allocations and missed pause goals |
| **ZGC** | Large heaps, sub-millisecond-ish pause requirements | More CPU and memory overhead |
| **Serial / Parallel** | Small tools, batch throughput | Stop-the-world pauses |
| **Epsilon** | Tests and benchmarks only | You run out of memory by design |

```bash
java -Xlog:gc*,safepoint:file=gc.log:time,level,tags:filecount=5,filesize=20M \
     -XX:MaxRAMPercentage=75.0 \
     -XX:+HeapDumpOnOutOfMemoryError -jar app.jar
```

**Guarantee:** GC logs and JFR give you allocation rate, promotion rate, and pause durations —
evidence, not folklore. **Failure mode:** raising the heap until pauses fit, while a static map
retains every request; no collector can collect a live reference. **Follow-up trap:** "Why did
the container get OOM-killed while the JVM thought it had memory?" Because the heap is only
part of the process footprint — metaspace, threads, direct buffers, and native memory count
against the cgroup limit. `MaxRAMPercentage` sets the heap from the container limit; do not
hard-code `-Xmx` larger than it.

### Q16. `Java heap space` versus `Metaspace`: what is your first move?

**Answer:** They are different failures: heap OOM means live objects do not fit, while metaspace
OOM means too many classes or classloaders are retained (or the limit is unrealistically low).

| Error | Likely cause | First evidence |
| --- | --- | --- |
| `Java heap space` | Leak, undersized heap, one huge allocation | Heap dump dominator tree, allocation profile |
| `GC overhead limit exceeded` | GC spending most of its time recovering very little | GC log before/after full collections |
| `Metaspace` | Classloader leak on redeploy, generated classes/proxies | `VM.classloader_stats`, JFR classloader events |
| `Direct buffer memory` | Unreleased `ByteBuffer.allocateDirect` / Netty buffers | JFR native memory and buffer pools |

```bash
jcmd <pid> VM.classloader_stats
jcmd <pid> GC.class_histogram
jcmd <pid> JFR.start name=oom settings=profile duration=120s filename=/tmp/oom.jfr
jcmd <pid> GC.heap_dump filename=/tmp/heap.hprof     # last resort: stop-the-world
```

**Trade-off:** a heap dump is decisive but disruptive; start with JFR and class histograms.
**Failure mode:** "fixing" metaspace by raising `MaxMetaspaceSize` while a webapp classloader
is retained by a static reference in a thread pool — the leak just grows larger. **Follow-up
trap:** "Does a GC run collect classes?" Only when their defining classloader becomes
unreachable. That is why classloader leaks survive many redeploys.

### Q17. Classloaders: how can the same class name fail a cast?

**Answer:** A class is identified by its binary name **and** its defining loader; the same
bytes loaded by two loaders produce two unrelated types, so a cast between them throws
`ClassCastException`.

**Guarantee:** standard delegation is parent-first: a loader asks its parent before defining a
class itself, which keeps core JDK types shared. **Trade-off:** frameworks need child-first or
context-loader tricks to isolate plugin versions. **Failure mode:** `ClassNotFoundException`
when the loader cannot find a class at load time; `NoClassDefFoundError` when a class was found
earlier but its initialisation failed and a later use links against the broken definition.
**Follow-up trap:** "Where does the thread context classloader matter?" ServiceLoader, JDBC
drivers, and frameworks use it to discover implementations from plugin jars. Clearing it on a
pooled thread after a webapp is undeployed is a classic metaspace leak fix; holding it is the
classic cause.

### Q18. JFR or a Java agent in production — what would you use?

**Answer:** Use JDK Flight Recorder first: it is built into the JVM, designed for low-overhead
continuous recording, and needs no bytecode changes. Reach for an agent when you truly need
instrumentation that the JDK does not expose.

```bash
java -XX:StartFlightRecording=filename=app.jfr,settings=profile -jar app.jar
jcmd <pid> JFR.start name=investigate settings=profile duration=60s filename=/tmp/investigate.jfr
jcmd <pid> JFR.dump name=investigate filename=/tmp/investigate.jfr
```

**Guarantee:** JFR events cover allocations, GC, locks, I/O, and classloading with consistent
timestamps — enough to answer most "why is it slow?" questions. **Trade-off:** an agent using
`premain`/`agentmain` and `Instrumentation` can rewrite bytecode and observe anything, but it
changes the runtime, adds overhead, and may conflict with other agents. Class redefinition can
change method bodies but not the class schema (no new fields). **Failure mode:** attaching an
APM agent straight into a latency-critical fleet without a canary and an overhead measurement.
**Follow-up trap:** "Can you add a field to a running class with an agent?" No — schema changes
require a new classloader or a restart.

---

## 5. Design, API and scenario questions (Q19–Q23)

> The last three prompts are **company-flavoured themes** drawn from candidate-reported
> interview questions, not verified transcripts. Treat them as practice scenarios, not as
> statements about any employer's process.

### Q19. When do you choose a checked exception, an unchecked exception, or a typed result?

**Answer:** Checked for a recoverable external condition the caller must handle; unchecked for
programming errors; a typed result for an expected business outcome that callers will routinely
branch on.

```java
public sealed interface TransferOutcome permits TransferOutcome.Sent, TransferOutcome.Refused {
    record Sent(String reference) implements TransferOutcome {}
    record Refused(Reason reason) implements TransferOutcome {}
    enum Reason { INSUFFICIENT_FUNDS, ACCOUNT_CLOSED, LIMIT_EXCEEDED }
}
// Unchecked: IllegalArgumentException for a malformed account number (a bug in the caller)
// Checked: a domain-specific IOException equivalent only if the API contract requires handling
```

**Trade-off:** checked exceptions make the contract explicit but pollute signatures and lambdas;
typed results show up in every branch. **Failure mode:** `catch (Exception e) {}`, throwing
`new RuntimeException(e.getMessage())` and losing the cause, or logging the same failure at
three layers. **Follow-up trap:** "Does an exception roll back a Spring transaction?" By default
unchecked exceptions roll back and checked ones do not — a detail worth knowing before you
choose.

### Q20. How do you evolve a public API without breaking consumers?

**Answer:** Treat binary, source, and behavioural compatibility as three separate promises, and
change only what you are willing to support for years.

| Change | Binary | Source | Safe approach |
| --- | --- | --- | --- |
| Add a `default` method to an interface | ✅ | ✅ | Yes, if a sensible default exists |
| Add an abstract method to an interface | ❌ | ❌ | New interface, or a `default` that delegates |
| Add a method to a class | ✅ | ✅ | Yes |
| Widen a parameter / narrow a return | ❌ | ❌ | Add an overload instead |
| Add a component to a public `record` | ❌ | ❌ | New record type, or a builder/factory with a compatibility constructor |
| Remove or rename a public member | ❌ | ❌ | Major version only, after deprecation |

```java
@Deprecated(forRemoval = true, since = "2.4")
public Money total() { return legacyTotal(); }   // compiler warns internal callers
```

**Guarantee:** `@Deprecated(forRemoval = true)` gives every in-repo caller a warning while
external code keeps compiling. **Failure mode:** changing a record's components silently
changes its generated `equals`, `hashCode`, `toString`, canonical constructor, and JSON shape.
**Follow-up trap:** "Is adding a field to a serialised class safe?" Only if you control the
format and define a default for old data; otherwise it is a behavioural break even when it is
binary-compatible.

### Q21. Scenario: "Our p99 doubled after we moved to virtual threads. What do you do?"

**Answer:** I would first check whether concurrency simply reached a downstream bound — usually
the database — before blaming virtual threads.

**Interview-ready path:** (1) confirm the change window with JFR and GC logs; (2) count in-flight
requests, connection acquisitions, and wait time; (3) verify the JDK baseline for pinning; (4)
add backpressure with a semaphore sized to the pool; (5) re-measure. **Trade-off:** rejecting a
few requests quickly is better than accepting all of them and missing every deadline.
**Failure mode:** "fixing" it by pooling virtual threads at the old 200-thread size, which keeps
the same saturation but hides it, or retrying timeouts and doubling the load. **Follow-up
trap:** "How would you prove it was the database and not GC?" JFR `JavaMonitorWait` and socket
I/O events will show threads parked on connection acquisition; GC pauses would appear as
stop-the-world intervals across all threads.

### Q22. Scenario: "Fintech — how do you guarantee we never double-charge or corrupt the ledger?"

**Answer:** You do not get exactly-once from the network; you get at-least-once delivery plus
idempotency, one atomic ledger transaction, and an auditable trail.

```java
BigDecimal amount = new BigDecimal("10.25").setScale(2, RoundingMode.HALF_EVEN);
// Never double for money: 0.1 + 0.2 != 0.3 exactly.
```

```sql
CREATE TABLE money_movement (
  idempotency_key text PRIMARY KEY,
  account_id      uuid NOT NULL,
  amount_minor    bigint NOT NULL,
  created_at      timestamptz NOT NULL DEFAULT now()
);

INSERT INTO money_movement (idempotency_key, account_id, amount_minor)
VALUES (:key, :account, 1025)
ON CONFLICT (idempotency_key) DO NOTHING;   -- retry returns the original result, not a second debit
```

**Guarantee:** a unique constraint on the idempotency key makes a duplicate debit impossible
even if the client retries after a timeout. Store money as `BigDecimal` with a fixed scale or as
minor units in a `long`, and write balanced debit/credit entries in one transaction. **Trade-off:**
an outbox adds a polling or relay component; in exchange you avoid the "database committed,
message did not" gap. **Failure mode:** putting an external payment call and a local database
commit under one "transaction" — there is no rollback for the remote side. **Follow-up trap:**
"Does an idempotency key need a TTL?" Long enough to cover every possible retry window;
shortening it to save storage reintroduces duplicate charges.

### Q23. Scenario: "Enterprise service — legacy Java, slow startup, memory creep after each redeploy, 200 endpoints to preserve."

**Answer:** I would establish the runtime version and evidence first, then fix the specific
cause rather than tuning flags blindly.

**Interview-ready path:** capture JFR and GC logs across two redeploys; if metaspace grows
monotonically, inspect `VM.classloader_stats` and look for a thread, `ThreadLocal`, or static
map retaining the old webapp loader. Keep the build target at `--release 21` if production runs
21, even when building on 25, and use contract tests plus `@Deprecated(forRemoval = true)` for
endpoint changes. **Trade-off:** a staged upgrade across versions is slower than a big-bang
migration but keeps 200 consumers working. **Failure mode:** compiling against a newer JDK API
and deploying on an older runtime, producing `NoSuchMethodError` at the first affected request;
or raising `MaxMetaspaceSize` until the container OOM-kills the process. **Follow-up trap:**
"How do you prove compatibility before cutover?" Replay recorded contract tests against both
versions, then canary and compare error rates, latency, and JVM metrics.

---

## 6. Sources used for this revision (checked 29 Nov 2026)

- **DataCamp — 61 Java interview questions:** <https://www.datacamp.com/blog/java-interview-questions>. Broad inventory used as a coverage checklist for fundamentals; answers here are original and focused on decision rules.
- **JavaMakeUse — Java 17 to 21 interview questions:** <https://www.javamakeuse.com/2026/10/java-17-to-21-interview-questions.html>. Used to check which modern-feature prompts are actually being asked: records, sealed types, pattern matching, switch expressions.
- **JavaMakeUse — 50 most asked Java questions in 2026:** <https://www.javamakeuse.com/2026/10/50-most-asked-java-interview-questions.html>. Used as a frequency signal for collection, JVM, and concurrency themes; not copied or reproduced.
- **Glassdoor — Spring Boot / Java interview questions:** <https://www.glassdoor.com/Interview/spring-boot-java-interview-questions-SRCH_KO0,16.htm>. Candidate-reported prompts; used only to identify high-throughput product-service themes, not as verified transcripts or employer statements.
- **Glassdoor — Cognizant Senior Java Developer interview questions:** <https://www.glassdoor.com/Interview/Cognizant-Senior-Java-Developer-Interview-Questions-EI_IE8014.0,9_KO10,31.htm>. Candidate-reported prompts; used only to frame the enterprise-service scenario above, not as a verified transcript.

---

## 7. Lab — run and review a mock interview (3 h)

**Spec:** pair up, ask 12 of the 23 questions at random, answer for 90 seconds each, record the
session, then score it against the rubric below. The person asking must follow up at least once
per answer with "what breaks if...?" — the follow-up is where the interview is won.

### 7.1 Starter bug to explain out loud

```java
// "Why does this cache lose entries?" — answer in under 90 seconds.
Map<String, List<String>> cache = new HashMap<>();
List<String> key = new ArrayList<>(List.of("region", "eu"));
cache.put(key.toString(), new ArrayList<>(List.of("a")));

String lookupKey = "region" + ", " + "eu";     // different string from "[region, eu]"
cache.get(lookupKey);                          // null — and the candidate must say why
```

Expected points: the key is a `String` (immutable, fine), but the *value* built with
`List.toString()` has a different format from the manual concatenation; also explain what would
happen if a mutable object were used as the key instead.

### 7.2 Evidence to gather, not guess

```bash
java -version
javac -version
jcmd <pid> VM.version
jcmd <pid> JFR.start name=mock settings=profile duration=60s filename=/tmp/mock.jfr
```

Use the recording to answer three questions with numbers: allocation rate, GC pause total, and
where threads spent their blocked time. If you cannot produce a number, you do not yet have an
answer to "why is it slow?"

### 7.3 Scoring rubric

| Criterion | Points | What earns them |
| --- | --- | --- |
| Decision | 3 | A clear first sentence with the constraint named |
| Guarantee | 3 | Correct JVM/language contract, version-aware |
| Failure mode | 3 | A concrete break and how you would detect it |
| Follow-up | 1 | A relevant question back to the interviewer |
| Brevity | 1 | Under 90 seconds, no wandering |

### 7.4 The written artefact

For each answer you scored below 7, write one paragraph: *what I said, what the correct decision
was, the guarantee I omitted, and the failure mode I will remember.* Re-answer the same question
a week later without reading your notes.

---

## 8. Break-it drills (1 h)

| # | Break it on purpose | What it teaches |
| --- | --- | --- |
| 1 | Put a mutable object in a `HashSet`, mutate it, then `contains` it | Hash buckets are fixed at insertion time |
| 2 | Add `default -> ...` to an exhaustive sealed switch, then add a permitted type | You disabled the compiler's safety net |
| 3 | Add a null component to a record using `List.copyOf` | `copyOf` rejects null elements; choose deliberately |
| 4 | On Java 21, hold `synchronized` across a 200 ms blocking call with virtual threads | Carrier pinning and scheduler starvation |
| 5 | Drop the executor argument from `supplyAsync` and block for 2 seconds | Common-pool starvation in otherwise unrelated code |
| 6 | Remove the semaphore from the virtual-thread database demo and watch the pool saturate | Bound the resource, not the thread factory |
| 7 | Add a component to a public record and count every consumer that breaks | Records are API, not just syntax |
| 8 | Raise `MaxMetaspaceSize` instead of fixing a retained classloader | The leak follows the limit |

---

## 9. Deliverable — the interview rehearsal pack

- [ ] All 23 questions answered aloud at least once, recorded, each under 120 seconds
- [ ] One page per weak answer: decision, guarantee, failure mode, and the follow-up you missed
- [ ] Three live demonstrations: mutable key, pinned carrier or bounded-database semaphore, and a GC/JFR reading
- [ ] Three company-flavoured scenario answers (product, fintech, enterprise) with a metric and a trade-off each
- [ ] Version-aware statements checked against the JDK you actually run — no preview feature presented as production-ready
- [ ] This file's sources section re-checked and dated if you revise the answers later
- [ ] A two-week plan for your three lowest-scoring topics, with a practice date for each

---

## 10. Self-check

1. Why does overriding `equals` without `hashCode` break a `HashMap`, not just a unit test?
2. What exactly does a compact constructor guarantee, and what does it *not* deep-copy?
3. When does `sealed` + exhaustive switch beat an enum or a Visitor, and when is it too rigid?
4. What does `case null` change in a Java 21 pattern switch?
5. On Java 21 versus Java 24, what happens when a virtual thread blocks inside `synchronized`?
6. Why do you bound a database with a semaphore rather than pool virtual threads?
7. What does `volatile` guarantee, and what is the smallest fix for `volatile int count; count++`?
8. Name three happens-before edges and explain why an immutable snapshot in a volatile reference solves the two-field problem.
9. What is the `supplyAsync` executor trap, and which stage runs on the completing thread?
10. For a metaspace OOM after redeploy, what do you inspect before changing any flag?
11. Why can the same class name fail a cast, and which classloader do frameworks use for discovery?
12. In the fintech scenario, what is the guarantee that makes a retry safe, and why is "exactly once" the wrong promise?

---

## 11. Cheat sheet

| Asked about | Lead with |
| --- | --- |
| Equality | Decision: value vs identity. Guarantee: the `equals`/`hashCode` contract. Failure: mutating a key |
| Records | Shallow immutability; compact constructor normalises parameters; defensive copy collections |
| Sealed types | Closed hierarchy; exhaustive switch; no `default` unless a branch is `non-sealed` |
| Pattern matching | Patterns never match null; Java 21 pattern switch needs `case null` |
| Virtual threads | Unmount on blocking I/O; one per task; bound scarce resources with a semaphore |
| Pinning | 21–23: `synchronized` pins a carrier; JEP 491 in 24 fixes Java monitors |
| `volatile` | Visibility and ordering, not atomicity; use atomics or an immutable snapshot |
| `CompletableFuture` | Own executor for blocking work; `thenCompose`; `orTimeout`; handle exceptions |
| GC / OOM | Measure with JFR and `-Xlog:gc*`; distinguish heap, metaspace, and native limits |
| API change | Binary, source, behavioural; `default` methods; deprecate; records are contracts |
| Scenario question | State the bound, the guarantee, the failure mode, and the metric that proves it |
