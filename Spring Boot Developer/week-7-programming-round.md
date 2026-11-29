---
title: "Week 7 — Programming Round"
track: "spring"
week: 7
order: 8
type: "module"
hours: 8
summary: "Backend-flavoured coding interview problems with Java solutions: sliding windows, hash maps, heaps, intervals, dependency graphs, binary search, tries, and deduplication — with complexity analysis and interview talk-tracks."
tags: ["interview", "programming-round", "dsa", "java", "backend", "coding", "complexity"]
---

# Week 7 — Programming Round

**Goal by Friday:** solve backend-flavoured coding problems in Java under interview conditions —
state the invariant (a rule that stays true at every step), test the ugly edge cases, work out the
cost, and write code that actually compiles. In this round, the framework will not rescue a bad algorithm.

---

## 1. What a backend programming round actually tests

A Spring Boot coding round often starts with a small-looking story. "Our rate limiter (a guard
that caps requests per key) is complaining." "The audit feed has duplicates." "The deploy graph
(a map of who depends on whom) sometimes hangs." The interviewer is really scoring three things.
None of them involve Spring annotations (labels that configure the framework).

**1. Correctness under edge cases.** Empty input, one item, identical items, duplicates, ties,
and huge numbers are where most people slip. Code that only works on the sample is not a
solution. Say what happens at the boundary before you are asked.

**2. Complexity reasoning.** Big-O notation (a way to say how work grows as input grows) matters
here. O(n) means the work grows with the number of items — twice the data, about twice the work.
O(log n) means each step roughly halves the work. O(n²) means doubling the data can roughly
quadruple the work. O(1) means the work stays flat as data grows. Start with the slow, obvious
approach. Then name the thing that removes the repeated work. A hash map (a lookup by key in one
step) lets me find an id without scanning every row. "I removed the inner loop" teaches me more
than "hash maps are fast."

**3. Translating a vague requirement into a precise algorithm.** "Max requests in the last
minute" is not an algorithm yet. Decide if both ends count. Decide if timestamps arrive sorted.
Decide how ties break. Decide what the caller gets back. That same care is what you use when a
product owner says "deduplicate events" (keep one copy of each).

The table below is the pattern library. Recognising the shape is faster than memorising code.

The table uses a few special words, so here they are in everyday terms. Counting people in a
shop over the last minute is a sliding window (a moving slice of sorted data). Taking the
shortest queue first is a min-heap (a list that keeps its smallest item at the front). Finding a
file by name instead of reading every file is the hash map idea from above. A phone book you open
letter by letter is a trie (a tree of letters). A till that remembers each day's total is a
prefix sum (saved running totals). Two markers moving along a shelf are two pointers (two
indexes on a sorted list).

Filling in a score sheet one row at a time is dynamic programming (reusing smaller answers). A
doorman counting arrivals and departures is a sweep (walking events in time order). Following
"depends on" notes until one points back is cycle detection in a graph (a set of things joined by
links). A yes/no question like "does this fit?" is a predicate (a test). Halving the guess range
after each answer is binary search on an answer. Picking the first free table is a greedy choice
(best option right now). Sticky notes marked unseen, visiting, and done are colour states (labels
for where a walk has been). Latency (how long a call took) is what you rank when you look for slow
calls.

| Backend scenario | Algorithmic pattern | Precision question to ask |
| --- | --- | --- |
| Max requests in any rolling 60-second window | Sliding window over sorted timestamps | Are endpoints inclusive, and is the input already sorted? |
| Dedupe events by id, keep the latest timestamp | Hash map plus timestamp comparison | Is output ordered by first appearance or by last update? |
| Top K slowest requests | Min-heap of size K | How are equal latencies broken, and is K bounded? |
| Merge overlapping maintenance windows | Sort plus sweep | Does touching at an endpoint count as overlapping? |
| Minimum rooms or servers for intervals | Sweep line or heap of end times | Can a resource be reused at the exact end instant? |
| Detect circular bean/service dependencies | Graph cycle detection with colour states | Do you need one cycle, all cycles, or just a yes/no? |
| Autocomplete for a search box | Trie with a bounded heap per node | Is the corpus static, and how many suggestions are shown? |
| Find the page where results change | Binary search on a monotonic predicate | Is the predicate genuinely monotonic? |
| Sum amounts across many ledger ranges | Prefix sum | Is the ledger immutable or live? |
| Pairs whose latency differs by exactly D | Sorting plus two pointers | Are duplicate values separate pairs? |
| Choose non-adjacent jobs for maximum profit | Dynamic programming | Is adjacency linear or circular? |

The next table is the edge-case checklist. Use it after you finish coding, not before you start —
but never skip it.

| Edge case | What the interviewer is looking for |
| --- | --- |
| Empty or null input | Define the contract and return an empty result rather than throwing an opaque exception. |
| Single element | Every loop that assumes a neighbour (`i + 1`) must still be safe. |
| Duplicates | Decide whether duplicates are collapsed, counted, or emitted as separate results. |
| Ties | Add a deterministic secondary key so tests are stable across JVM runs. |
| Overflow | Use `long` for epoch time, sums, and products; fail loudly with `Math.addExact` when a bound is breached. |
| Unsorted input | Either sort first and say so, or reject the input explicitly. Never assume silently. |

---

## Plain-English glossary

- **Invariant** — A rule that stays true at every step of a solution.
- **Big-O notation** — A way to say how the work grows when the input grows.
- **Sliding window** — A moving slice of data that shifts forward one item at a time.
- **Hash map** — A structure that finds a value by its key in one step on average.
- **Min-heap** — A list that always keeps its smallest item at the front.
- **Sweep line** — A walk through events in time order, counting what changes.
- **Half-open interval** — A range that includes its start but not its end, written `[start, end)`.
- **Graph** — A set of things joined by links, such as services that depend on each other.
- **DFS (depth-first search)** — Walking one path as far as it goes before backing up.
- **Back edge** — A link back to something still on the current path; it means a cycle.
- **Topological sort** — An order where each item comes after everything it depends on.
- **Monotonic** — Always moving one way; once a test turns true, it stays true.
- **Binary search on answer** — Guessing a value and halving the search range each round.
- **Trie** — A tree of characters with one letter per level.
- **Prefix sum** — A saved running total that answers range sums with one subtraction.
- **Dynamic programming (DP)** — Solving a big problem by reusing answers to smaller ones.

---

## 2. A repeatable talk-track for coding problems

Use the same seven beats every time. It turns panic into a routine and shows the interviewer
how you think.

```text
1. Restate the problem in one sentence and name the expected output type.
2. Ask two precision questions: boundary semantics and input guarantees.
3. Give the naive bound first: "the double loop is O(n^2) because ..."
4. Name the data structure that deletes the inner loop, and prove the invariant.
5. Code it in one pass, top to bottom, with validation at the entry point.
6. Dry-run with: empty, single element, duplicates, tie, and maximum value.
7. State time and space complexity, then give one production failure mode.
```

A useful sentence to keep in your head: **the framework will not rescue a bad algorithm**.
No config file, index, or cache fixes a double loop (a loop inside a loop) over two million
events. Write the code as if it runs in a plain Java service with no safety net.

If you get stuck, go back to beat 3. Write the slow version first. It shows which comparison you
keep repeating. A set, map, heap, or sorted list can usually remove that repetition.

---

## 3. Pattern → complexity → production failure mode

This table links each pattern to its cost and to the bug it causes with large or hostile input.
Read the last column before you finish a problem, not after the interview.

| Pattern | Typical time | Failure mode when input is large or malicious |
| --- | --- | --- |
| Sliding window | O(n) after sorting | Unsorted or unbounded historical data makes the window silently wrong; a window that never shrinks retains the whole log. |
| Hash map | O(n) average | Unbounded keys become a memory leak; hash collisions turn average O(1) into worst-case O(n) if keys are attacker-controlled. |
| Heap of size K | O(n log K) | Choosing a max-heap for top K keeps the wrong elements; storing all rows instead of K exhausts memory. |
| Sort plus sweep | O(n log n) | Wrong endpoint rule over-counts overlaps; sorting by the wrong field produces plausible but incorrect merges. |
| Graph traversal | O(V + E) | Recursive DFS overflows the stack on a deep dependency chain; duplicate edges and self-loops need explicit handling. |
| Binary search on answer | O(n log R) | A non-monotonic predicate breaks the search; integer midpoint arithmetic overflows at large bounds. |
| Trie | O(L) per insert | Per-node suggestion lists multiply memory by the corpus size; emoji and Unicode need code points, not bytes. |
| Prefix sum | O(n + q) | Sum overflows a 32-bit accumulator; applying it to a mutable ledger serves stale totals. |
| Two pointers | O(n) | Duplicates produce repeated pairs; subtraction overflows when values span the full long range. |
| Dynamic programming | O(n) time, O(1) space with rolling variables | Greedy substitutes fail on interleaved profits; summing large profits overflows without `long`. |
| Greedy interval assignment | O(n log n) | Using strict inequality when resources are reusable at the end instant over-provisions servers. |

---

## 4. Problems

Work these in order the first time. The set mixes pure algorithm practice with the shapes Java
backend interviewers actually set.

| # | Problem | Primary pattern | Escalation shown |
| --- | --- | --- | --- |
| P1 | Rolling request window | Sliding window | Yes — O(n²) to O(n) |
| P2 | Event deduplication | LinkedHashMap | No |
| P3 | Top K slowest requests | Min-heap of size K | No |
| P4 | Maintenance windows and rooms | Sort plus sweep | Discussed |
| P5 | Circular service dependencies | DFS colour states | No |
| P6 | Smallest page size | Binary search on answer | No |
| P7 | Search autocomplete | Trie with bounded heaps | No |
| P8 | Ledger range sums | Prefix sum | Yes — O(n·q) to O(n + q) |
| P9 | Latency pairs with difference D | Two pointers | Discussed |
| P10 | Non-adjacent jobs | DP | Discussed |
| P11 | Minimum servers for intervals | Greedy plus sort | No |
| P12 | Longest unique-id window | Sliding window plus set | No |

### P1. Maximum requests in a rolling time window

**Problem.** You get the request times for one API key, already sorted from oldest to newest.
Return the biggest number of requests inside any rolling window of `windowSeconds`. A rate
limiter compares this number with its quota.

**Constraints.** `0 <= timestamps.length <= 200_000`; timestamps are non-decreasing epoch
seconds in `[0, 10^15]`; `windowSeconds > 0`.

**In short:** Like counting people in the last minute, add each new request and drop the ones that aged out. That moving slice is a sliding window (a range that shifts forward).

**Say this out loud.** "I use a left marker and a right marker. The rule I keep is that every
time between them fits in the window. I take one new request at a time. If the oldest request is
now too far away, I move the left marker up. When the rule holds again, I count what is inside.
Two requests exactly `windowSeconds` apart still count as inside, so I drop only when the gap is
strictly bigger."

```java
import java.util.*;

public final class RollingWindow {
    public static int maxRequests(long[] timestamps, long windowSeconds) {
        if (timestamps == null || windowSeconds <= 0) {
            throw new IllegalArgumentException("timestamps required, windowSeconds > 0");
        }
        int left = 0;
        int best = 0;
        for (int right = 0; right < timestamps.length; right++) {
            while (timestamps[right] - timestamps[left] > windowSeconds) {
                left++;
            }
            best = Math.max(best, right - left + 1);
        }
        return best;
    }

    // Escalation: the obvious nested loop is O(n^2). Keep it to explain the improvement.
    public static int maxRequestsSlow(long[] timestamps, long windowSeconds) {
        int best = 0;
        for (int left = 0; left < timestamps.length; left++) {
            int count = 0;
            for (int right = left; right < timestamps.length; right++) {
                if (timestamps[right] - timestamps[left] > windowSeconds) {
                    break;
                }
                count++;
            }
            best = Math.max(best, count);
        }
        return best;
    }
}
```

**Complexity.** Here n is the number of timestamps. O(n) time means twice the data is about
twice the work. O(1) extra space means we use the same few variables either way. Each marker only
moves forward, at most n times. The slow version is O(n²) — double the data, about four times the
work — and times out on a full log.

**Trap.** Epoch values do not fit in an `int`, so the difference can go negative. Using `>=`
instead of `>` changes the answer at the exact boundary. If the caller sends an unordered dump,
sorting first adds O(n log n) time; otherwise reject the input.

**Interviewer follow-up.** "What if requests stream in forever?" Keep a deque (a list you can
push and pop at both ends) of times still in the window. Drop the oldest while it is outside.
That costs O(1) on average per arrival. Many API keys? Use a map from key to deque.

### P2. Deduplicate events by id, keeping the latest timestamp

**Problem.** An event feed delivers the same event more than once. Keep one event per `id`, the
one with the biggest `timestamp`. Return the survivors in the order each `id` first appeared.

**Constraints.** `0 <= events.size() <= 500_000`; ids are non-null strings; timestamps are
non-negative `long`; if two events for one id share the same timestamp, keep the first one
seen.

**In short:** Keep the newest note per name, but leave it in the spot where that name first arrived. A LinkedHashMap (a map that remembers insertion order) does both jobs.

**Say this out loud.** "I use a `LinkedHashMap` because it gives me two things. I can find an id
in one step, and it remembers the order keys were first added. Replacing a value does not move
the key. So first-appearance order stays intact. I replace an event only when the new timestamp
is strictly bigger. That makes ties predictable: first seen wins."

```java
import java.util.*;

public final class EventDeduper {
    public record Event(String id, long timestamp, String payload) { }

    public static List<Event> latestById(List<Event> events) {
        if (events == null) {
            throw new IllegalArgumentException("events required");
        }
        Map<String, Event> newest = new LinkedHashMap<>();
        for (Event event : events) {
            if (event == null || event.id() == null) {
                throw new IllegalArgumentException("bad event");
            }
            Event old = newest.get(event.id());
            if (old == null || event.timestamp() > old.timestamp()) {
                newest.put(event.id(), event); // existing key keeps its position
            }
        }
        return new ArrayList<>(newest.values());
    }
}
```

**Complexity.** O(n) average time and O(u) space, where n is the event count and u is the number
of unique ids. "Average" means the hash map is fast unless many keys land in the same slot.

**Trap.** A plain `HashMap` forgets the order. A `TreeMap` sorts by id and changes the order
again. Remove-then-put moves a key to the end, which gives last-update order, not
first-appearance order. A feed that never ends also needs a retention rule (a limit on how long
old data is kept) or memory grows forever.

**Interviewer follow-up.** "What if this is Kafka and late duplicates arrive after the window
closes?" Talk about idempotent consumers (handling the same event twice has the same effect as
once), a store keyed by id, and the difference between producer time and arrival time.

### P3. Top K slowest requests

**Problem.** From finished requests with an `id` and `latencyMs`, return the K slowest, from
slowest to fastest. Break equal latencies by smaller id first. This is the "ten worst calls" box
on a dashboard; we do not want to sort the whole trace store (the full log of calls).

**Constraints.** `0 <= requests.size() <= 1_000_000`; `1 <= K <= 100`; latency is a
non-negative `long`.

**In short:** Picture a shelf holding only the K slowest calls; the least slow one on that shelf is the first to go. A min-heap of size K (a list that keeps its smallest item at the front) is that shelf.

**Say this out loud.** "I keep at most K requests. The smallest latency in that group is the one
I can drop when a slower request shows up. A min-heap gives me that item right away. I compare
latency first, then id, so equal times still have a fixed order. At the end I sort only those K
results."

```java
import java.util.*;

public final class TopSlowRequests {
    public record Request(String id, long latencyMs) { }

    private static final Comparator<Request> EVICT_ORDER =
            Comparator.comparingLong(Request::latencyMs)
                      .thenComparing(Request::id, Comparator.reverseOrder());

    public static List<Request> topK(List<Request> requests, int k) {
        if (requests == null || k <= 0) {
            throw new IllegalArgumentException("requests required and k > 0");
        }
        PriorityQueue<Request> heap = new PriorityQueue<>(EVICT_ORDER);
        for (Request request : requests) {
            if (request == null || request.id() == null) {
                throw new IllegalArgumentException("bad request");
            }
            if (heap.size() < k) {
                heap.offer(request);
            } else if (EVICT_ORDER.compare(heap.peek(), request) < 0) {
                heap.poll();
                heap.offer(request);
            }
        }
        List<Request> out = new ArrayList<>(heap);
        out.sort(Comparator.comparingLong(Request::latencyMs).reversed()
                           .thenComparing(Request::id));
        return out;
    }
}
```

**Complexity.** O(n log K) time and O(K) space. O(log K) means each heap step roughly halves the
work. With K fixed at 10, this feels almost linear (growth in step with the input).

**Trap.** A max-heap of size K keeps the K fastest calls, the opposite of what we want. Sorting
everything costs O(n log n) and holds a million objects in memory. Equal latencies with no second
sort key make the output change between runs, which breaks tests.

**Interviewer follow-up.** "Top K per endpoint?" Keep one heap per endpoint and cap the number of
endpoints. "Exact p99 (the latency 99% of calls stay under)?" A heap of K is not enough; use a
histogram (counts in buckets) or a quantile sketch (an approximate summary).

### P4. Merge maintenance windows and count required rooms

**Problem.** Maintenance windows are half-open intervals `[start, end)` (the start counts, the
end does not). Merge any windows that overlap. Separately, find the fewest rooms needed so no two
windows in the same room overlap. A window ending at t does not overlap one starting at t.

**Constraints.** `0 <= windows.size() <= 200_000`; times are non-negative `long`; each
window satisfies `end > start`.

**In short:** Like gluing overlapping strips of tape into one long strip, then counting how many strips cover the busiest moment. Sorting by start plus a sweep (a walk through events in time order) does both jobs.

**Say this out loud.** "I sort the windows by start time. Then I walk them in order. If the next
start is at or before the current end, I stretch the current window. Otherwise I start a new one.
For rooms, I turn each window into two events: one start and one end. At the same time, I count
the end before the start, because a room freed at t can be reused at t. The highest count I see
is the room total."

```java
import java.util.*;

public final class MaintenanceWindows {
    public record Window(long start, long end) { } // [start, end)

    private static List<Window> sortedValidated(List<Window> windows) {
        if (windows == null) {
            throw new IllegalArgumentException("windows required");
        }
        List<Window> sorted = new ArrayList<>(windows);
        for (Window w : sorted) {
            if (w == null || w.end() <= w.start()) {
                throw new IllegalArgumentException("invalid window");
            }
        }
        sorted.sort(Comparator.comparingLong(Window::start).thenComparingLong(Window::end));
        return sorted;
    }

    public static List<Window> merge(List<Window> windows) {
        List<Window> sorted = sortedValidated(windows);
        if (sorted.isEmpty()) {
            return List.of();
        }
        List<Window> merged = new ArrayList<>();
        long start = sorted.get(0).start();
        long end = sorted.get(0).end();
        for (int i = 1; i < sorted.size(); i++) {
            Window w = sorted.get(i);
            if (w.start() <= end) {
                end = Math.max(end, w.end());
            } else {
                merged.add(new Window(start, end));
                start = w.start();
                end = w.end();
            }
        }
        merged.add(new Window(start, end));
        return merged;
    }

    public static int minimumRooms(List<Window> windows) {
        List<Window> sorted = sortedValidated(windows);
        List<long[]> events = new ArrayList<>(sorted.size() * 2);
        for (Window w : sorted) {
            events.add(new long[]{w.start(), +1});
            events.add(new long[]{w.end(), -1});
        }
        // -1 sorts before +1 at the same instant: end releases the room first.
        events.sort(Comparator.<long[]>comparingLong(e -> e[0]).thenComparingLong(e -> e[1]));
        int current = 0;
        int best = 0;
        for (long[] event : events) {
            current += (int) event[1];
            best = Math.max(best, current);
        }
        return best;
    }
}
```

**Complexity.** O(n log n) time to sort and O(n) space. The merge walk and the room walk each
take O(n). O(n log n) is sorting-sized work: each item takes a small number of comparisons.

**Trap.** Using `<` instead of `<=` splits windows that merely touch. Counting starts before
ends at the same instant adds one room too many. Comparing every pair is O(n²) and still misses
the peak count, because it never keeps a running total.

**Interviewer follow-up.** "Each team needs its own room pool?" Group by team, sweep each group,
then add peaks only if pools are separate. "Windows repeat every week?" Expanding them can
explode; store the repeat rule and sweep only a fixed horizon (a bounded stretch of time).

### P5. Detect a circular service dependency and return one cycle

**Problem.** Deployments come as pairs like `["A", "B"]`, meaning A depends on B. Find out if the
graph (a set of services joined by dependency links) has a cycle (a path that leads back to
itself). If it does, return one cycle with the first service repeated at the end. This is the idea
behind a circular-bean startup error.

**Constraints.** `0 <= edges.size() <= 200_000`; service names are non-null strings;
self-loops and duplicate edges are allowed.

**In short:** Like following "who depends on whom" notes until one note points back to someone you are already following. A depth-first search (walking one path as far as it goes before backing up) with colour labels spots the loop and prints the path.

**Say this out loud.** "I give every service a colour. White means I have not seen it. Grey means
it is on the path I am walking right now. Black means I am done with it. A grey neighbour means
the path loops back on itself. I keep the current path in a list, so when that happens I can cut
out just the loop and repeat the first name at the end."

```java
import java.util.*;

public final class DependencyCycles {
    public static List<String> findCycle(List<String[]> edges) {
        if (edges == null) {
            throw new IllegalArgumentException("edges required");
        }
        Map<String, LinkedHashSet<String>> graph = new LinkedHashMap<>();
        for (String[] edge : edges) {
            if (edge == null || edge.length != 2 || edge[0] == null || edge[1] == null) {
                throw new IllegalArgumentException("edge must be [from, to]");
            }
            graph.computeIfAbsent(edge[0], k -> new LinkedHashSet<>()).add(edge[1]);
            graph.computeIfAbsent(edge[1], k -> new LinkedHashSet<>());
        }
        Map<String, Integer> id = new LinkedHashMap<>();
        for (String service : graph.keySet()) {
            id.put(service, id.size());
        }
        int[] colour = new int[id.size()]; // 0 = unseen, 1 = on stack, 2 = done
        List<String> stack = new ArrayList<>();
        Map<String, Integer> position = new HashMap<>();
        for (String service : graph.keySet()) {
            if (colour[id.get(service)] == 0) {
                List<String> cycle = dfs(service, graph, id, colour, stack, position);
                if (!cycle.isEmpty()) {
                    return cycle;
                }
            }
        }
        return List.of();
    }

    private static List<String> dfs(String node,
                                    Map<String, LinkedHashSet<String>> graph,
                                    Map<String, Integer> id,
                                    int[] colour,
                                    List<String> stack,
                                    Map<String, Integer> position) {
        colour[id.get(node)] = 1;
        position.put(node, stack.size());
        stack.add(node);
        for (String next : graph.get(node)) {
            int c = colour[id.get(next)];
            if (c == 1) {
                List<String> cycle = new ArrayList<>(
                        stack.subList(position.get(next), stack.size()));
                cycle.add(next);
                return cycle;
            }
            if (c == 0) {
                List<String> found = dfs(next, graph, id, colour, stack, position);
                if (!found.isEmpty()) {
                    return found;
                }
            }
        }
        colour[id.get(node)] = 2;
        position.remove(node);
        stack.remove(stack.size() - 1);
        return List.of();
    }
}
```

**Complexity.** O(V + E) time and O(V + E) space. V is the number of services and E is the number
of links. The neighbour lists (`LinkedHashSet` adjacency) drop duplicate links in one step on
average and keep the walk predictable.

**Trap.** A simple visited flag cannot tell a back edge (a link to the current path) from a link
to a finished service, so it misses cycles. Duplicate edges alone are not cycles. A recursive
walk down 100,000 services can blow the call stack, which looks like a startup crash rather than
a tidy validation error.

**Interviewer follow-up.** "Return all cycles?" That is a bigger problem; find strongly connected
groups (clusters where every service can reach every other) and search inside each. "Need a valid
deploy order instead?" Run a topological sort (an order where each service comes after its
dependencies); if the result misses services, a cycle exists.

### P6. Smallest page size for a bounded number of pages

**Problem.** A records endpoint must serve `recordCount` rows in at most `maxPages` pages. Find
the smallest page size (rows per page) that does it. This is a "smallest setting that works"
problem.

**Constraints.** `0 <= recordCount <= 2_000_000_000`; `1 <= maxPages <= 1_000_000`.

**In short:** Like guessing the smallest box that fits all your files: try a size, check it, and throw away half the range. Binary search on an answer (repeated halving of a guess range) finds it in O(log n) steps.

**Say this out loud.** "Small page sizes need too many pages. From some size onward, every size
fits. That one-way switch makes binary search safe. I search for the first size that fits. I use
`long` for the bounds and the middle value, because adding two big `int` values overflows.
Counting pages needs rounding up, so a partial last page still counts."

```java
public final class PageSizer {
    public static int smallestPageSize(int recordCount, int maxPages) {
        if (maxPages <= 0) {
            throw new IllegalArgumentException("maxPages must be positive");
        }
        if (recordCount <= 0) {
            return 0;
        }
        long low = 1;
        long high = recordCount;
        while (low < high) {
            long mid = low + (high - low) / 2;
            if (fits(recordCount, mid, maxPages)) {
                high = mid;
            } else {
                low = mid + 1;
            }
        }
        return (int) low;
    }

    private static boolean fits(int records, long pageSize, int maxPages) {
        long pages = ((long) records + pageSize - 1) / pageSize; // ceiling, in long
        return pages <= maxPages;
    }
}
```

**Complexity.** O(log n) time, where n is the record count, and O(1) space. Each step roughly
halves the search range, so a billion rows take only a few dozen tries.

**Trap.** `int mid = (low + high) / 2` overflows at large bounds and goes negative, which loops
forever or crashes. Rounding down understates the page count for a partial page. If records have
very different byte sizes, the test stops being one-way; then you are solving a bytes problem,
not a rows problem.

**Interviewer follow-up.** "Records have different sizes?" Build a prefix sum (saved running
totals) of sizes and binary search the byte offset instead. "Cursor-based pagination?" There is
no page count to shrink, so the requirement changes shape.

### P7. Prefix autocomplete with top suggestions

**Problem.** Build a search-box autocomplete. Words arrive with a popularity score.
`suggest(prefix)` (the letters the user typed) returns up to K matches, highest score first.
Equal scores break by word order (alphabetical order).

**Constraints.** `0 <= words <= 200_000`; word length up to 50; `1 <= K <= 10`; scores are
non-negative `long`.

**In short:** Like a phone book you open letter by letter, with a tiny top-K list hanging off each page. A trie (a tree where each level is one more letter) finds the page; a min-heap of size K keeps the best suggestions.

**Say this out loud.** "I walk the typed letters one at a time through a trie (a tree of letters).
Each node (a point in the tree) keeps the best K words under it. When I add a word, I update
those small lists as I pass. A query just reads the list at the last letter. I also store the best
score per word, so re-adding a word cannot create two copies."

```java
import java.util.*;

public final class AutocompleteTrie {
    public record Term(String word, long score) { }

    private static final class Node {
        final Map<Character, Node> children = new HashMap<>();
        final PriorityQueue<Term> top = new PriorityQueue<>(
                Comparator.comparingLong(Term::score)
                          .thenComparing(Term::word, Comparator.reverseOrder()));
        final Map<String, Long> best = new HashMap<>();
    }

    private final Node root = new Node();
    private final int limit;

    public AutocompleteTrie(int limit) {
        if (limit <= 0) {
            throw new IllegalArgumentException("limit must be positive");
        }
        this.limit = limit;
    }

    public void add(String word, long score) {
        if (word == null || word.isEmpty()) {
            throw new IllegalArgumentException("word required");
        }
        Node node = root;
        offer(node, new Term(word, score));
        for (int i = 0; i < word.length(); i++) {
            node = node.children.computeIfAbsent(word.charAt(i), c -> new Node());
            offer(node, new Term(word, score));
        }
    }

    private void offer(Node node, Term term) {
        Long previous = node.best.get(term.word());
        if (previous != null && previous >= term.score()) {
            return;
        }
        if (previous != null) {
            node.top.removeIf(t -> t.word().equals(term.word())); // O(K)
        }
        node.best.put(term.word(), term.score());
        node.top.offer(term);
        if (node.top.size() > limit) {
            Term evicted = node.top.poll();
            node.best.remove(evicted.word(), evicted.score());
        }
    }

    public List<Term> suggest(String prefix) {
        if (prefix == null) {
            throw new IllegalArgumentException("prefix required");
        }
        Node node = root;
        for (int i = 0; i < prefix.length(); i++) {
            node = node.children.get(prefix.charAt(i));
            if (node == null) {
                return List.of();
            }
        }
        List<Term> out = new ArrayList<>(node.top);
        out.sort(Comparator.comparingLong(Term::score).reversed()
                            .thenComparing(Term::word));
        return out;
    }
}
```

**Complexity.** Insertion is O(L · (log K + K)), where L is word length: visit each letter and
fix the small heap. A query is O(P + K log K), where P is prefix length. Space is O(total
characters + N · K) at worst, with N the number of words.

**Trap.** Keeping every matching word at every node uses O(N · L) memory and explodes on a big
corpus. Adding the same word twice without the score check returns it twice. `char` indexing
breaks emoji and other multi-character symbols; use code points (whole Unicode characters) if
the search box is international.

**Interviewer follow-up.** "How do you cap memory?" Keep K small, store references instead of
copies, and rebuild from a sorted word list offline. "Typo tolerance?" That needs edit distance
(count of edits between words) or a fuzzy index, which is a different cost budget.

### P8. Range sums over an immutable ledger

**Problem.** An immutable ledger (a log that never changes once written) stores amounts in cents.
Many queries ask for the sum from index L to index R, both included. Answer each one in constant
time after one preprocessing pass.

**Constraints.** `0 <= amounts.length <= 1_000_000`; up to `1_000_000` queries; amounts may
be negative; indices are validated as `0 <= L <= R < n`.

**In short:** Like keeping a running bank balance after every entry, so any span is just two balances subtracted. A prefix sum (saved running totals) turns a slow scan into one subtraction.

**Say this out loud.** "Adding up inside every query is far too slow. Instead I save the total up
to each index. Then the sum from L to R is the total up to R minus the total just before L. I use
`long` (a bigger whole-number type) and `Math.addExact`, so a bad sum throws instead of quietly
wrapping to a negative number."

```java
public final class LedgerRanges {
    public static long[] buildPrefix(long[] amounts) {
        if (amounts == null) {
            throw new IllegalArgumentException("amounts required");
        }
        long[] prefix = new long[amounts.length + 1];
        for (int i = 0; i < amounts.length; i++) {
            prefix[i + 1] = Math.addExact(prefix[i], amounts[i]);
        }
        return prefix;
    }

    public static long rangeSum(long[] prefix, int left, int right) {
        if (prefix == null) {
            throw new IllegalArgumentException("prefix required");
        }
        int n = prefix.length - 1;
        if (left < 0 || right >= n || left > right) {
            throw new IllegalArgumentException("invalid range");
        }
        return Math.subtractExact(prefix[right + 1], prefix[left]);
    }

    // Escalation: this is O(n * q) and is why we build the prefix array.
    public static long rangeSumSlow(long[] amounts, int left, int right) {
        if (amounts == null || left < 0 || right >= amounts.length || left > right) {
            throw new IllegalArgumentException("invalid input");
        }
        long total = 0;
        for (int i = left; i <= right; i++) {
            total = Math.addExact(total, amounts[i]);
        }
        return total;
    }
}
```

**Complexity.** Preprocessing is O(n) time and O(n) space; each query is O(1). The slow version
is O(n · q), with q queries, and cannot handle a million queries.

**Trap.** Using `prefix[right] - prefix[left]` drops the last item, because both ends count.
Adding in `int` overflows silently. A precomputed prefix on a ledger that accepts writes serves
stale totals, which is a real production bug hiding as an algorithm exercise.

**Interviewer follow-up.** "Amounts get updated?" Use a Fenwick tree (a structure that updates
and sums in O(log n)) or a segment tree. "Need min and max too?" Segment tree. "Money in Java?"
Use integer cents with checks, or `BigDecimal` when the domain demands exact decimals.

### P9. All pairs in a sorted latency array with difference D

**Problem.** Given a sorted list of latencies, return every distinct pair `(a, b)` where
`b - a == D`. Each value pair appears once, in ascending order.

**Constraints.** `0 <= sorted.length <= 200_000`; latencies are non-negative `long` not
exceeding `10^12`; `D >= 0`.

**In short:** Like finding two shelf prices with a fixed gap: start at both ends and move the marker that is too far off. Two pointers (two markers on a sorted list) do this after repeats are collapsed.

**Say this out loud.** "A loop inside a loop is O(n²), too slow. The list is sorted, so I first
collapse repeats into values with counts. Then I use two markers. If the gap is too small, I move
the left one; too big, I move the right one. A match gets recorded and both markers move. For
D = 0 I need a value counted at least twice, since one item cannot pair with itself."

```java
import java.util.*;

public final class LatencyPairs {
    public static List<long[]> pairsWithDifference(long[] sorted, long d) {
        if (sorted == null) {
            throw new IllegalArgumentException("sorted input required");
        }
        if (d < 0) {
            throw new IllegalArgumentException("d must be non-negative");
        }
        List<long[]> pairs = new ArrayList<>();
        if (sorted.length < 2) {
            return pairs;
        }
        List<Long> values = new ArrayList<>();
        List<Integer> counts = new ArrayList<>();
        for (long v : sorted) {
            if (values.isEmpty() || values.get(values.size() - 1) != v) {
                values.add(v);
                counts.add(1);
            } else {
                counts.set(counts.size() - 1, counts.get(counts.size() - 1) + 1);
            }
        }
        int m = values.size();
        if (d == 0) {
            for (int i = 0; i < m; i++) {
                if (counts.get(i) >= 2) {
                    pairs.add(new long[]{values.get(i), values.get(i)});
                }
            }
            return pairs;
        }
        int left = 0;
        int right = 1;
        while (left < m && right < m) {
            long diff = values.get(right) - values.get(left);
            if (diff == d) {
                pairs.add(new long[]{values.get(left), values.get(right)});
                left++;
                right++;
            } else if (diff < d) {
                left++;
            } else {
                right++;
            }
        }
        return pairs;
    }
}
```

**Complexity.** O(n) time to collapse and scan, and O(m) space where m is the number of distinct
values. A loop inside a loop is O(n²). A hash set (a collection with fast lookups) is O(n) time
but O(n) space, and still needs duplicate removal.

**Trap.** For D = 0, returning `(x, x)` when x appears once is a classic miss. Repeat pairs appear
when duplicates are not collapsed. Values near the limits of `long` can overflow on subtract;
the stated bound avoids it, but say that out loud.

**Interviewer follow-up.** "Unsorted input?" Sort first for O(n log n), or use a hash set for O(n)
expected time at the cost of space. "Return index pairs?" Save first and last index per value
while collapsing.

### P10. Choose non-adjacent jobs for maximum profit

**Problem.** A scheduler runs at most one job per slot, and jobs in neighbouring slots share a
lock. Given each job's profit in slot order, pick non-neighbouring jobs with the biggest total
profit.

**Constraints.** `0 <= profit.length <= 100_000`; profits are non-negative `long`.

**In short:** Like picking chores on a calendar where you cannot work two days in a row. At each slot you either skip it or take it and jump back two slots. Dynamic programming (reusing answers from earlier slots) with two rolling numbers solves it.

**Say this out loud.** "At each slot I have two choices. Skip it and keep the best answer so far,
or take it and add its profit to the best answer from two slots back. I only need the last two
answers, so two variables are enough. If I had to show the chosen jobs, I would also keep a note
of each choice."

```java
public final class JobScheduler {
    public static long maxProfit(long[] profit) {
        if (profit == null) {
            throw new IllegalArgumentException("profit required");
        }
        long prev2 = 0; // best up to i-2
        long prev1 = 0; // best up to i-1
        for (long p : profit) {
            if (p < 0) {
                throw new IllegalArgumentException("profit must be non-negative");
            }
            long current = Math.max(prev1, Math.addExact(prev2, p));
            prev2 = prev1;
            prev1 = current;
        }
        return prev1;
    }
}
```

**Complexity.** O(n) time and O(1) space. Each slot does one comparison, so the work grows with
the number of jobs.

**Trap.** A greedy pick (best choice right now) fails: for `[8, 6, 4, 7]`, taking 8 then 4 gives
12, while 8 and 7 gives 15. An `int` total overflows with big profits. If "adjacent" really means
overlapping time windows, this slot model is wrong; sort by end time and use interval dynamic
programming instead.

**Interviewer follow-up.** "Slots form a circle, so first and last touch?" Run the same solve
twice: once without the first job and once without the last, then take the bigger total. "Return
the chosen jobs?" Record each decision and walk backwards.

### P11. Minimum servers to cover time intervals

**Problem.** Each job holds a server for a half-open interval `[start, end)`. Assign jobs to
servers with no overlap, using as few servers as possible. Explain why the choice is safe.

**Constraints.** `0 <= jobs.size() <= 200_000`; times are non-negative `long`; `end > start`.

**In short:** Like seating customers by always taking the table that frees up first. That greedy choice (best option right now) is safe here. A min-heap (a list that keeps the earliest end at the front) finds that table.

**Say this out loud.** "I sort jobs by start time. For each job, I look at the server that frees
earliest. If it is free by this job's start, I reuse it. If not, I add a server. Taking the
earliest free server cannot hurt later jobs, because it leaves the others free longer. The heap
finds that server quickly."

```java
import java.util.*;

public final class ServerAllocator {
    public record Job(long start, long end) { }

    public static int minimumServers(List<Job> jobs) {
        if (jobs == null) {
            throw new IllegalArgumentException("jobs required");
        }
        List<Job> sorted = new ArrayList<>(jobs);
        for (Job job : sorted) {
            if (job == null || job.end() <= job.start()) {
                throw new IllegalArgumentException("invalid job interval");
            }
        }
        sorted.sort(Comparator.comparingLong(Job::start).thenComparingLong(Job::end));

        PriorityQueue<long[]> busy = new PriorityQueue<>(
                Comparator.<long[]>comparingLong(a -> a[0]).thenComparingLong(a -> a[1]));
        int servers = 0;
        for (Job job : sorted) {
            if (!busy.isEmpty() && busy.peek()[0] <= job.start()) {
                long[] reused = busy.poll();
                busy.offer(new long[]{job.end(), reused[1]});
            } else {
                busy.offer(new long[]{job.end(), servers++});
            }
        }
        return servers;
    }
}
```

**Complexity.** O(n log n) time for sorting and heap steps, O(n) space. O(log n) means each heap
step roughly halves the work.

**Trap.** Using `<` instead of `<=` makes a job ending at t look busy at t, so you add a server
you do not need. Reusing a server that frees later also breaks the best result. Empty input must
return 0, not 1.

**Interviewer follow-up.** "Return the actual assignments?" The heap already keeps a server id;
collect job-and-id pairs as you go. "Servers have different skills?" Group jobs by skill first,
or call it a matching problem and say so.

### P12. Longest window of unique request ids

**Problem.** Given request ids from one client, find the longest stretch with no repeated id.
This is the "no duplicate in-flight request" check used before replay protection.

**Constraints.** `0 <= requestIds.length <= 200_000`; ids are non-null strings.

**In short:** Like scanning a queue and remembering who is already in it; when you meet a repeat, drop people from the front until it is gone. A sliding window with a set (a collection of unique values) keeps that memory.

**Say this out loud.** "I keep a set of ids inside my current stretch. When the next id is already
in the set, I remove ids from the left until it is not. Then I add the new id and measure the
stretch. Each id enters and leaves once, so the work grows linearly (in step with the input)."

```java
import java.util.*;

public final class UniqueRequestWindow {
    public static int longestDistinct(String[] requestIds) {
        if (requestIds == null) {
            throw new IllegalArgumentException("requestIds required");
        }
        Set<String> active = new HashSet<>();
        int left = 0;
        int best = 0;
        for (int right = 0; right < requestIds.length; right++) {
            String id = requestIds[right];
            if (id == null) {
                throw new IllegalArgumentException("null id");
            }
            while (active.contains(id)) {
                active.remove(requestIds[left]);
                left++;
            }
            active.add(id);
            best = Math.max(best, right - left + 1);
        }
        return best;
    }
}
```

**Complexity.** O(n) average time and O(min(n, distinct)) space. Each id is added and removed at
most once.

**Trap.** Using `if` instead of `while` leaves the duplicate in the set and ruins every later
count. Returning the window bounds instead of its length is a common misread, so restate the
output type first. Validate null ids yourself; some sets throw on their own.

**Interviewer follow-up.** "Combine this with a 60-second window?" Keep both a set and a queue of
timestamps; the answer must be unique and recent. "The stream never ends?" Keep bounded state and
keep emitting rolling answers.

---

## 5. How this list was assembled (29 Nov 2026)

These are 2026 backend coding-round themes drawn from current interview guides and candidate
reports. They are not a transcript of any one company's interview loop. Each problem appears
because Java backend and Spring Boot roles often add a pure coding round: rate limiting,
deduplication, latency analysis, dependency graphs, pagination, interval scheduling, and search.
Where a source is candidate-reported, treat it as a hint about how often a topic comes up, not a
confirmed script. No article text has been copied.

| Source | Type | Notes |
| --- | --- | --- |
| [JavaMakeUse — Spring Boot Interview Questions and Answers (2026 Edition)](https://www.javamakeuse.com/2026/10/spring-boot-interview-questions-and.html) | Interview guide | Useful as a signal for backend Java themes that surround the coding round: configuration, data access, services, and production concerns. Used for topic selection only. |
| [JavaMakeUse — Microservices Interview Questions for Java Developers](https://www.javamakeuse.com/2026/10/microservices-interview-questions-for.html) | Interview guide | Useful for service-shaped prompts: idempotency, event streams, dependency boundaries, and reliability. Problems here are original algorithm exercises inspired by those themes. |
| [Glassdoor — Spring Boot Java interview questions](https://www.glassdoor.com/Interview/spring-boot-java-interview-questions-SRCH_KO0,16.htm) | Candidate-reported prompts | Candidate-reported and not verified. Treat as a frequency signal for DSA plus backend coding rounds; direct page content may be gated by bot verification. |

---

## 6. Cheat sheet

One line per pattern. Say these out loud as you code.

| Pattern | One-line memory hook |
| --- | --- |
| Sliding window | Move right, shrink left, measure — never recompute the whole range. |
| LinkedHashMap dedupe | Put on an existing key keeps first-appearance order. |
| Top K | Min-heap of size K; the root is the element you would evict. |
| Interval merge | Sort by start; merge when next start is at most current end. |
| Cycle detection | Grey means on the current stack; a grey neighbour is a back edge. |
| Binary search on answer | Prove monotone, search first true, use long midpoints. |
| Trie | Prefix walk plus a bounded heap at each node. |
| Prefix sum | Answer is `prefix[R + 1] - prefix[L]` for inclusive ranges. |
| Two pointers | Compress duplicates, then let the larger difference decide which pointer moves. |
| DP over slots | `max(skip, takeTwoStepsBack + profit)`. |
| Greedy servers | Reuse the earliest-freeing resource when its end is at most the next start. |

---

## 7. Practical section — programming-round lab

### 7.1 Lab: run a 60-minute mock coding round

Use this as a live drill, not passive reading. Solve six problems with no notes. Then replay each
one while speaking the seven beats from section 2. Record yourself if you can.

```yaml
lab:
  duration_minutes: 60
  problems: [P1, P2, P3, P5, P8, P10]
  per_problem:
    restate_minutes: 2
    code_minutes: 18
    edge_cases_minutes: 3
    complexity_minutes: 2
  pass_rule: "compiles, handles empty input, states complexity before the interviewer asks"
  bonus_round: [P4, P6, P9, P11, P12]
```

**Lab output:** for each problem, write down the rule you kept true, the slow bound, the better
bound, and one boundary case you tested. Missing any one of the four means the problem is not
finished, even if the code passed.

### 7.2 Break-it drills

Each drill breaks one assumption on purpose.

| # | Drill | What it teaches |
| --- | --- | --- |
| 1 | Feed P1 a single timestamp and a zero-length window call. | Boundaries must be defined, not assumed. |
| 2 | Give P2 two events with the same id and identical timestamps. | Tie rules must be explicit and deterministic. |
| 3 | Give P3 200 requests with equal latency and K equal to 10. | Comparators need a secondary key. |
| 4 | Give P4 windows `[1, 5)` and `[5, 8)`. | Half-open endpoints are not overlaps. |
| 5 | Add a self-loop and a duplicate edge to P5. | Not every repeated edge is a cycle. |
| 6 | Set `recordCount = Integer.MAX_VALUE` and watch `int mid` break P6. | Midpoint arithmetic overflows quietly. |
| 7 | Put `Long.MAX_VALUE` at the end of P8's ledger. | Sum overflow must fail loudly. |
| 8 | Ask P9 for D equal to zero with every value unique. | One element is not a pair. |
| 9 | Replace P10's DP with a greedy pick and try `[8, 6, 4, 7]`. | Greedy is not a proof. |
| 10 | Change P11's reuse check to strict less-than. | Off-by-one becomes over-provisioning. |

### 7.3 Deliverable

Create a personal sheet named `week-7-programming-notes.md` in your own workspace (not in this
repository as part of this exercise) with:

- [ ] All 12 problems solved once from the statement alone, with no solutions open.
- [ ] For each solution, one sentence for the rule you kept true and one for the slow bound.
- [ ] A boundary-case table with at least six rows: empty, single, duplicates, tie, overflow, unsorted.
- [ ] Two problems where you wrote the slow version first, with the reason for the change.
- [ ] One 60-minute mock round recorded, including your answers to the follow-ups.
- [ ] A short list of patterns you still cannot implement in under ten minutes.

### 7.4 Self-check

1. Why is the sliding window in P1 O(n) even though it has a `while` loop?
2. In P2, why does updating a `LinkedHashMap` key leave the output order unchanged?
3. In P3, why do we use a min-heap, and what does the root (front item) stand for?
4. In P4, what changes if intervals include both ends instead of excluding the end?
5. In P5, why is a simple visited flag not enough to find a cycle?
6. In P6, how do you show the test stays one-way before you binary search?
7. In P8, what breaks if the ledger starts accepting updates tomorrow?
8. For any problem above, can you name the production failure mode before reading section 3?
