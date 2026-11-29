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
state the invariant, test the ugly edge cases, derive the complexity, and write code that
actually compiles. In this round, the framework will not rescue a bad algorithm.

---

## 1. What a backend programming round actually tests

A Spring Boot developer's coding round usually looks deceptively small. The problem is
phrased as a product story — "our rate limiter is complaining", "the audit feed has
duplicates", "the deploy graph sometimes hangs" — but the interviewer is scoring three
things that have nothing to do with annotations.

**1. Correctness under edge cases.** Empty input, one element, all elements identical,
duplicates, ties, and overflow are where most candidates lose the round. A solution that
works on the happy-path example but returns a wrong answer for an empty list is not a
solution. Say what happens at the boundary before you are asked.

**2. Complexity reasoning.** You must be able to say the input size out loud, name the
naive bound, and explain exactly which data structure removes the repeated work. An
interviewer who hears "HashMaps are fast" has learned nothing; one who hears "this removes
the inner loop, so we go from quadratic to linear" has learned that you can reason.

**3. Translating a vague requirement into a precise algorithm.** "Max requests in the last
minute" is not an algorithm. You must decide whether the window is inclusive at both ends,
whether timestamps are sorted, whether ties have a deterministic order, and what output
the caller needs. That precision is the same skill you use when a product owner says
"deduplicate events".

The table below is the pattern library. Recognising the shape is faster than memorising
solutions.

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

The next table is the edge-case checklist. Use it after you finish coding, not before you
start — but never skip it.

| Edge case | What the interviewer is looking for |
| --- | --- |
| Empty or null input | Define the contract and return an empty result rather than throwing an opaque exception. |
| Single element | Every loop that assumes a neighbour (`i + 1`) must still be safe. |
| Duplicates | Decide whether duplicates are collapsed, counted, or emitted as separate results. |
| Ties | Add a deterministic secondary key so tests are stable across JVM runs. |
| Overflow | Use `long` for epoch time, sums, and products; fail loudly with `Math.addExact` when a bound is breached. |
| Unsorted input | Either sort first and say so, or reject the input explicitly. Never assume silently. |

---

## 2. A repeatable talk-track for coding problems

Use the same seven beats every time. It converts panic into a predictable routine and gives
the interviewer a window into your thinking.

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
No auto-configuration, index, or cache fixes a quadratic loop over two million events.
Write the algorithm as if it will run in a plain Java service with no safety net.

When you are stuck, go back to step 3. Concretely writing the brute force usually reveals
which comparison is repeated, and that repeated comparison is the thing a set, map, heap,
or sorted order can remove.

---

## 3. Pattern → complexity → production failure mode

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

Work these in order the first time. The set deliberately mixes "pure" DSA with the shapes
Java backend interviewers actually set.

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

**Problem.** Given the request timestamps for one API key, already sorted ascending, return
the maximum number of requests that fall inside any rolling window of `windowSeconds`.
This is the number a rate limiter would compare with its configured quota.

**Constraints.** `0 <= timestamps.length <= 200_000`; timestamps are non-decreasing epoch
seconds in `[0, 10^15]`; `windowSeconds > 0`.

**Say this out loud.** "I keep a left pointer so that the half-open idea does not confuse
me. The invariant is: the range from left to right always fits in the window. After adding a
new rightmost timestamp I shrink from the left until the invariant is restored, then I
measure the range. Two timestamps exactly `windowSeconds` apart belong to the same window
under an inclusive rule, so I shrink only on strictly greater than."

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

**Complexity.** O(n) time and O(1) extra space. Each pointer moves forward at most n times.
The escalation version is O(n²) worst case and times out on a full log.

**Trap.** Storing epoch milliseconds in an `int` overflows and produces negative
differences. Using `>=` instead of `>` changes the answer at the exact boundary. Assuming
the array is sorted when the caller sends an unordered event dump gives a silently wrong
result — sort first and charge O(n log n), or reject the input.

**Interviewer follow-up.** "What if timestamps arrive as an unbounded stream?" Answer: keep
a deque of timestamps in the window, pop from the front while the oldest is outside the
window, and amortise O(1) per arrival. "What if there are many API keys?" Use a map from key
to deque.

### P2. Deduplicate events by id, keeping the latest timestamp

**Problem.** An event feed contains duplicate deliveries. Keep one event per `id` — the one
with the greatest `timestamp` — and return the survivors in the order each `id` first
appeared in the feed.

**Constraints.** `0 <= events.size() <= 500_000`; ids are non-null strings; timestamps are
non-negative `long`; if two events for one id share the same timestamp, keep the first one
seen.

**Say this out loud.** "A `LinkedHashMap` gives me both things I need: O(1) lookup by id and
insertion-order iteration. Updating an existing key does not move it, so first-appearance
order survives. I only replace the stored event when the new timestamp is strictly greater,
which settles ties deterministically."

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

**Complexity.** O(n) average time and O(u) space, where u is the number of unique ids.

**Trap.** A plain `HashMap` loses the required order; a `TreeMap` sorts by id and changes
semantics again. Repeatedly calling `remove` then `put` to "refresh" a key moves it to the
end, which is last-update order, not first-appearance order. Unbounded feeds also need a
retention policy or the map becomes a memory leak.

**Interviewer follow-up.** "What if the feed is Kafka and duplicates can arrive after the
window has closed?" Discuss idempotent consumers, a durable store keyed by id, and the
difference between "latest by producer timestamp" and "latest by arrival time".

### P3. Top K slowest requests

**Problem.** From a list of completed requests with `id` and `latencyMs`, return the K
slowest requests, ordered from slowest to fastest. Break latency ties by smaller id first.
This mirrors a dashboard widget that shows the ten worst calls without sorting the whole
trace store.

**Constraints.** `0 <= requests.size() <= 1_000_000`; `1 <= K <= 100`; latency is a
non-negative `long`.

**Say this out loud.** "I keep a min-heap of at most K elements. The root is the smallest of
the current top K, so it is exactly the element I can evict when a slower request arrives.
That gives O(n log K). I add a secondary comparator key so equal latencies do not produce
nondeterministic output."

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

**Complexity.** O(n log K) time and O(K) space. With K fixed at 10, this is close to linear
in practice.

**Trap.** Using a max-heap of size K keeps the K *fastest* elements, not the slowest.
Sorting everything is O(n log n) and materialises a million objects. Latency ties with no
secondary key make results differ between JVM runs, which turns a dashboard test into a
flaky test.

**Interviewer follow-up.** "What if you need the top K per endpoint?" Keep a map from
endpoint to heap, and bound the number of endpoints. "What if you need the exact p99?" Heap
of size K is not enough; use a histogram, t-digest, or a quantile sketch.

### P4. Merge maintenance windows and count required rooms

**Problem.** Maintenance windows are half-open intervals `[start, end)`. Produce the union
of overlapping windows, and separately compute the minimum number of rooms needed so no two
concurrent windows share a room. A window ending at time t does not overlap one starting at
time t.

**Constraints.** `0 <= windows.size() <= 200_000`; times are non-negative `long`; each
window satisfies `end > start`.

**Say this out loud.** "Sort by start, then fold: if the next start is at most the current
end, extend the current end with `max`; otherwise close the current window. For rooms I use
a sweep with two events per window, and I sort an end event before a start event at the same
instant, which encodes the half-open rule."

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

**Complexity.** O(n log n) time for sorting, O(n) space. The fold and sweep are each O(n).

**Trap.** Using `w.start() < end` treats touching windows as separate, which is wrong for
half-open intervals. Sorting events with start before end at equal times over-counts rooms
by one. The naive alternative — comparing every pair — is O(n²) and also counts concurrency
incorrectly because it never tracks the running maximum.

**Interviewer follow-up.** "What if each team needs its own room pool?" Group by team and run
the sweep per group, then sum the peaks only if pools are independent. "What if windows are
recurring?" Expansion can explode; store recurrence rules and sweep over a bounded horizon.

### P5. Detect a circular service dependency and return one cycle

**Problem.** Deployments are described as dependency pairs `["A", "B"]` meaning "A depends
on B". Detect whether the graph contains a cycle and, if so, return one cycle path with the
first service repeated at the end. This is the algorithm behind a circular-bean or
circular-service-dependency error.

**Constraints.** `0 <= edges.size() <= 200_000`; service names are non-null strings;
self-loops and duplicate edges are allowed.

**Say this out loud.** "I use three colours: white for unseen, grey for on the current DFS
stack, and black for finished. A grey neighbour is a back edge, which is a cycle. I keep a
stack and a position map so I can slice out exactly the cycle path instead of just saying
'cycle found'."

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

**Complexity.** O(V + E) time and O(V + E) space. `LinkedHashSet` adjacency deduplicates
edges in O(1) each and keeps traversal deterministic.

**Trap.** A boolean "visited" array cannot distinguish a back edge from a cross edge, so it
misses cycles. Duplicate edges are not cycles by themselves. A recursive DFS on a 100,000
service chain can throw `StackOverflowError`, which in production looks like a startup
failure rather than a clean validation message.

**Interviewer follow-up.** "Return all cycles?" That is a different problem — use strongly
connected components (Tarjan) and enumerate within each component. "Need a valid deploy
order instead?" Run Kahn's topological sort; if the output has fewer than V nodes, a cycle
exists.

### P6. Smallest page size for a bounded number of pages

**Problem.** A records endpoint must serve `recordCount` rows in at most `maxPages` pages.
Find the smallest page size that satisfies that limit. Page size is the number of rows per
page. This is a classic "find the minimum viable setting" binary-search-on-answer problem.

**Constraints.** `0 <= recordCount <= 2_000_000_000`; `1 <= maxPages <= 1_000_000`.

**Say this out loud.** "The predicate 'rows fit in maxPages' is false for small page sizes
and true from some size onward, so it is monotonic. I binary search the first true value.
I use `long` for the bound and the midpoint because `low + high` with two large `int` values
overflows. Ceiling division is `(records + pageSize - 1) / pageSize` in long arithmetic."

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

**Complexity.** O(log n) time where n is the record count, O(1) space.

**Trap.** `int mid = (low + high) / 2` overflows for large bounds and becomes negative,
causing an infinite loop or an exception. Using floor division instead of ceiling division
understates pages by one for partial pages. The predicate stops being monotonic if the API
adds a fixed per-page overhead in bytes and records have wildly different sizes — then the
"answer" is about bytes, not rows.

**Interviewer follow-up.** "Records have variable sizes?" Build a prefix sum of sizes and
binary search the starting byte offset, which is the same monotone idea one level deeper.
"What if pagination is cursor-based?" There is no page count to optimise; the requirement
changes shape entirely.

### P7. Prefix autocomplete with top suggestions

**Problem.** Implement a search-box autocomplete: words are added with a popularity score,
and `suggest(prefix)` returns up to K words with that prefix, highest score first, with
lexicographic order as the tie-break.

**Constraints.** `0 <= words <= 200_000`; word length up to 50; `1 <= K <= 10`; scores are
non-negative `long`.

**Say this out loud.** "A trie walks the prefix in O(prefix length). If every node keeps a
min-heap of at most K terms, insertion updates the heap at each visited node and a query
just reads the heap at the prefix node. I also keep a best-score map per node so re-adding a
word with a new score does not create duplicate suggestions."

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

**Complexity.** Insert O(L · (log K + K)) because of the bounded heap and duplicate
removal; query O(P + K log K). Space O(total characters + N · K) worst case.

**Trap.** Storing every matching word at every node is O(N · L) memory and becomes huge for
a large corpus. Adding the same word twice without deduplication returns it twice. Using
`char` indexes breaks emoji and other supplementary Unicode characters; iterate code points
with `codePoints()` if the search box is international.

**Interviewer follow-up.** "How do you cap memory?" Bound K, store references rather than
copies, and rebuild from a sorted corpus offline. "Typo tolerance?" That moves toward
edit-distance or a fuzzy index and is a different complexity budget.

### P8. Range sums over an immutable ledger

**Problem.** An immutable ledger stores integer amounts in cents. Given many queries of the
form "sum amounts from index L to index R inclusive", answer each in constant time after a
single preprocessing pass.

**Constraints.** `0 <= amounts.length <= 1_000_000`; up to `1_000_000` queries; amounts may
be negative; indices are validated as `0 <= L <= R < n`.

**Say this out loud.** "The naive approach sums inside each query and is O(n · q). With a
prefix array where `prefix[i + 1]` is the sum of the first i + 1 amounts, the answer is
`prefix[R + 1] - prefix[L]`. That is O(n + q) overall. I use `long` and `Math.addExact` so a
bad sum fails loudly instead of wrapping into a negative total."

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

**Complexity.** Preprocessing O(n) time and O(n) space; each query O(1). The escalation is
O(n · q) — quadratic when q grows with n — and is impossible at a million queries.

**Trap.** Off-by-one on inclusive ranges: using `prefix[right] - prefix[left]` drops the
last element. Accumulating in `int` overflows silently. Applying a precomputed prefix to a
ledger that accepts writes returns stale totals — a production bug disguised as an
algorithm exercise.

**Interviewer follow-up.** "What if amounts are updated?" Fenwick tree or segment tree gives
O(log n) update and query. "What if you need min and max, not sum?" Segment tree. "Money in
Java?" Use integer cents with explicit overflow checks, or `BigDecimal` when the domain
requires it.

### P9. All pairs in a sorted latency array with difference D

**Problem.** Given a sorted array of request latencies, return every distinct pair of values
`(a, b)` such that `b - a == D`. Each distinct value pair should appear once, in ascending
order.

**Constraints.** `0 <= sorted.length <= 200_000`; latencies are non-negative `long` not
exceeding `10^12`; `D >= 0`.

**Say this out loud.** "A nested loop is O(n²). Since the array is sorted, I compress it into
distinct values with counts first. Then two pointers walk the distinct values: if the
difference is too small I move the left pointer, if it is too large I move the right pointer,
and if it matches I record the pair and move both. For D equal to zero I need a value with a
count of at least two, because one element cannot pair with itself."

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

**Complexity.** O(n) time to compress and scan, O(m) space where m is the number of distinct
values. The naive nested loop is O(n²); a hash-set lookup per element is O(n) time but O(n)
space and needs deduplication anyway.

**Trap.** Returning `(x, x)` for D = 0 when x occurs once is a classic boundary failure.
Emitting the same value pair many times happens when duplicates are not compressed.
Subtracting values that span the full `long` range can overflow; the stated bound avoids it,
but say that out loud.

**Interviewer follow-up.** "What if the input is unsorted?" Sort first for O(n log n), or use
a hash set for O(n) expected time at the cost of space. "Return index pairs instead?" Store
first and last index per value during compression.

### P10. Choose non-adjacent jobs for maximum profit

**Problem.** A maintenance orchestrator can run one job per slot, but it cannot run jobs in
adjacent slots because they share a lock. Given the profit of each job in slot order, choose
a subset with no adjacent slots that maximises total profit.

**Constraints.** `0 <= profit.length <= 100_000`; profits are non-negative `long`.

**Say this out loud.** "This is the house-robber recurrence. At slot i I either skip it and
keep the best answer for i-1, or take it and add profit[i] to the best answer for i-2. Two
rolling variables are enough because I never look further back. If I needed the actual job
list, I would keep a parent array."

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

**Complexity.** O(n) time and O(1) space.

**Trap.** Greedy selection fails: for `[8, 6, 4, 7]`, taking 8 and then 4 gives 12, while
the optimal choice is 8 and 7 for 15. Using `int` for the total overflows with large
profits. If adjacency really means "overlapping time windows" rather than "next index",
this linear DP is the wrong model — sort by end time and use interval DP.

**Interviewer follow-up.** "What if the slots form a circle, so first and last are adjacent?"
Run the DP twice: once excluding the first job and once excluding the last, then take the
maximum. "How do you return chosen jobs?" Track the decision at each step in a boolean array
and walk backwards.

### P11. Minimum servers to cover time intervals

**Problem.** Jobs occupy a server for a half-open interval `[start, end)`. Assign each job to
a server without overlap and return the minimum number of servers required. Show that the
greedy choice is safe.

**Constraints.** `0 <= jobs.size() <= 200_000`; times are non-negative `long`; `end > start`.

**Say this out loud.** "Sort by start time. For each job, if the server that frees earliest
has `end <= start`, I reuse it; otherwise I allocate a new server. Earliest-end-first is
optimal because freeing the busiest resource soonest cannot hurt any later job. A min-heap
gives me that server in O(log n)."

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

**Complexity.** O(n log n) time for sorting and heap operations, O(n) space.

**Trap.** Using `busy.peek()[0] < job.start()` treats a job ending at t as still busy at t
and over-provisions. Reusing a server with a later end time instead of the earliest one
breaks optimality. Empty input must return 0, not 1.

**Interviewer follow-up.** "Return the actual assignments?" The heap already stores a server
id; collect `(job, id)` pairs as you go. "What if some servers have different capabilities?"
Group jobs by capability first, or model it as a matching problem and say so explicitly.

### P12. Longest window of unique request ids

**Problem.** Given a sequence of request ids from one client, find the length of the longest
contiguous window in which no id appears twice. This is the "no duplicate in-flight request"
check used before replay protection.

**Constraints.** `0 <= requestIds.length <= 200_000`; ids are non-null strings.

**Say this out loud.** "I keep a set of ids currently inside the window. When the rightmost
id is already present, I shrink from the left until it is gone. The invariant is that the
set equals the ids in `[left, right]`. Each index enters and leaves once, so it is linear."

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

**Complexity.** O(n) average time and O(min(n, distinct)) space.

**Trap.** Using `if` instead of `while` when shrinking leaves the duplicate in the set and
corrupts every later measurement. Returning the window bounds instead of the length is a
common misreading — restate the output type first. Null ids throw from the set in some
implementations; validate explicitly.

**Interviewer follow-up.** "Combine this with a 60-second window." Now maintain both a set
and a timestamp deque; the answer is the longest stretch that is unique *and* inside the
time window. "What if the stream never ends?" Keep bounded state and emit rolling answers.

---

## 5. How this list was assembled (29 Nov 2026)

These are recurring 2026 backend coding-round patterns drawn from current interview guides
and candidate-reported prompts, not a transcript of any one company's loop. The problems
were chosen because they repeatedly appear when Java backend and Spring Boot roles add a
pure coding round: rate limiting, event deduplication, latency analysis, dependency graphs,
pagination, interval scheduling, and search. Where a source is candidate-reported, treat it
as a signal of topic frequency, not a verified script. Article text has not been copied.

| Source | Type | Notes |
| --- | --- | --- |
| [JavaMakeUse — Spring Boot Interview Questions and Answers (2026 Edition)](https://www.javamakeuse.com/2026/10/spring-boot-interview-questions-and.html) | Interview guide | Useful as a signal for backend Java themes that surround the coding round: configuration, data access, services, and production concerns. Used for topic selection only. |
| [JavaMakeUse — Microservices Interview Questions for Java Developers](https://www.javamakeuse.com/2026/10/microservices-interview-questions-for.html) | Interview guide | Useful for service-shaped prompts: idempotency, event streams, dependency boundaries, and reliability. Problems here are original algorithm exercises inspired by those themes. |
| [Glassdoor — Spring Boot Java interview questions](https://www.glassdoor.com/Interview/spring-boot-java-interview-questions-SRCH_KO0,16.htm) | Candidate-reported prompts | Candidate-reported and not verified. Treat as a frequency signal for DSA plus backend coding rounds; direct page content may be gated by bot verification. |

---

## 6. Cheat sheet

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

Use this as a live drill, not passive reading. Solve six problems without notes, then
replay each one while narrating the talk-track from section 2. Record yourself if possible.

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

**Lab output:** for every problem, write down the invariant you stated, the naive bound, the
improved bound, and one boundary case you tested. If you cannot write all four, you have not
finished the problem even if the code passed.

### 7.2 Break-it drills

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

Create a personal sheet named `week-7-programming-notes.md` in your own workspace (not in
this repository as part of this exercise) with:

- [ ] All 12 problems solved once from the statement alone, without looking at the solutions.
- [ ] For each solution, one sentence naming the invariant and one sentence naming the naive bound.
- [ ] A boundary-case table with at least six rows: empty, single, duplicates, tie, overflow, unsorted.
- [ ] Two problems where you wrote the naive version first and then improved it, with the reason written down.
- [ ] One 60-minute mock round recorded, including the interviewer follow-up answers.
- [ ] A short list of patterns you still cannot implement in under ten minutes.

### 7.4 Self-check

1. Can you explain why the sliding window is O(n) even though it contains a `while` loop?
2. In P2, why does updating a `LinkedHashMap` key not change the output order?
3. In P3, why is the heap a min-heap and what exactly does the root represent?
4. In P4, what changes if intervals are closed at both ends instead of half-open?
5. In P5, why is a boolean visited flag insufficient for cycle detection?
6. In P6, how do you prove the predicate is monotonic before binary searching?
7. In P8, what breaks if the ledger starts accepting updates tomorrow?
8. For any problem above, can you name the production failure mode before reading section 3?
