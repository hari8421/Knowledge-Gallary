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

**Goal by Friday:** take any Java question and answer it in under two minutes, without notes. Say what you would choose, why Java or the JVM backs that choice, and what changes when the situation changes.

**This is not a question bank to memorise.** Interviewers already know the questions. They want to see how you think when the details shift. Strong answers **answer the decision, the guarantee, and the failure mode** in that order. Then they invite the next question. A weak answer recites a definition and stops.

| Part of the answer | What the interviewer is listening for |
| --- | --- |
| Decision | "I chose X because the constraint is Y." |
| Guarantee | What Java promises: what is ordered, visible, checked, or fixed |
| Failure mode | "It breaks when... I would spot it with..." |
| Follow-up | A question back that shows you know the boundary |

---

## Plain-English glossary

- **Identity:** Two references point at the very same object in memory.
- **Value equality:** Two objects hold the same data, even though they are separate objects.
- **Hash bucket:** A slot in a hash map where entries with similar hashes are stored.
- **Wildcard (`?`):** A generic type that means "some type," not one specific type.
- **Record:** A small class whose fields are listed in its header; Java writes the boring methods.
- **Sealed type:** A type that lists exactly which classes are allowed to implement it.
- **Pattern matching:** Check a value's type and bind it to a variable in one step.
- **Virtual thread:** A very cheap thread that the JVM parks and resumes as needed.
- **Carrier thread:** A real operating-system thread that runs virtual threads one at a time.
- **Pinning:** A virtual thread stuck on its carrier while it waits for something.
- **Backpressure:** Telling callers "not now" instead of accepting unlimited work.
- **`volatile`:** A field marker that makes writes visible to other threads quickly.
- **Happens-before:** The rule that says one write must be seen by a later read.
- **Metaspace:** Native memory where the JVM stores class definitions.
- **Classloader:** The object that loads a class and forms part of that class's identity.
- **Garbage collector:** The JVM part that frees objects nobody can reach any more.

---

## 1. What changed by 2026

- **Java 21 (September 2023) is a long-term support (LTS) release and is still common in production.** Expect questions built on 21: virtual threads, record patterns, sealed types, and `switch` patterns. Know what is final there.
- **Java 25 (September 2025) is the current mature LTS target.** It carries stable features such as scoped values (a safe way to pass context down a call chain, JEP 506). JEP is the numbered proposal that tracks each Java feature. It is the safer answer when asked what you would deploy today.
- **Java 27 (September 2026) is the newest LTS at this revision.** Know that it exists, then check the JEP list before adopting it. A new LTS is not automatically your production target.
- **Six-month feature releases are not LTS.** Do not call one a deployment target. A preview flag does not make a feature production-ready.
- **The bar moved from syntax to reasoning.** "What is a record?" is a warm-up. "Why is your record not really immutable?" is the real question. JVM and concurrency diagnosis are no longer optional.

**Practical rule:** answer in the version the team actually runs. Then name the modern option and the JDK that added it. For example: "On Java 21 I would use a `ReentrantLock`; on 24+, JEP 491 removes the pinning problem that made `synchronized` risky." That sentence beats a perfect definition.

---

## 2. Language and data-structure questions (Q1–Q8)

### Q1. `==`, `equals`, and `hashCode`: when do you use each?

**In short:** Use `==` when you mean "same object," and `equals` when you mean "same value."

Think of two cinema tickets with the same seat printed on them. They are two pieces of paper, but they mean the same seat. `==` asks if it is the same piece of paper. `equals` asks if the seat matches.

- Use `==` for primitives (plain values like `int`) and for enums or singletons (one instance only).
- Use `equals` for objects when their contents should match.
- Override `hashCode` (the number a map uses to file a key) whenever you override `equals`.

```java
String a = new String("x");
String b = new String("x");
a == b                  // false: two distinct objects
a.equals(b)             // true: same value
Objects.equals(a, b)    // null-safe value comparison
```

**Trade-off:** `Objects.equals(a, b)` costs one method call and cannot throw on `null`. Identity checks are faster, but "same object" is rarely the business rule.

**Failure mode:** override `equals` alone and a `HashMap` (a key-to-value store that files keys by a number) puts equal keys in different buckets. `get` then returns `null` for a key you just inserted. Use `@Override`, and prefer a record where you can; Java writes the matching pair for you.

**Follow-up trap:** "Is `equals` symmetric (does `a.equals(b)` match `b.equals(a)`) for subclasses?" A `getClass()` check breaks with proxy objects. An `instanceof` check breaks when a subclass adds state. Pick one on purpose and document it. Records avoid the issue because they are `final` (cannot be extended).

### Q2. Why must a `HashMap` key be immutable? What makes a good key?

**In short:** A map files a key using its hash at insertion time. Change the key later and the map cannot find its own entry.

Imagine a library shelf labelled by a book's title. If you repaint the spine with a new title, the shelf label no longer leads you to it. That is what happens when a key changes.

- Good keys: `String`, `UUID`, `Long`, or records made only from immutable (unchangeable) parts.
- Bad keys: arrays, entities, or anything whose value can change after insertion.
- If a field can change, copy it into an unchangeable form at the boundary.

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

**Trade-off:** a copy costs a little memory. It buys a key that stays filed in the right place forever.

**Failure mode:** `Map<byte[], V>` compares array identity, not contents. Two arrays that look alike are two keys. Wrap the array in a type using `Arrays.equals` and `Arrays.hashCode`, or use an immutable `List<Byte>`.

**Follow-up trap:** "I changed a key inside a `HashSet`, so `contains` is false but iteration still shows it." That is exactly what should happen; `remove` fails too. Insert a fresh key object again. Never mutate a key after insertion.

### Q3. Walk me through `HashMap.get` and what happens on a collision.

**In short:** Java turns the key's hash into a shelf number, checks that shelf, then compares the real keys.

Picture a wall of numbered pigeonholes. The hash picks the hole. If several letters land there, you read each one until the name matches.

- Java spreads the hash so the high bits help choose the shelf.
- A power-of-two array size lets it use a fast mask (a bit trick) instead of division.
- A collision (two hashes picking the same shelf) means walking that shelf's list.
- A long list becomes a tree at 8 nodes, but only once the table has at least 64 slots.

```java
int h = key.hashCode();
h ^= (h >>> 16);                     // spread high bits down
int i = (table.length - 1) & h;      // power-of-two length => cheap mask
// walk bucket i: compare hash, then key.equals(k)
```

**Trade-off:** a power-of-two table is fast to index but needs a good spread function. The default load factor (how full the map gets before it grows) of `0.75` trades space for fewer resizes.

**Failure mode:** attacker-chosen keys with the same hash make lookups O(n). O(n) means the work grows with the number of items — twice the data, about twice the work. Concurrent writes during a resize can also lose updates. Use `ConcurrentHashMap`; it rejects `null` keys and values and locks one bucket at a time.

**Follow-up trap:** "Why is `String` such a common key?" It is immutable, its hash is spread well, and Java caches that hash after the first calculation.

### Q4. What does PECS mean, and where have you used it?

**In short:** PECS means "Producer `extends`, Consumer `super`." Read from `? extends`, write to `? super`.

Think of a conveyor belt. A producer puts items on it; a consumer takes them off. If you only take items, a belt of that type or a subtype is fine. If you only put items, the belt must accept your type or a supertype.

- `List<? extends T>` means "a list of T or something below T." You can read T values.
- `List<? super T>` means "a list of T or something above T." You can write T values.
- If you need both, use plain `List<T>`.

```java
public static <T> void copy(List<? super T> dst, List<? extends T> src) {
    for (T item : src) {          // producer: read T (or a subtype)
        dst.add(item);            // consumer: accept T (or a supertype)
    }
}

List<Number> numbers = new ArrayList<>();
copy(numbers, List.of(1, 2, 3));   // Integer is a Number: safe
```

**Trade-off:** wildcards make methods easier to call, but the API inside the method gets smaller.

**Failure mode:** you cannot `add` to a `List<? extends Number>` except `null`. You cannot read a definite `Integer` from `List<? super Integer>`; you only get `Object`. Use an invariant (exact type only) `List<T>` when you need both.

**Follow-up trap:** "Why not `List<Object>` for the destination?" A `List<Integer>` is not a `List<Object>`. Generics are invariant on purpose, so nobody can drop a `String` into your `List<Integer>`. PECS keeps that safety while staying flexible.

### Q5. Are records immutable? What does the compact constructor do?

**In short:** A record fixes its fields, but not the objects inside them. The compact constructor cleans values before Java stores them.

Think of a sealed box with a label on it. You cannot swap the box, but if it holds a bag of sweets, someone can still open the bag. That is "shallow" immutability.

- The fields are `final`, and Java generates `equals`, `hashCode`, and `toString` from them.
- A compact constructor (a constructor with no parameter list) reassigns the parameters.
- Whatever those parameters hold at the end becomes the field values.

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

**Guarantee:** you never write `this.amount = ...` in a compact constructor. Java assigns the fields for you after the body runs.

**Trade-off:** `List.copyOf` rejects `null` elements, so it is not right for every list. Use `Collections.unmodifiableList(new ArrayList<>(...))` when nulls are allowed.

**Failure mode:** returning the original list from `skus()` lets callers change "immutable" state. Copy on the way in and hand out the safe copy.

**Follow-up trap:** "Can a record extend a class or add instance fields?" No to both. It is `final` and its state is only its components. It can implement interfaces (including sealed ones), declare static members, and add methods.

### Q6. Why use a sealed hierarchy instead of an enum or the Visitor pattern?

**In short:** A sealed type lists exactly which variants exist, so the compiler can check that your `switch` handles all of them.

Think of a board game with three fixed piece types. If you must handle every piece, you want the game box to tell you when a fourth appears. That is what `sealed` does at build time.

- A sealed interface or class uses `permits` to name its allowed children.
- An exhaustive `switch` (one covering every variant) needs no `default`.
- Add a new variant and every unfinished `switch` fails to compile.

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

**Trade-off:** a sealed hierarchy is closed to outsiders. That is good for a domain model and bad for an extension point. You may omit `permits` when all children sit in the same file.

**Failure mode:** adding `default -> ...` turns off the compiler check, so a new variant is silently mishandled. In Java 21 the compiler adds a hidden default that throws `MatchException` if an unknown subtype arrives at runtime.

**Follow-up trap:** "What if a permitted class is `non-sealed` (open to subclasses)?" Exhaustiveness cannot be proved from the tree alone. Add a `default` or a pattern for that open branch.

### Q7. Pattern matching and `null`: what does this switch print?

**In short:** It prints `absent`. Patterns never match `null`, so you must write `case null` yourself.

Think of a pattern as a question: "are you a String?" `null` is not a String, and it is not any other kind of value. So no pattern answer fits it.

- A pattern variable (here `s`) exists only on the branch that matched.
- A Java 21 pattern `switch` throws `NullPointerException` on `null` without `case null`.
- `case null, default ->` merges both cases, but loses the difference.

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

**Guarantee:** `s` is definitely assigned exactly when the pattern succeeds. That makes `&& s.isBlank()` safe; `||` would not be.

**Trade-off:** record patterns take nested state apart, as in `case Point(int x, int y)`. They also never match `null`.

**Failure mode:** assuming `case String s` covers `null`, then getting an NPE from an upstream API that returned nothing.

**Follow-up trap:** "Does `case Object o` match `null`?" No. You still need `case null`.

### Q8. Switch expression versus switch statement — why does it matter?

**In short:** A switch expression produces one value and covers every case. The old switch statement just runs code and can fall through.

Think of a vending machine. An expression gives you one can back. A statement is more like a list of instructions that keeps running into the next step unless you stop it.

- Arrow labels (`->`) do not fall through into the next case.
- A switch expression must be exhaustive over an enum (a fixed set of named values) or a sealed type.
- `yield` gives one case's value back; `return` leaves the whole method.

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

**Trade-off:** being forced to cover every case means adding an enum value breaks the build. That is exactly what you want in a pricing rule.

**Failure mode:** the old colon form still falls through, and a `default` on an enum hides newly added values.

**Follow-up trap:** "What is the difference between `yield` and `return`?" `yield` supplies the switch value and execution continues afterwards. `return` exits the method. Confusing them is a classic compile error.

---

## 3. Concurrency questions (Q9–Q14)

### Q9. Explain virtual threads: carriers, unmounting, and when they help.

**In short:** A virtual thread is a cheap thread that leaves its carrier whenever it waits, so the carrier can do other work.

Think of a checkout queue. A shopper who needs coffee steps aside while it is made, freeing the chair. They rejoin when the coffee is ready. That is unmounting.

- A carrier (a ForkJoinPool worker by default) is a real OS thread that runs Java code.
- The JVM (Java Virtual Machine, the program that runs Java) schedules virtual threads.
- Blocking I/O (input/output, like a network call) unmounts the virtual thread.
- A tight compute loop does not unmount; it keeps the carrier busy.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (Request r : requests) {
        executor.submit(() -> handle(r));   // one virtual thread per task; no pool of 10,000 OS threads
    }
}   // close waits for the submitted tasks
```

**Guarantee:** the JVM schedules these threads, and JDK blocking calls release the carrier.

**Trade-off:** they solve blocking-I/O concurrency, not CPU throughput. Ten thousand CPU-heavy tasks still need ten thousand real threads' worth of compute.

**Failure mode:** treating them like platform (ordinary OS) threads: pooling them, holding `synchronized` monitors across I/O on older JDKs, or stuffing large per-thread state into `ThreadLocal`.

**Follow-up trap:** "Do virtual threads replace `CompletableFuture`?" No. Virtual threads keep blocking code simple. `CompletableFuture` (an object holding a result that arrives later) composes async stages. They solve different problems and work well together.

### Q10. `synchronized` and pinning: what changed in JDK 24 (JEP 491)?

**In short:** Before JDK 24, a virtual thread waiting on `synchronized` stayed glued to its carrier. JDK 24 lets it step off.

Think of someone holding a seat with their coat while they queue for food. Nobody else can sit there. That is pinning, and it wasted carriers on Java 21–23.

- On Java 21–23, blocking inside a `synchronized` block risked pinning and scheduler starvation.
- JEP 491 in JDK 24 changed monitors (Java's built-in locks) so the thread can unmount.
- A long critical section (the code inside the lock) is still risky on any JDK.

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

**Trade-off:** `synchronized` is short and easy to read. A `ReentrantLock` is more verbose but gives you timeouts and try-lock.

**Failure mode:** if several carriers are pinned by threads waiting on one monitor, the scheduler cannot compensate. Throughput collapses and practical deadlock can follow.

**Follow-up trap:** "Is pinning gone entirely?" For Java monitors in Java code, JEP 491 removes it. Native frames (JNI, calls into non-Java code) and some JVM operations can still pin. On 21–23, `-Djdk.tracePinnedThreads=full` shows it. Move I/O out of the monitor or use `ReentrantLock`.

### Q11. Should you pool virtual threads? How do you protect a 20-connection database?

**In short:** Do not pool virtual threads. Make one per task, and put the limit on the scarce thing — the database connections.

Think of a restaurant with 20 tables and 10,000 hungry people. The fix is a waiting list at the door, not 10,000 chairs inside. A semaphore (a counter that allows only N holders) is that door.

- Create one virtual thread per task.
- Give the semaphore exactly as many permits as the connection pool.
- Use `tryAcquire` with a timeout to reject work fast when all permits are taken.
- Release the permit in `finally`, even on failure.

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

**Guarantee:** at most 20 tasks hold a connection at once, so the database sees a load it can serve.

**Trade-off:** some requests get rejected during a burst. That is better than a timeout storm that exhausts every layer.

**Failure mode:** 10,000 virtual threads waiting on 20 connections, each holding a transaction open while waiting on the network.

**Follow-up trap:** "Why not a fixed pool of 20 threads?" That also caps unrelated work and leaves 10,000 tasks queued as real threads. The semaphore bounds exactly the scarce resource.

### Q12. What does `volatile` guarantee, and why does `count++` still race?

**In short:** `volatile` makes a write visible to other threads. It does not make read-change-write steps atomic (all at once).

Think of a shared noticeboard. `volatile` means everyone sees a new notice promptly. It does not stop two people reading the same number and both writing "one more."

- `volatile` fits a single flag with one writer, such as `running`.
- `count++` is three steps: read, add, write. Two threads can overlap them.
- Use `AtomicLong` for exact counters, or `LongAdder` for a hot, contended metric.

```java
private volatile boolean running = true;   // fine: single writer, visibility needed
public void stop() { running = false; }

private final AtomicLong count = new AtomicLong();
// Or LongAdder when this is a hot, contended metric:
private final LongAdder hits = new LongAdder();
```

**Guarantee:** a volatile write happens-before (is ordered ahead of) every later read of that field. A stop flag is therefore seen eventually.

**Trade-off:** `AtomicLong` uses compare-and-swap (a CPU instruction that updates only if the value is unchanged) and can waste CPU under contention. `LongAdder` scales better but does not give one exact value at every instant.

**Failure mode:** `volatile int count; count++;` still loses updates. Both threads read the same value and write back the same increment.

**Follow-up trap:** "Does a `volatile List<T>` make its elements volatile?" No, only the reference (the address of the list). Use an immutable snapshot in a volatile reference, or `AtomicReferenceArray` or `VarHandle` for element-level control.

### Q13. Describe happens-before and give three ways to establish it.

**In short:** Happens-before is the rule that says a write must be visible to a later read. Without it, Java may reorder or cache freely.

Think of posting a letter before telling a friend to check the mailbox. The letter must be there when they look. Happens-before is that promise between threads.

- Steps in one thread: `x = 1;` before `volatileFlag = true;`
- A volatile write, then a later read of the same field.
- Unlocking a monitor, then a later lock of that same monitor.
- `Thread.start()` or `join()` when handing work over or collecting it.
- Submitting to an executor, then `Future.get()` for the result.
- Transitivity (chaining rules): if A comes before B and B before C, A comes before C.

```java
private volatile Config config = Config.DEFAULT;   // safe publication of an immutable object

void reload(Config fresh) {
    config = Objects.requireNonNull(fresh);        // all writes inside Config are visible
}
```

**Guarantee:** all writes made before a volatile write are visible after a later volatile read of that field.

**Failure mode:** publishing a mutable object through a plain field; another thread can see it half-built. `final` fields are safe if `this` does not escape during construction.

**Follow-up trap:** "Two threads write two separate volatile fields; reading both, do I see a matching pair?" No. Put one immutable snapshot behind a single volatile reference, so the pair is published together.

### Q14. What is the trap in this `CompletableFuture` pipeline?

**In short:** Blocking work lands on a shared pool, and `thenApply` may run on a request thread. Give blocking work its own executor.

Think of a hospital with one shared trolley. If one patient occupies it for an hour, everyone else waits. The common `ForkJoinPool` is that trolley.

- `supplyAsync` without an executor uses the common `ForkJoinPool`.
- `thenApply` runs on whichever thread finished the previous stage.
- `thenCompose` chains another future without nesting one inside another.

```java
ExecutorService io = Executors.newFixedThreadPool(32);   // bounded, dedicated

CompletableFuture<Receipt> receipt =
    CompletableFuture.supplyAsync(() -> gateway.charge(payment), io)   // blocking work: own pool
        .thenCompose(this::persist)                                    // async step: no nested CF
        .orTimeout(2, TimeUnit.SECONDS)                                // always bound the wait
        .exceptionally(ex -> Receipt.failed(ex.getMessage()));         // never hand out a failed CF
```

**Guarantee:** the blocking call runs on a pool you sized, and the failure path always returns a value.

**Trade-off:** a dedicated pool needs its own size and shutdown plan. Virtual threads often simplify this.

**Failure mode:** using `thenApply` where `thenCompose` was needed gives a `CompletableFuture<CompletableFuture<T>>`. `.join()` wraps errors in `CompletionException`. `allOf` finishes with `Void` and gives no results. `cancel(true)` cannot stop a task that ignores interrupts.

**Follow-up trap:** "If both stages block on I/O, why not just use virtual threads?" Prefer virtual threads for plain sequential blocking code. Use `CompletableFuture` for real fan-out, racing, and composition.

---

## 4. JVM and runtime questions (Q15–Q18)

### Q15. Which garbage collector would you choose, and how would you diagnose pauses?

**In short:** Start with the default G1, move to ZGC for huge heaps or strict tail latency, and collect evidence before changing flags. A collector swap cannot fix a leak.

Think of a cleaner. The garbage collector (GC) is the JVM part that frees unused objects. G1 is a good all-rounder. ZGC pays more CPU to keep pauses tiny.

- **G1** — general services with reasonable pause goals. Watch for giant allocations.
- **ZGC** — large heaps and near-sub-millisecond pauses. It uses more CPU and memory.
- **Serial / Parallel** — small tools and batch work. Expect stop-the-world pauses.
- **Epsilon** — tests only. It never collects, so you run out of memory on purpose.

```bash
java -Xlog:gc*,safepoint:file=gc.log:time,level,tags:filecount=5,filesize=20M \
     -XX:MaxRAMPercentage=75.0 \
     -XX:+HeapDumpOnOutOfMemoryError -jar app.jar
```

**Guarantee:** GC logs and JFR (JDK Flight Recorder, a built-in low-overhead profiler) show allocation rate, promotion rate, and pause length. That is evidence, not folklore.

**Failure mode:** growing the heap until pauses fit while a static map keeps every request alive. No collector can free a live reference.

**Follow-up trap:** "Why did the container get OOM-killed while the JVM thought it had memory?" The heap is only part of the process. Metaspace, threads, direct buffers, and native memory also count against the cgroup limit. `MaxRAMPercentage` sizes the heap from that limit; do not set `-Xmx` above it.

### Q16. `Java heap space` versus `Metaspace`: what is your first move?

**In short:** Heap OOM means live objects do not fit. Metaspace OOM means too many classes or loaders are being held. Treat them as two different problems.

Think of a warehouse and its card index. The warehouse is the heap. The index is metaspace (native memory holding class definitions). A full warehouse and a full index need different fixes.

- `Java heap space`: a leak, a small heap, or one huge allocation. Check a heap dump and allocation profile.
- `GC overhead limit exceeded`: GC burns most of its time recovering very little. Read the GC log.
- `Metaspace`: a classloader leak on redeploy, or many generated proxies. Check `VM.classloader_stats` and JFR events.
- `Direct buffer memory`: unreleased direct `ByteBuffer` or Netty buffers. Check JFR native memory and buffer pools.

```bash
jcmd <pid> VM.classloader_stats
jcmd <pid> GC.class_histogram
jcmd <pid> JFR.start name=oom settings=profile duration=120s filename=/tmp/oom.jfr
jcmd <pid> GC.heap_dump filename=/tmp/heap.hprof     # last resort: stop-the-world
```

**Trade-off:** a heap dump is decisive but disruptive. Start with JFR and class histograms.

**Failure mode:** "fixing" metaspace by raising `MaxMetaspaceSize` while a static reference in a thread pool still holds the old webapp loader. The leak simply grows bigger.

**Follow-up trap:** "Does a GC run collect classes?" Only when their defining classloader (the object that loaded them) becomes unreachable. That is why leaks survive many redeploys.

### Q17. Classloaders: how can the same class name fail a cast?

**In short:** A class is identified by its name plus its loader. The same bytes loaded twice make two unrelated types, so the cast fails.

Think of two books with identical titles from two different publishers. They are not the same book. Java treats two loader-defined copies the same way.

- Standard loading is parent-first: a loader asks its parent before defining a class.
- That keeps core JDK types shared across loaders.
- Frameworks use child-first or context-loader tricks to isolate plugin versions.

**Guarantee:** parent-first delegation keeps `java.*` classes common, so casts to JDK types work.

**Trade-off:** isolation means more loaders and more classes in metaspace, which costs memory.

**Failure mode:** `ClassNotFoundException` means the loader could not find a class at load time. `NoClassDefFoundError` means it found one earlier, but initialisation failed and later use hits the broken definition.

**Follow-up trap:** "Where does the thread context classloader matter?" `ServiceLoader`, JDBC drivers, and frameworks use it to find implementations in plugin jars. Clearing it on a pooled thread after undeploy is a classic metaspace leak fix; leaving it set is the classic cause.

### Q18. JFR or a Java agent in production — what would you use?

**In short:** Use JFR first. It is built into the JVM, cheap, and needs no code changes. Use an agent only for things the JDK cannot show.

Think of a car's dashboard versus a mechanic attaching extra sensors. The dashboard (JFR) already reports most of what you need. Extra sensors (an agent) see more but change the car.

- JFR covers allocations, GC, locks, I/O, and classloading with matching timestamps.
- An agent uses `premain` or `agentmain` and `Instrumentation` to rewrite bytecode (the JVM's instruction code).
- Agents can observe anything, but they add overhead and can clash with each other.

```bash
java -XX:StartFlightRecording=filename=app.jfr,settings=profile -jar app.jar
jcmd <pid> JFR.start name=investigate settings=profile duration=60s filename=/tmp/investigate.jfr
jcmd <pid> JFR.dump name=investigate filename=/tmp/investigate.jfr
```

**Guarantee:** class redefinition can change method bodies. It cannot change the class schema (no new fields).

**Trade-off:** an agent sees everything but changes the runtime, adds cost, may conflict, and needs a canary rollout.

**Failure mode:** attaching an APM (application performance monitoring) agent to a latency-critical fleet without measuring overhead first.

**Follow-up trap:** "Can an agent add a field to a running class?" No. Schema changes need a new classloader or a restart.

---

## 5. Design, API and scenario questions (Q19–Q23)

> The last three prompts are **company-flavoured themes** drawn from candidate-reported
> interview questions, not verified transcripts. Treat them as practice scenarios, not as
> statements about any employer's process.

### Q19. When do you choose a checked exception, an unchecked exception, or a typed result?

**In short:** Checked for recoverable outside conditions, unchecked for bugs, and a typed result for expected business outcomes callers will branch on.

Think of a coffee machine. Running out of beans is expected; you handle it. A wiring short is a bug. "Sold out" is a normal answer you can show on screen.

- Checked exception (declared in the signature): the caller must handle it, such as a file read failure.
- Unchecked exception (`RuntimeException`): a programming error, such as a bad argument.
- Typed result (a sealed set of outcome objects): an expected branch, such as "refused, insufficient funds."

```java
public sealed interface TransferOutcome permits TransferOutcome.Sent, TransferOutcome.Refused {
    record Sent(String reference) implements TransferOutcome {}
    record Refused(Reason reason) implements TransferOutcome {}
    enum Reason { INSUFFICIENT_FUNDS, ACCOUNT_CLOSED, LIMIT_EXCEEDED }
}
// Unchecked: IllegalArgumentException for a malformed account number (a bug in the caller)
// Checked: a domain-specific IOException equivalent only if the API contract requires handling
```

**Trade-off:** checked exceptions make the contract clear but clutter signatures and lambdas. Typed results appear in many branches.

**Failure mode:** `catch (Exception e) {}`, throwing `new RuntimeException(e.getMessage())` and losing the cause, or logging the same failure at three layers.

**Follow-up trap:** "Does an exception roll back a Spring transaction?" By default unchecked exceptions roll back; checked ones do not. Know this before you choose.

### Q20. How do you evolve a public API without breaking consumers?

**In short:** Treat binary, source, and behavioural compatibility as three separate promises. Change only what you will support for years.

Think of a power socket. You may add a new shape, but the old one must keep working. Binary compatibility means old compiled code still links. Source compatibility means old code still compiles. Behavioural compatibility means it still does the same thing.

- Adding a `default` interface method (one with a body) is binary- and source-safe if the default makes sense.
- Adding an abstract method breaks both. Add a new interface, or a default that delegates.
- Adding a method to a class is safe.
- Widening a parameter or narrowing a return breaks both; add an overload instead.
- Adding a component to a record breaks both. Use a new record or a factory with the old constructor.
- Removing or renaming a public member means a major version only, after deprecation.

```java
@Deprecated(forRemoval = true, since = "2.4")
public Money total() { return legacyTotal(); }   // compiler warns internal callers
```

**Guarantee:** `@Deprecated(forRemoval = true)` warns every in-repo caller while outside code keeps compiling.

**Failure mode:** changing a record's components also changes its generated `equals`, `hashCode`, `toString`, canonical constructor, and JSON shape.

**Follow-up trap:** "Is adding a field to a serialised class safe?" Only if you own the format and give old data a default. Otherwise it is a behavioural break, even when it still links.

### Q21. Scenario: "Our p99 doubled after we moved to virtual threads. What do you do?"

**In short:** First check whether more concurrency hit a downstream limit, usually the database. Only then blame virtual threads.

Think of a wider motorway feeding the same single toll booth. The road is not the problem; the booth is. p99 is the response time that 99% of requests beat.

**Interview-ready path:**

1. Confirm the change window with JFR and GC logs.
2. Count in-flight requests, connection acquisitions, and wait time.
3. Check the JDK baseline for pinning.
4. Add backpressure with a semaphore sized to the connection pool.
5. Measure again.

**Trade-off:** rejecting a few requests fast beats accepting all of them and missing every deadline.

**Failure mode:** "fixing" it by pooling virtual threads back to 200. The same saturation remains, just hidden. Retrying timeouts also doubles the load.

**Follow-up trap:** "How do you prove it was the database, not GC?" JFR `JavaMonitorWait` and socket I/O events show threads parked waiting for connections. GC pauses appear as stop-the-world gaps across all threads.

### Q22. Scenario: "Fintech — how do you guarantee we never double-charge or corrupt the ledger?"

**In short:** The network cannot promise "exactly once." You get at-least-once delivery, then make retries harmless with idempotency keys and one atomic ledger write.

Think of sending a letter by recorded post. It may be delivered twice. If the letter says "charge once," the receiver must tick off the reference number. That is idempotency: the same request has the same effect, however many times it arrives.

- Give every payment a unique idempotency key generated by the caller.
- Store money as `BigDecimal` with a fixed scale, or as minor units in a `long`.
- Write balanced debit and credit entries in one transaction.
- Use an outbox so "database committed, message lost" cannot happen.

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

**Guarantee:** a unique constraint on the idempotency key makes a second debit impossible, even after a client retry.

**Trade-off:** an outbox needs a relay or poller. In return it closes the gap between the database and the message bus.

**Failure mode:** putting a remote payment call and a local commit under one "transaction." There is no rollback on the remote side.

**Follow-up trap:** "Does an idempotency key need a TTL (time to live)?" Keep it longer than every possible retry window. Shortening it to save space brings back duplicate charges.

### Q23. Scenario: "Enterprise service — legacy Java, slow startup, memory creep after each redeploy, 200 endpoints to preserve."

**In short:** Get the version and the evidence first, then fix the real cause. Do not tune flags blindly.

Think of a doctor who asks for tests before prescribing. Guessing at flags is prescribing before the tests come back.

**Interview-ready path:**

1. Capture JFR and GC logs across two redeploys.
2. If metaspace climbs every time, inspect `VM.classloader_stats`.
3. Look for a thread, `ThreadLocal`, or static map holding the old webapp loader.
4. Keep `--release 21` when production runs 21, even if you build on 25.
5. Use contract tests and `@Deprecated(forRemoval = true)` for endpoint changes.

**Trade-off:** staged upgrades take longer than a big-bang move, but 200 consumers keep working.

**Failure mode:** compiling against a newer JDK API and deploying on an older runtime gives `NoSuchMethodError` at the first request. Raising `MaxMetaspaceSize` until the container OOM-kills the process is the other trap.

**Follow-up trap:** "How do you prove compatibility before cutover?" Replay recorded contract tests on both versions. Then canary and compare error rates, latency, and JVM metrics.

---

## 6. Sources used for this revision (checked 29 Nov 2026)

- **DataCamp — 61 Java interview questions:** <https://www.datacamp.com/blog/java-interview-questions>. Broad inventory used as a coverage checklist for fundamentals; answers here are original and focused on decision rules.
- **JavaMakeUse — Java 17 to 21 interview questions:** <https://www.javamakeuse.com/2026/10/java-17-to-21-interview-questions.html>. Used to check which modern-feature prompts are actually being asked: records, sealed types, pattern matching, switch expressions.
- **JavaMakeUse — 50 most asked Java questions in 2026:** <https://www.javamakeuse.com/2026/10/50-most-asked-java-interview-questions.html>. Used as a frequency signal for collection, JVM, and concurrency themes; not copied or reproduced.
- **Glassdoor — Spring Boot / Java interview questions:** <https://www.glassdoor.com/Interview/spring-boot-java-interview-questions-SRCH_KO0,16.htm>. Candidate-reported prompts; used only to identify high-throughput product-service themes, not as verified transcripts or employer statements.
- **Glassdoor — Cognizant Senior Java Developer interview questions:** <https://www.glassdoor.com/Interview/Cognizant-Senior-Java-Developer-Interview-Questions-EI_IE8014.0,9_KO10,31.htm>. Candidate-reported prompts; used only to frame the enterprise-service scenario above, not as a verified transcript.

---

## 7. Lab — run and review a mock interview (3 h)

**Spec:** pair up and ask 12 of the 23 questions at random. Answer for 90 seconds each and record the session. Score it against the rubric below. The asker must follow up at least once with "what breaks if...?" That follow-up is where the interview is won.

### 7.1 Starter bug to explain out loud

```java
// "Why does this cache lose entries?" — answer in under 90 seconds.
Map<String, List<String>> cache = new HashMap<>();
List<String> key = new ArrayList<>(List.of("region", "eu"));
cache.put(key.toString(), new ArrayList<>(List.of("a")));

String lookupKey = "region" + ", " + "eu";     // different string from "[region, eu]"
cache.get(lookupKey);                          // null — and the candidate must say why
```

Expected points: the key is a `String`, which is immutable and fine. But the value built with `List.toString()` looks different from the manual concatenation. Also say what would happen with a mutable object as the key.

### 7.2 Evidence to gather, not guess

```bash
java -version
javac -version
jcmd <pid> VM.version
jcmd <pid> JFR.start name=mock settings=profile duration=60s filename=/tmp/mock.jfr
```

Use the recording to give three numbers: allocation rate, total GC pause, and where threads were blocked. If you cannot produce a number, you cannot yet answer "why is it slow?"

### 7.3 Scoring rubric

- **Decision — 3 points:** a clear first sentence naming the constraint.
- **Guarantee — 3 points:** the correct JVM or language contract, with the version.
- **Failure mode — 3 points:** a concrete break and how you would detect it.
- **Follow-up — 1 point:** a relevant question back to the interviewer.
- **Brevity — 1 point:** under 90 seconds, no wandering.

### 7.4 The written artefact

For each answer you scored below 7, write one paragraph. Cover what you said, the right decision, the guarantee you missed, and the failure mode to remember. Re-answer the same question a week later without your notes.

---

## 8. Break-it drills (1 h)

1. Put a mutable object in a `HashSet`, mutate it, then call `contains`. You learn that hash buckets are fixed at insertion time.
2. Add `default -> ...` to an exhaustive sealed switch, then add a permitted type. You learn that you switched off the compiler's safety net.
3. Add a null component to a record using `List.copyOf`. You learn that `copyOf` rejects null elements; choose deliberately.
4. On Java 21, hold `synchronized` across a 200 ms blocking call with virtual threads. You learn about carrier pinning and scheduler starvation.
5. Drop the executor argument from `supplyAsync` and block for 2 seconds. You learn about common-pool starvation in unrelated code.
6. Remove the semaphore from the virtual-thread database demo. Watch the pool saturate; bound the resource, not the thread factory.
7. Add a component to a public record and count the consumers that break. You learn that records are API, not just syntax.
8. Raise `MaxMetaspaceSize` instead of fixing a retained classloader. The leak follows the limit.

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

- **Equality:** lead with value vs identity, the `equals`/`hashCode` contract, then the mutated key.
- **Records:** shallow immutability; the compact constructor normalises parameters; copy collections.
- **Sealed types:** closed hierarchy, exhaustive switch, no `default` unless a branch is `non-sealed`.
- **Pattern matching:** patterns never match null; Java 21 pattern switches need `case null`.
- **Virtual threads:** unmount on blocking I/O; one per task; bound scarce resources with a semaphore.
- **Pinning:** on 21–23, `synchronized` pins a carrier; JEP 491 in 24 fixes Java monitors.
- **`volatile`:** visibility and ordering, not atomicity; use atomics or an immutable snapshot.
- **`CompletableFuture`:** own executor for blocking work; `thenCompose`; `orTimeout`; handle failures.
- **GC / OOM:** measure with JFR and `-Xlog:gc*`; tell heap, metaspace, and native limits apart.
- **API change:** binary, source, behavioural; `default` methods; deprecate; records are contracts.
- **Scenario question:** state the bound, the guarantee, the failure mode, and the metric that proves it.
