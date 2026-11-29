---
title: "Week 9 — Programming Round"
track: "java"
week: 9
order: 10
type: "module"
hours: 10
summary: "Company-pattern coding interview problems with Java solutions: two pointers, hash maps, binary search, trees, graphs, dynamic programming, heaps, intervals, and backtracking — with complexity analysis and interview talk-tracks."
tags: ["interview", "programming-round", "dsa", "java", "coding", "complexity", "patterns"]
---

# Week 9 — Programming Round

**Goal by Friday:** given an unseen coding prompt, you can name the pattern in 60 seconds,
state the approach before you type, write compiling Java under 25 minutes, walk two examples
by hand, and finish with an honest complexity and failure-mode statement — without prompting
from the interviewer.

**This is not a problem bank to memorise.** A programming round tests whether you can map a
constraint to a data structure, keep the code correct while under time pressure, and notice
the edge case before the compiler or the interviewer does. A weak candidate starts typing and
discovers the pattern halfway through a broken loop. A strong candidate spends the first two
minutes asking questions, says the plan out loud, and writes the brute force first if the
optimal idea is not immediate.

Every solution below is a **method or class**, not a `main` wrapper, because that is how real
rounds are run. Assume `import java.util.*;` at the top of each snippet. Where two problems
share a helper (`TreeNode`, `Interval`), the first definition in this file applies.

---

## 1. How to run a programming round

The score is not "did you produce code". It is "did you produce correct code and can you
defend it". Use the same seven moves every time.

1. **Restate the problem in your own words.** One sentence. "I need the longest window with no
   repeated character, returning a length, not the substring itself." If you cannot say it,
   you do not understand it yet.
2. **Clarify constraints and edge cases out loud.** Ask about input size, empty input, null
   input, duplicates, negatives, whether the input may be mutated, and what to return when no
   answer exists. These questions are not hesitation; they are the round.
3. **State the approach BEFORE you type.** Say the pattern, the data structure, the invariant,
   and the complexity you expect: "I will keep a map of last-seen indices and a left boundary;
   the window is always valid, so each index is visited twice at most — O(n) time, O(k) space."
   This is the sentence interviewers remember, which is why we **state the approach before you
   type** every single time.
4. **Write a working brute force if stuck.** A slow correct answer beats a fast wrong one. Get
   the O(n²) version passing the examples, then improve one loop at a time. Most escalations in
   this module are exactly that transformation.
5. **Test two examples by hand.** One happy-path example from the prompt, one adversarial
   example: empty input, single element, all duplicates, all equal values, a cycle, or the
   boundary of the index range. Trace the variables on paper; do not trust your eyes.
6. **State time and space complexity with the variables named.** "O(n log n) time because of
   the sort, O(n) auxiliary space for the output list." Say what `n` means.
7. **Name one failure mode.** "This assumes 32-bit values fit in `long`, and it mutates the
   input grid. If the caller needs the grid intact, I copy it first." A candidate who names the
   limitation owns the solution; one who hides it gets probed until it breaks.

**Timing template for a 45-minute round:** 3 minutes clarifying, 2 minutes stating the plan,
15–18 minutes coding, 5 minutes hand-testing, 5 minutes complexity and follow-ups, remainder
for the interviewer's escalation. If you are silent for more than 30 seconds, say what you are
thinking.

---

## 2. Pattern selection and scale limits

Pattern recognition is a decision table, not magic. When you see the left column, say the
middle column out loud before writing anything.

| When you see... | Think... | First question to ask |
| --- | --- | --- |
| Sorted array plus a pair/target | Two pointers | Is the array really sorted, or only rotated? |
| Frequency, counting, "which items repeat" | Hash map | What is a canonical key for equality? |
| Sorted but rotated, or "first/last occurrence" | Binary search on boundaries | Is the predicate monotonic? Are duplicates allowed? |
| Longest/shortest contiguous window | Sliding window | What makes a window invalid, and can I shrink it? |
| Running total over ranges | Prefix sum | Do updates happen after queries? |
| Level, height, "by rows" | Tree BFS | Do I need the nodes or only the values? |
| Ancestor, subtree, BST property | Tree DFS | What bounds or path state must I carry? |
| Dependency, prerequisite, cycle | Graph + topological sort | Are edges directed? Can there be disconnected parts? |
| Grid / connected regions | Graph BFS/DFS | Are diagonals connected? May I mark the input? |
| Optimal substructure + overlapping subproblems | Dynamic programming | What is the state, and what is the transition? |
| Top-K, Kth, merge-K streams | Heap (or Quickselect) | Is K small relative to n? Are duplicates counted? |
| Overlapping ranges / meetings | Sort by start + sweep | Do touching endpoints count as overlapping? |
| Explore all combinations/permutations | Backtracking | Are choices distinct? When do I prune? |
| Prefix search / autocomplete | Trie | How many suggestions, and in what order? |

The second table is what separates a solution that passes examples from one that survives
production-sized input.

| Pattern | Typical time | Auxiliary space | What breaks at scale |
| --- | --- | --- | --- |
| Two pointers / sliding window | O(n) | O(1)–O(k) | A nested loop creeps back in; the window invariant stops holding when the pointer moves in the wrong order |
| Hash map | O(n) expected | O(n) | Bad key design (collisions in meaning, not just hashes), unbounded distinct keys, or mutating a key after insertion |
| Binary search | O(log n) | O(1) | Non-monotonic predicate, off-by-one on `left <= right`, or duplicates degrading the decision |
| BFS / DFS on tree or graph | O(V + E) | O(V) | Recursion stack on a skewed tree; revisiting nodes because no visited mark was set on enqueue |
| Topological sort | O(V + E) | O(V + E) | Reversed edges, ignoring isolated nodes, or confusing "a cycle exists" with "some node has no prereq" |
| DP, 2D | O(m·n) | O(m·n) | Memory on large states; confusing prefix indices with character indices |
| Heap / top-K | O(n log k) | O(k) | Using a max-heap and popping k times (O(n log n)), or wrong comparison direction |
| Sort + sweep intervals | O(n log n) | O(n) for output | Sorting by end, subtracting comparator values (overflow), or mutating caller-owned input |
| Backtracking | O(n·n!) or O(2^n) | O(n) recursion | Forgetting to undo state; no duplicate pruning when input contains repeats |
| Trie | O(L) insert, O(P + V) suggest | O(total characters) | Collecting an unbounded subtree on a short prefix; no limit on returned suggestions |

---

## 3. Two pointers and sliding window

### P1. Longest substring without repeating characters

**Problem.** Given a string, return the length of the longest contiguous substring containing
no repeated character. **Constraints:** `0 <= s.length() <= 10^5`; characters are ASCII; empty
string returns `0`; `null` is rejected with a clear exception.

**Say this out loud:** "I will hold a window `[left, right]` that is always valid. A map stores
the most recent index of each character. When I see a repeat inside the window, I jump `left`
past its previous position — using `max` so a pointer never moves backwards. Every index enters
and leaves once: O(n) time, O(min(n, alphabet)) space."

```java
public final class StringWindows {
    public static int lengthOfLongestSubstring(String s) {
        Objects.requireNonNull(s, "s");
        Map<Character, Integer> lastSeen = new HashMap<>();
        int left = 0;
        int best = 0;
        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            left = Math.max(left, lastSeen.getOrDefault(c, -1) + 1);
            lastSeen.put(c, right);
            best = Math.max(best, right - left + 1);
        }
        return best;
    }
}
```

**Complexity.** O(n) time, O(min(n, 128)) space for an ASCII alphabet.

**Trap.** Moving `left = lastSeen.get(c) + 1` without `Math.max`. On `"abba"`, when the second
`a` is read, the stored index of `a` (0) lies *before* the current `left` (2), so `left` would
jump backwards and the answer becomes wrong. The other trap is returning the substring instead
of its length when the prompt asks for a length.

**Follow-up.** "What if the alphabet is Unicode code points rather than `char`?" Switch the
loop to `s.codePoints()` and use `Map<Integer, Integer>`; index bookkeeping must then count
code points, not UTF-16 units, or the returned length changes meaning.

### P2. Maximum sum of a fixed-size window

**Problem.** Given an integer array and a window size `k`, return the maximum sum of any `k`
consecutive elements. **Constraints:** `1 <= k <= nums.length`; values up to `10^9`; the sum
may exceed `int` range; `null` and invalid `k` are rejected.

**Say this out loud:** "I compute the first window once, then slide: add the entering element,
subtract the leaving element. That makes each element touched twice, O(n) time and O(1)
extra space. I accumulate in `long` because ten values of `10^9` already overflow an `int`."

```java
public static long maxSumOfWindow(int[] nums, int k) {
    Objects.requireNonNull(nums, "nums");
    if (k <= 0 || k > nums.length) throw new IllegalArgumentException("bad window size: " + k);
    long window = 0;
    for (int i = 0; i < k; i++) window += nums[i];
    long best = window;
    for (int right = k; right < nums.length; right++) {
        window += nums[right] - (long) nums[right - k];
        best = Math.max(best, window);
    }
    return best;
}
```

**Complexity.** O(n) time, O(1) extra space.

**Trap.** Three failures hide here. Using `int` for `window` overflows silently. Starting the
loop at `right = k - 1` double-counts the last element of the first window. Forgetting the cast
to `long` in the subtraction means the arithmetic happens in `int` before widening, so the
overflow happens anyway.

**Follow-up.** "Now find the longest subarray with sum at least K, including negatives." A
plain sliding window is invalid because sums are not monotonic with negatives; use a prefix sum
plus a monotonic deque of candidate left boundaries, O(n) time and O(n) space. Say that before
you try to patch the window.

---

## 4. Hash maps

### P3. Group anagrams (with the required O(n²) escalation)

**Problem.** Given a list of lowercase words, group words that are anagrams of each other.
Return a map from group key to the words in that group, preserving the order in which groups
first appeared. **Constraints:** `0 <= words.size() <= 10^4`; each word length `<= 100`;
all characters are `a`–`z`; `null` entries are rejected.

**Say this out loud:** "The brute force compares every pair of words after sorting their
characters — O(n²·L log L), which dies at 10⁴ words. Instead I build a *canonical signature*: a
26-slot frequency vector encoded as `count#count#...`. Equal signatures mean equal multisets of
letters, so grouping is one pass: O(n·(L + 26)) expected time and O(n·L) space for the output.
I use `LinkedHashMap` so the result order is deterministic."

```java
public static Map<String, List<String>> groupAnagrams(List<String> words) {
    Objects.requireNonNull(words, "words");
    Map<String, List<String>> groups = new LinkedHashMap<>();
    for (String word : words) {
        Objects.requireNonNull(word, "null word");
        int[] counts = new int[26];
        for (int i = 0; i < word.length(); i++) {
            char c = word.charAt(i);
            if (c < 'a' || c > 'z') throw new IllegalArgumentException("lowercase a-z only: " + word);
            counts[c - 'a']++;
        }
        StringBuilder key = new StringBuilder();
        for (int count : counts) key.append(count).append('#');
        groups.computeIfAbsent(key.toString(), ignored -> new ArrayList<>()).add(word);
    }
    return groups;
}
```

**Complexity.** O(n·(L + 26)) expected time; O(n·L) space including returned strings.

**Trap.** Encoding counts as raw characters (`'a' + count`) silently collides once a letter
appears more than a few dozen times and relies on a narrow character range; the `#` delimiter
removes the ambiguity. The other common bug is sorting each word and using that as the key:
correct, but O(n·L log L) rather than O(n·L). Say the trade-off rather than letting the
interviewer find it.

**Follow-up.** "What if words can contain any Unicode and length is unbounded?" Replace the
fixed `int[26]` with `Map<Character, Integer>`, or use a sorted character array as the key if
the alphabet is too large to count. Both change the space profile; name which one you prefer
and why.

**Escalation recap.** The naive pairwise version is O(n²·L); the counting-signature version is
O(n·L). That transformation — replace repeated comparison with a canonical key — is the
single most reusable move in hash-map rounds.

---

## 5. Binary search

### P4. Search in a rotated sorted array

**Problem.** Given an array of distinct integers sorted in ascending order and then rotated
at an unknown pivot, return the index of `target` or `-1`. **Constraints:**
`0 <= nums.length <= 5000`; values are distinct; no duplicates in the base case.

**Say this out loud:** "The rotation guarantees that at least one half around `mid` is sorted.
I compare `nums[mid]` with `nums[right]` to decide which half is ordered, then check whether
the target lies inside that ordered half. If it does, I discard the other half; otherwise I
discard the ordered one. This is still binary search: O(log n) time, O(1) space."

```java
public static int searchRotated(int[] nums, int target) {
    Objects.requireNonNull(nums, "nums");
    int left = 0;
    int right = nums.length - 1;
    while (left <= right) {
        int mid = left + (right - left) / 2;
        if (nums[mid] == target) return mid;
        if (nums[left] <= nums[mid]) {                  // left half is sorted
            if (nums[left] <= target && target < nums[mid]) right = mid - 1;
            else left = mid + 1;
        } else {                                        // right half is sorted
            if (nums[mid] < target && target <= nums[right]) left = mid + 1;
            else right = mid - 1;
        }
    }
    return -1;
}
```

**Complexity.** O(log n) time, O(1) space.

**Trap.** Testing `nums[left] < nums[mid]` with a strict inequality loses the single-element
left half when `left == mid`, so add `<=`. The other bug is computing `mid = (left + right) / 2`
on large index ranges; `left + (right - left) / 2` avoids overflow. Empty input is handled
because `right` becomes `-1` and the loop never runs.

**Follow-up.** "Now allow duplicates." When `nums[left] == nums[mid] == nums[right]`, you cannot
tell which half is sorted; advance `right--` one step. Correct, but worst case degrades to
O(n) — for `[1,1,1,1,2,1]` you effectively scan. State the degradation; do not claim O(log n).

---

## 6. Trees

### P5. Binary tree zigzag level order

**Problem.** Return the node values of a binary tree level by level, alternating direction
between left-to-right and right-to-left starting left-to-right. **Constraints:** up to 10⁴
nodes; `null` root returns an empty list.

**Say this out loud:** "This is BFS with a direction flag. I capture `queue.size()` before
processing each level so newly enqueued children do not bleed into the current row. A `LinkedList`
used as a deque lets me `addLast` or `addFirst` in O(1) instead of reversing afterwards. O(n)
time, O(w) space where `w` is the maximum width."

```java
public static final class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;
    TreeNode(int val) { this.val = val; }
}

public static List<List<Integer>> zigzagLevelOrder(TreeNode root) {
    List<List<Integer>> answer = new ArrayList<>();
    if (root == null) return answer;
    var queue = new ArrayDeque<TreeNode>();
    queue.add(root);
    boolean leftToRight = true;
    while (!queue.isEmpty()) {
        int levelSize = queue.size();
        var row = new LinkedList<Integer>();
        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.remove();
            if (leftToRight) row.addLast(node.val);
            else row.addFirst(node.val);
            if (node.left != null) queue.add(node.left);
            if (node.right != null) queue.add(node.right);
        }
        answer.add(row);
        leftToRight = !leftToRight;
    }
    return answer;
}
```

**Complexity.** O(n) time, O(w) queue space plus O(n) for the result.

**Trap.** Using a `for (int i = 0; i < queue.size(); i++)` loop with a changing denominator:
children are added while the loop runs, so the level never ends. Capture the size first. The
second trap is flipping the flag for an empty level; flipping once per processed level is
correct.

**Follow-up.** "Do the same bottom-up." Reverse the completed list of rows at the end, or use
a deque of rows and `addFirst`. Both are O(n); mention that direction flags and row reversal
are the same idea expressed at different granularity.

### P6. Validate a binary search tree

**Problem.** Determine whether a binary tree is a valid BST. **Constraints:** node values are
Java `int`, including `Integer.MIN_VALUE` and `Integer.MAX_VALUE`; strict ordering — no
duplicates; up to 10⁴ nodes.

**Say this out loud:** "Checking only that each node's left child is smaller and right child is
larger is not enough; a deeper descendant can violate an ancestor's bound. I carry `(low, high)`
bounds down the tree and widen them to `long` so a node equal to `Integer.MIN_VALUE` is not
mistaken for the sentinel. That is O(n) time and O(h) recursion space."

```java
public static boolean isValidBst(TreeNode root) {
    return valid(root, Long.MIN_VALUE, Long.MAX_VALUE);
}

private static boolean valid(TreeNode node, long low, long high) {
    if (node == null) return true;
    long value = node.val;                       // widen before comparing
    if (value <= low || value >= high) return false;
    return valid(node.left, low, value) && valid(node.right, value, high);
}
```

**Complexity.** O(n) time, O(h) stack where `h` is tree height — O(n) for a skewed tree.

**Trap.** Using `int low`/`int high` initialized to `Integer.MIN_VALUE`/`MAX_VALUE`: a node with
`Integer.MIN_VALUE` is then rejected even when it is a legitimate leftmost node. Using `<`
instead of `<=` in the bound check silently accepts duplicates when the contract says strict.
If duplicates are allowed on one side, change exactly one comparison and say which side.

**Follow-up.** "Now give me the lowest common ancestor of two nodes." Walk from the root: if
both targets are below the current node, go down; if neither is, go up is impossible with a
single downward pass, so instead recurse left and right and return the first node where one
target appears in each subtree (or the node itself is a target). O(n) time, O(h) stack — and
that answer assumes parent pointers are not available.

---

## 7. Graphs

### P7. Number of islands

**Problem.** Given a 2D `char` grid of `'1'` (land) and `'0'` (water), count connected
components of land using 4-directional adjacency. **Constraints:** `rows × cols <= 10⁴`;
the grid may be mutated in place; diagonals are *not* connected.

**Say this out loud:** "I scan every cell; on the first unseen `'1'` I increment the count and
flood-fill that island with BFS, marking cells as `'0'` when I enqueue them so no cell is queued
twice. Encoding a cell as `row * cols + col` avoids a coordinate class. Every cell is visited
once: O(R·C) time, O(R·C) queue space in the worst case."

```java
public static int numIslands(char[][] grid) {
    Objects.requireNonNull(grid, "grid");
    if (grid.length == 0 || grid[0] == null || grid[0].length == 0) return 0;
    int rows = grid.length;
    int cols = grid[0].length;
    var queue = new ArrayDeque<Integer>();
    int islands = 0;
    for (int r = 0; r < rows; r++) {
        for (int c = 0; c < cols; c++) {
            if (grid[r][c] != '1') continue;
            islands++;
            grid[r][c] = '0';                            // mark on enqueue, not on dequeue
            queue.add(r * cols + c);
            while (!queue.isEmpty()) {
                int id = queue.remove();
                int cr = id / cols;
                int cc = id % cols;
                for (int[] d : new int[][] {{1, 0}, {-1, 0}, {0, 1}, {0, -1}}) {
                    int nr = cr + d[0];
                    int nc = cc + d[1];
                    if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;
                    if (grid[nr][nc] != '1') continue;
                    grid[nr][nc] = '0';
                    queue.add(nr * cols + nc);
                }
            }
        }
    }
    return islands;
}
```

**Complexity.** O(R·C) time, O(R·C) worst-case queue space.

**Trap.** Marking on dequeue instead of enqueue lets the same land cell be queued by two
neighbours before either is processed, inflating work. Checking `grid[nr][nc]` before the bounds
check throws `ArrayIndexOutOfBoundsException` at the edges. And if the caller owns the grid,
mutation is a contract violation — copy the rows first and say so.

**Follow-up.** "The grid is a live stream and cells flip from water to land." Recomputing the
flood fill per query is too expensive; use union-find with O(α(n)) amortised union and keep a
running component count. Name the trade-off: union-find handles additions easily, deletions
are the hard direction.

### P8. Course schedule (cycle detection with topological sort)

**Problem.** Given `numCourses` and a list of `[course, prerequisite]` pairs, return whether
all courses can be completed. **Constraints:** `0 <= numCourses <= 5000`; each edge has exactly
two ints; duplicate edges are possible and harmless.

**Say this out loud:** "A prerequisite must come before its course, so I build edges
`prereq -> course` and count indegrees. Kahn's algorithm starts from indegree-zero courses and
removes outgoing edges; if I process every course, there is no cycle. O(V + E) time and
O(V + E) space. This is a directed graph — an undirected cycle check would be wrong."

```java
public static boolean canFinish(int numCourses, int[][] prerequisites) {
    Objects.requireNonNull(prerequisites, "prerequisites");
    if (numCourses < 0) throw new IllegalArgumentException("numCourses");
    @SuppressWarnings("unchecked")
    List<Integer>[] graph = new List[numCourses];
    for (int i = 0; i < numCourses; i++) graph[i] = new ArrayList<>();
    int[] indegree = new int[numCourses];
    for (int[] edge : prerequisites) {
        if (edge == null || edge.length != 2) throw new IllegalArgumentException("bad edge");
        int course = edge[0];
        int prereq = edge[1];
        if (course < 0 || course >= numCourses || prereq < 0 || prereq >= numCourses)
            throw new IllegalArgumentException("edge out of range");
        graph[prereq].add(course);                     // prereq -> course
        indegree[course]++;
    }
    var ready = new ArrayDeque<Integer>();
    for (int i = 0; i < numCourses; i++) if (indegree[i] == 0) ready.add(i);
    int processed = 0;
    while (!ready.isEmpty()) {
        int course = ready.remove();
        processed++;
        for (int next : graph[course]) {
            if (--indegree[next] == 0) ready.add(next);
        }
    }
    return processed == numCourses;
}
```

**Complexity.** O(V + E) time, O(V + E) space. Note that this mutates `indegree`; copy it if
the caller needs it afterwards.

**Trap.** Reversing the edge direction makes a valid acyclic plan look cyclic, and vice versa.
The other mistake is returning `!ready.isEmpty()` at the end: an empty queue is exactly what a
fully processed graph looks like. Compare the processed count with `numCourses`, which also
counts isolated courses correctly.

**Follow-up.** "Return an actual valid order, not just a boolean." Collect each `course` as it
is removed from `ready`; the resulting list is a topological order. If several answers are
valid, replacing the deque with a priority queue gives the lexicographically smallest one at
O((V + E) log V).

---

## 8. Dynamic programming

### P9. House robber

**Problem.** Given non-negative money in each house on a street, return the maximum total you
can rob without robbing two adjacent houses. **Constraints:** `0 <= houses.length <= 10^5`;
each value up to `10^9`.

**Say this out loud:** "At each house the decision is take-or-skip. Taking depends on the best
through `i-2`; skipping depends on `i-1`. Two rolling variables are enough — I do not need the
whole array. O(n) time, O(1) space, and `long` for the accumulation."

```java
public static long rob(int[] houses) {
    Objects.requireNonNull(houses, "houses");
    long twoBack = 0;   // best up to i-2
    long oneBack = 0;   // best up to i-1
    for (int money : houses) {
        long current = Math.max(twoBack + money, oneBack);
        twoBack = oneBack;
        oneBack = current;
    }
    return oneBack;
}
```

**Complexity.** O(n) time, O(1) extra space.

**Trap.** The greedy "take every other house starting with the larger first" fails on
`[2,1,1,2]`: it picks houses 0 and 2 for `3`, while the optimum is `4` from houses 0 and 3.
The second trap is assigning `oneBack = current` before computing `twoBack`, which overwrites
the value the take branch needs. Update both from the old values.

**Follow-up.** "The houses are arranged in a circle." Then the first and last are adjacent,
so the answer is `max(rob(A[0..n-2]), rob(A[1..n-1]))` — two linear runs, still O(n) time and
O(1) space. For `n == 1`, return that single value.

### P10. Longest common subsequence

**Problem.** Given two strings, return the length of their longest common subsequence —
characters in the same relative order, not necessarily contiguous. **Constraints:** both
lengths `<= 2000`; empty string returns `0`.

**Say this out loud:** "Define `dp[i][j]` as the LCS length of the prefixes `a[0..i-1]` and
`b[0..j-1]`. If the last characters match, it is `dp[i-1][j-1] + 1`; otherwise it is the max of
dropping one character from either prefix. The `(m+1)×(n+1)` table makes the base case free:
row 0 and column 0 are zeros. O(m·n) time and space."

```java
public static int longestCommonSubsequence(String a, String b) {
    Objects.requireNonNull(a, "a");
    Objects.requireNonNull(b, "b");
    int m = a.length();
    int n = b.length();
    int[][] dp = new int[m + 1][n + 1];
    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (a.charAt(i - 1) == b.charAt(j - 1)) {
                dp[i][j] = dp[i - 1][j - 1] + 1;
            } else {
                dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
            }
        }
    }
    return dp[m][n];
}
```

**Complexity.** O(m·n) time, O(m·n) space.

**Trap.** Using `a.charAt(i)` with an `i` that runs to `m` throws at the last row. The table
index is a prefix *length*, so the character is at `i - 1`. Confusing LCS with longest common
*substring* is the conceptual trap: a substring must reset its counter when characters differ;
a subsequence carries previous state forward.

**Follow-up.** "Can you reduce the space?" Each row depends only on the previous row and the
current row's left neighbour. Keep two `int[n+1]` arrays and swap them: O(n) space, O(m·n)
time. To reconstruct the actual subsequence you need the full table or a divide-and-conquer
reconstruction, so ask whether the interviewer wants the length or the string.

---

## 9. Heaps

### P11. Kth largest element

**Problem.** Given an unsorted integer array and `k`, return the `k`th largest element by
position, counting duplicates as separate elements. **Constraints:** `1 <= k <= nums.length`;
`nums.length <= 10^5`.

**Say this out loud:** "I keep a min-heap of the `k` largest elements seen so far. When a new
value beats the heap's minimum, I evict that minimum and insert the new value. At the end the
heap root is exactly the `k`th largest. O(n log k) time, O(k) space — this matters when `k` is
small and `n` is large."

```java
public static int kthLargest(int[] nums, int k) {
    Objects.requireNonNull(nums, "nums");
    if (k <= 0 || k > nums.length) throw new IllegalArgumentException("bad k: " + k);
    var minHeap = new PriorityQueue<Integer>();
    for (int value : nums) {
        if (minHeap.size() < k) {
            minHeap.add(value);
        } else if (value > minHeap.peek()) {
            minHeap.poll();
            minHeap.add(value);
        }
    }
    return minHeap.peek();
}
```

**Complexity.** O(n log k) time, O(k) space.

**Trap.** Using a max-heap and polling `k - 1` times is O(n + k log n) to build plus poll, and
if you build by offering one at a time it becomes O(n log n) — correct but not the expected
answer. The subtler bug is `value >= minHeap.peek()`, which does extra work without changing
the result, or forgetting the `k > nums.length` check and returning `null` from `peek()` on an
empty heap.

**Follow-up.** "Can you do better than O(n log k) on average?" Quickselect partitions around a
pivot and recurses into only the side containing the target: O(n) expected time, O(n) worst
case, O(1) auxiliary space with an in-place partition. Then ask whether the input may be
mutated, because in-place partitioning changes it.

---

## 10. Intervals

### P12. Merge overlapping intervals

**Problem.** Given a list of inclusive intervals, merge every pair that overlaps. **Constraints:**
`0 <= intervals.size() <= 10^4`; each interval has two ints with `start <= end`; intervals that
touch at an endpoint count as overlapping; the input list must not be modified.

**Say this out loud:** "The pairwise version compares all pairs, O(n²), and still needs a
transitive merge pass. Sort by start instead, then sweep once keeping the current merged
start/end. A new interval overlaps when `next.start <= currentEnd` — with the endpoint rule the
interviewer just confirmed. O(n log n) time for the sort, O(n) space for the copy and result."

```java
public record Interval(int start, int end) {
    public Interval {
        if (start > end) throw new IllegalArgumentException("start > end");
    }
}

public static List<Interval> merge(List<Interval> input) {
    Objects.requireNonNull(input, "input");
    if (input.isEmpty()) return List.of();
    var sorted = new ArrayList<>(input);                     // do not mutate caller's list
    sorted.sort(Comparator.comparingInt(Interval::start));   // no subtraction overflow
    var result = new ArrayList<Interval>();
    int start = sorted.get(0).start();
    int end = sorted.get(0).end();
    for (int i = 1; i < sorted.size(); i++) {
        Interval next = sorted.get(i);
        if (next.start() <= end) {                           // touching counts as overlap
            end = Math.max(end, next.end());
        } else {
            result.add(new Interval(start, end));
            start = next.start();
            end = next.end();
        }
    }
    result.add(new Interval(start, end));
    return result;
}
```

**Complexity.** O(n log n) time, O(n) space for the sorted copy and output.

**Trap.** Comparing with `next.start() < end` drops the endpoint-touching case; using
`(a, b) -> a.start() - b.start()` as the comparator overflows for widely separated ints —
`Comparator.comparingInt` avoids it. Sorting in place violates the stated contract; the copy
is not optional.

**Follow-up.** "Minimum number of meeting rooms needed?" Same sort, but use a min-heap of end
times: for each interval, if the smallest end is `<= next.start`, reuse that room; otherwise
allocate one. O(n log n) time, O(n) space. That is the sweep idea expressed with a heap
instead of a single running interval.

---

## 11. Backtracking

### P13. All permutations of distinct integers

**Problem.** Given an array of **distinct** integers, return every permutation. **Constraints:**
`1 <= nums.length <= 8`; output size is `n!` so the bound matters.

**Say this out loud:** "I build one permutation at a time with a `boolean[] used` and a deque
path. At each depth I try every unused index, mark it, recurse, then undo the mark and the
path entry — the undo is what makes siblings independent. There are `n!` leaves and `n` work
per branch: O(n·n!) time, O(n) recursion/path space besides the output."

```java
public static List<int[]> permutations(int[] nums) {
    Objects.requireNonNull(nums, "nums");
    var result = new ArrayList<int[]>();
    backtrack(nums, new boolean[nums.length], new ArrayDeque<>(), result);
    return result;
}

private static void backtrack(int[] nums, boolean[] used,
                              Deque<Integer> path, List<int[]> result) {
    if (path.size() == nums.length) {
        result.add(path.stream().mapToInt(Integer::intValue).toArray());
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        used[i] = true;
        path.addLast(nums[i]);
        backtrack(nums, used, path, result);
        path.removeLast();
        used[i] = false;
    }
}
```

**Complexity.** O(n·n!) time, O(n) auxiliary space plus O(n·n!) output.

**Trap.** Forgetting `used[i] = false` after recursion means the second branch cannot reuse an
index that the first branch used — the result silently shrinks. Adding `path` itself to the
result is equally bad: the deque keeps mutating, so every stored "answer" ends up identical.
Snapshot with `toArray()`.

**Follow-up.** "Now the input may contain duplicates and results must be unique." Sort first,
then skip index `i` when `i > 0 && nums[i] == nums[i - 1] && !used[i - 1]`. That rule keeps
one representative of each equal-value group at each depth. Say the time bound still scales
with the number of *unique* leaves, not raw `n!`.

---

## 12. Trie

### P14. Autocomplete with a bounded prefix search

**Problem.** Implement a dictionary that supports inserting words and returning up to `limit`
words that start with a given prefix, in lexicographic order. **Constraints:**
`0 <= word.length() <= 100`; up to 10⁴ words; `limit <= 0` returns an empty list.

**Say this out loud:** "A trie makes the prefix walk O(P) instead of scanning all words. Each
node holds a sorted map of children and a terminal flag. From the prefix node I DFS the subtree,
stopping as soon as `limit` results are collected. Insert is O(L), suggest is O(P + visited
subtree), and space is the number of stored characters. A `TreeMap` gives deterministic
lexicographic order without sorting at query time."

```java
public final class Autocomplete {
    private static final class Node {
        final Map<Character, Node> children = new TreeMap<>();
        boolean terminal;
    }
    private final Node root = new Node();

    public void insert(String word) {
        Objects.requireNonNull(word, "word");
        if (word.isEmpty()) return;
        Node current = root;
        for (int i = 0; i < word.length(); i++) {
            current = current.children.computeIfAbsent(word.charAt(i), c -> new Node());
        }
        current.terminal = true;
    }

    public List<String> suggest(String prefix, int limit) {
        Objects.requireNonNull(prefix, "prefix");
        if (limit <= 0) return List.of();
        Node start = root;
        for (int i = 0; i < prefix.length(); i++) {
            start = start.children.get(prefix.charAt(i));
            if (start == null) return List.of();
        }
        var found = new ArrayList<String>();
        collect(start, new StringBuilder(prefix), found, limit);
        return found;
    }

    private void collect(Node node, StringBuilder word, List<String> found, int limit) {
        if (found.size() >= limit) return;
        if (node.terminal) found.add(word.toString());
        for (var entry : node.children.entrySet()) {
            if (found.size() >= limit) return;
            word.append(entry.getKey());
            collect(entry.getValue(), word, found, limit);
            word.setLength(word.length() - 1);
        }
    }
}
```

**Complexity.** O(L) insert; O(P + V) suggest where `V` is the visited subtree, capped by
`limit`; O(total stored characters) space.

**Trap.** Forgetting the `terminal` check at the prefix node means a word that is a prefix of
another word is never suggested. Forgetting `word.setLength(...)` after the recursive call
corrupts every later suggestion by leaving stale characters on the builder. And without the
`limit` guard, a one-character prefix over a million words returns the entire dictionary.

**Follow-up.** "Ten million words, memory constrained." A trie of `Node` objects has huge
per-node overhead; switch to a compressed trie (radix tree) or a sorted word list with binary
search over the prefix range. Then say which operation you are willing to slow down — that is
the trade-off the interviewer wants to hear.

---

## 13. Company-flavoured framing (29 Nov 2026)

These are **recurring interview patterns reported in current guides**, not verified
transcripts of any single company. Treat them as practice themes. Product-service rounds
commonly probe **arrays and strings** (windows, maps, sorting); fintech rounds lean on **trees
and graphs** for hierarchical or dependency data plus correctness under cycles; enterprise
service rounds more often reach for **dynamic programming** and careful boundary reasoning.
The same problem can appear in any of them — what changes is the framing and how strictly the
interviewer asks about scale and mutation.

- [DataCamp — Java interview questions](https://www.datacamp.com/blog/java-interview-questions). Broad question inventory; used as a coverage checklist for fundamental Java topics, not for coding solutions.
- [JavaMakeUse — 50 most asked Java interview questions (2026)](https://javamakeuse.com/2026/10/50-most-asked-java-interview-questions.html). Frequency signal for collection, JVM, and concurrency themes that surround a coding round; no content copied.
- [GeeksforGeeks — DSA](https://www.geeksforgeeks.org/dsa/). Pattern coverage reference for arrays, trees, graphs, DP, heaps, and backtracking; all solutions and talk-tracks in this module are original.

Do not memorise "company X asks problem Y". Memorise the left column of the pattern table and
the failure mode of each pattern; that transfers to prompts you have never seen.

---

## 14. Lab — timed mock programming round (3 h)

**Spec.** Pair up. The interviewer picks five problems from this module and two unseen variants
with the same pattern. Give the candidate 25 minutes per problem: no IDE autocomplete, one
editor buffer, no notes. The candidate must speak the seven moves from section 1, including the
approach before typing and a complexity plus failure-mode statement at the end. Record the
session.

### 14.1 Starter bug to explain out loud

```java
// "Why does this 'merge' lose intervals?" — answer in under 90 seconds.
int[][] a = {{1, 4}, {2, 3}};
int[][] b = {{1, 3}, {2, 4}};
// Comparing a[0][1] - b[0][1] as a comparator can overflow for extreme ints.
// And if a[0] and b[0] touch at an endpoint, "start < end" drops the merge.
```

Expected points: use `Comparator.comparingInt(Interval::start)`, decide the endpoint rule
explicitly, copy the caller's input, and extend `end` with `Math.max` rather than assuming the
second interval is longer.

### 14.2 Evidence to gather, not guess

Run each solution against at least three hand-built cases: the example from the prompt, the
empty/singleton boundary, and the adversarial case named in that problem's **Trap**. Write the
observed output next to the expected output. If you cannot explain a mismatch in one sentence,
you do not understand the code yet.

### 14.3 Scoring rubric

| Criterion | Points | What earns them |
| --- | --- | --- |
| Clarifying questions | 2 | Constraints, null/empty, duplicates, mutation, output shape |
| Pattern named before coding | 2 | Correct row of the selection table, stated aloud |
| Correct compiling Java | 3 | Bounds, overflow, and undo-state checks handled |
| Complexity and failure mode | 2 | Variables named; one concrete break described |
| Hand test | 1 | Two traces, one adversarial, matching the code |

### 14.4 The written artefact

For every problem scored below 7, write one paragraph: *the pattern I chose, the invariant I
failed to state, the exact line that broke, and the trap I will check first next time.*
Re-solve that problem a week later without reading your notes.

---

## 15. Break-it drills (1 h)

| # | Break it on purpose | What it teaches |
| --- | --- | --- |
| 1 | Remove `Math.max` from the sliding-window left update and run `"abba"` | A pointer must never move backwards |
| 2 | Use `int` for the window sum with `Integer.MAX_VALUE` values | Overflow happens before widening |
| 3 | Use raw characters as an anagram signature with a word of 100 identical letters | Delimit or count explicitly; encoding is part of the algorithm |
| 4 | Change `nums[left] <= nums[mid]` to `<` in rotated search | Single-element halves disappear |
| 5 | Let `queue.size()` change inside the BFS level loop | Children bleed into the current level |
| 6 | Validate a BST with `int` bounds and a node equal to `Integer.MIN_VALUE` | Sentinels collide with legitimate values |
| 7 | Check a grid neighbour before checking its bounds | Edge cells throw before the logic runs |
| 8 | Reverse the prerequisite edges in course schedule | Direction determines whether a cycle is real |
| 9 | Sort intervals with `a.start() - b.start()` at extreme ints | Comparator subtraction overflows |
| 10 | Skip `used[i] = false` in permutations | Shared state leaks across sibling branches |
| 11 | Remove the `limit` guard from trie collection | A short prefix returns the whole dictionary |

---

## 16. Deliverable

- [ ] All 14 problems solved once in a 25-minute slot each, with the talk-track spoken aloud
- [ ] Two unseen variants solved using only the pattern-selection table, no re-reading of solutions
- [ ] Every solution accompanied by a complexity statement naming `n`, `k`, `V`, or `m·n`
- [ ] One paragraph per weak problem: pattern, invariant, broken line, trap to check first
- [ ] Three break-it drills reproduced from scratch and explained without notes
- [ ] One follow-up escalation per pattern answered aloud (anagrams O(n²) to O(n·L), intervals O(n²) to O(n log n), kth largest heap to Quickselect)
- [ ] A timing log showing clarifying, planning, coding, testing, and complexity minutes — not just total time
- [ ] Sources section re-checked and dated if you revise this module later

---

## 17. Self-check

1. Why do you restate the problem and clarify constraints before choosing a data structure?
2. What exact sentence must you say before typing, and what does it buy you?
3. When should you deliberately write the O(n²) version first?
4. Why is `Math.max` required when moving the left boundary of a sliding window?
5. How do you make an anagram signature unambiguous without sorting every word?
6. In rotated binary search, which half do you trust and how do you detect it?
7. Why must BST bounds be widened to `long` when node values are `int`?
8. Why mark a grid cell visited on enqueue rather than on dequeue?
9. What does the processed-count check in topological sort catch that `queue.isEmpty()` does not?
10. Which two variables replace the DP array in house robber, and what does the circle variant change?
11. Why is `dp[i][j]` indexed by prefix lengths rather than character indices in LCS?
12. When is a min-heap of size `k` better than Quickselect, and when is it worse?
13. What endpoint rule decides whether two intervals merge, and why must you copy the input?
14. What two pieces of state must a backtracking solution undo after each recursive call?
15. Why does a trie need both a terminal flag and a result limit?
16. For each of the three company-flavoured themes, name one pattern and the scale failure you would mention.
