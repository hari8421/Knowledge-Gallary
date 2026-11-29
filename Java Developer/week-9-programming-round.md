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

**This is not a problem bank to memorise.** A round tests whether you can match a constraint to
a data structure, keep the code right under time pressure, and spot the edge case before the
compiler or the interviewer does. A weak candidate starts typing and finds the pattern halfway
through a broken loop. A strong candidate spends two minutes asking questions, says the plan out
loud, and writes the brute force first if the best idea is not obvious.

Every solution below is a **method or class**, not a `main` wrapper, because that is how real
rounds are run. Assume `import java.util.*;` at the top of each snippet. Where two problems
share a helper (`TreeNode`, `Interval`), the first definition in this file applies.

---

## Plain-English glossary

- **Approach** — the plan you say out loud before you type.
- **Invariant** — a rule that stays true after every step of the loop.
- **Sliding window** — a moving frame over data; you slide it instead of rechecking every pair.
- **Two pointers** — two indexes that walk through the data together.
- **Hash map** — a lookup table that stores one value under a key.
- **Prefix sum** — the running total up to each position, so a range sum is a subtraction.
- **Binary search** — a search that halves the remaining choices at every step.
- **Monotone deque** — a queue kept in order so the best candidate sits at the front.
- **BFS (breadth-first search)** — visiting nodes row by row, like ripples from a stone.
- **DFS (depth-first search)** — following one path as far as it goes, then backing up.
- **Topological sort** — an order where each prerequisite comes before the thing that needs it.
- **Indegree** — the number of arrows pointing into a node; zero means it is ready.
- **DP state** — the small fact you save from a solved smaller problem.
- **Min-heap** — a heap that always keeps the smallest value on top.
- **Backtracking** — trying a choice, then undoing it so the next choice starts clean.
- **Trie** — a tree of letters where each path spells a word or prefix.

---

## 1. How to run a programming round

You are not scored on "did some code appear". You are scored on "is the code right, and can you
defend it". Use the same seven moves every time.

1. **Restate the problem in your own words.** One sentence. "I need the longest stretch with no
   repeated letter, and I must return a length, not the string." If you cannot say it simply, you
   do not understand it yet.
2. **Ask about the edges out loud.** How big is the input? Can it be empty or `null`? Are
   duplicates allowed? May I change the input? What do I return when there is no answer? These
   questions are not hesitation. They are the round.
3. **State the approach BEFORE you type.** Name the pattern, the data structure, and the cost you
   expect: "I will keep a map of last-seen positions and a left edge. The window stays valid, so
   each position is handled at most twice — O(n) time, O(k) space." Here O(n) means the work grows
   with the number of items — twice the data, about twice the work. This is the sentence
   interviewers remember, which is why we **state the approach before you type** every single
   time.
4. **Write a slow correct version if you are stuck.** A slow right answer beats a fast wrong one.
   Get the O(n²) version passing the examples, then improve one loop at a time. Most upgrades in
   this module are exactly that move.
5. **Test two examples by hand.** Use one normal example from the prompt and one nasty case:
   empty input, one item, all duplicates, a cycle, or the edge of the index range. Trace the
   variables on paper. Do not trust your eyes.
6. **Say the cost and name what it depends on.** "O(n log n) time because of the sort, O(n) extra
   space for the output." Say what `n` means. O(log n) means each step roughly halves the work.
7. **Name one way this can break.** "This assumes the values fit in `long`, and it changes the
   input grid. If the caller needs the grid intact, I copy it first." Naming the limit shows you
   own the solution. Hiding it invites questions until it breaks.

**Timing template for a 45-minute round:** 3 minutes clarifying, 2 minutes stating the plan,
15–18 minutes coding, 5 minutes hand-testing, 5 minutes complexity and follow-ups, remainder
for the interviewer's escalation. If you are silent for more than 30 seconds, say what you are
thinking.

---

## 2. Pattern selection and scale limits

Pattern recognition is a decision table, not magic. When you see the left column, say the middle
column out loud before writing anything.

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

The next table tells you whether your solution survives a production-sized input.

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

**In short:** Move a frame across the string, and when a letter repeats inside it, pull the
frame's left edge past the old letter.

Think of a picture frame sliding over a row of letters. You keep the frame clean of duplicates,
and you never slide its left edge backwards. That is the sliding window (a moving stretch you
update instead of rechecking every pair) idea.

**Say this out loud:** "I keep a window from `left` to `right`, and it is always clean. A map
(a lookup table that stores one value under a key) remembers the last place I saw each letter.
When a letter repeats inside the window, I move `left` just past its old spot. I use `max` so
`left` never goes backwards. Each letter enters once and leaves once: O(n) time,
O(min(n, alphabet)) space."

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

**Trap.** Writing `left = lastSeen.get(c) + 1` without `Math.max` lets `left` jump backwards. On
`"abba"`, the stored index of `a` is 0 while `left` is already 2. The answer goes wrong. Check
the output too: the prompt asks for a length, not the substring.

**Follow-up.** "What if the alphabet is Unicode code points rather than `char`?" Loop over
`s.codePoints()` and use `Map<Integer, Integer>`. Now count code points, not UTF-16 units, or the
returned length means something different.

### P2. Maximum sum of a fixed-size window

**Problem.** Given an integer array and a window size `k`, return the maximum sum of any `k`
consecutive elements. **Constraints:** `1 <= k <= nums.length`; values up to `10^9`; the sum
may exceed `int` range; `null` and invalid `k` are rejected.

**In short:** Add the incoming number, subtract the outgoing one, and your group total is ready
in one step.

Think of `k` people standing in a line. When one leaves and one joins, you update the total
instead of counting the whole line again. That is a fixed-size sliding window (a group of `k`
neighbouring values you move along the array).

**Say this out loud:** "I add up the first `k` numbers once. Then I add the incoming number and
subtract the outgoing one. Each number is touched twice: O(n) time and O(1) extra space. I use
`long` because ten values of `10^9` already overflow an `int`."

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

**Trap.** Three bugs hide here. Using `int` for `window` overflows silently. Starting at
`right = k - 1` counts the last element of the first window twice. Forgetting the cast to `long`
in the subtraction means `int` arithmetic happens first, so it overflows before widening.

**Follow-up.** "Now find the longest subarray with sum at least K, including negatives." A plain
window no longer works, because adding a negative number lowers the sum. Use a prefix sum (the
running total up to each index) plus a monotone deque (a queue kept in order so the best left
edge sits at the front). That is O(n) time and O(n) space. Say this before trying to patch the
window.

---

## 4. Hash maps

### P3. Group anagrams (with the required O(n²) escalation)

**Problem.** Given a list of lowercase words, group words that are anagrams of each other.
Return a map from group key to the words in that group, preserving the order in which groups
first appeared. **Constraints:** `0 <= words.size() <= 10^4`; each word length `<= 100`;
all characters are `a`–`z`; `null` entries are rejected.

**In short:** Give each word a name made from its letter counts, then drop words with the same
name into the same pile.

Think of sorting a drawer of socks. You do not compare every sock with every other sock. You
label each one and drop it into a pile. A hash map (a lookup table that stores one value under a
key) holds the piles.

**Say this out loud:** "Comparing every pair of words after sorting their letters is
O(n²·L log L). That dies at 10⁴ words. Instead I build a signature, a name made from the letter
counts. I count `a` to `z` and write the counts as `count#count#...`, so no two names blur
together. Words with the same signature go in one pile in a single pass: O(n·(L + 26)) expected
time and O(n·L) space for the output. I use `LinkedHashMap` so the piles keep their first-seen
order."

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

**Trap.** Encoding counts as raw characters (`'a' + count`) collides once a letter appears more
than a few dozen times. The `#` separator removes that ambiguity. Sorting each word and using
that as the key also works, but costs O(n·L log L) instead of O(n·L). Name that trade-off
yourself.

**Follow-up.** "What if words can contain any Unicode and length is unbounded?" Replace the
fixed `int[26]` with a `Map<Character, Integer>`, or use a sorted character array as the key if
the alphabet is too large to count. Both change the space used. Say which one you prefer and
why.

**Escalation recap.** Checking every pair costs O(n²·L). Building one key per word costs
O(n·L). Swapping repeated comparisons for one shared key is the most reusable move in hash-map
rounds.

---

## 5. Binary search

### P4. Search in a rotated sorted array

**Problem.** Given an array of distinct integers sorted in ascending order and then rotated
at an unknown pivot, return the index of `target` or `-1`. **Constraints:**
`0 <= nums.length <= 5000`; values are distinct; no duplicates in the base case.

**In short:** After a rotation, one half around the middle is still in order; search in that
half.

Think of a sorted row that was cut and swapped. At any middle point, one of the two sides still
reads in order. Binary search (repeatedly halving the search range) works once you know which
side that is.

**Say this out loud:** "I compare `nums[mid]` with `nums[right]` to see which half is in order.
Then I check whether the target fits inside that ordered half. If it does, I throw away the other
half. If it does not, I throw away the ordered half. Each step roughly halves the work:
O(log n) time, O(1) space."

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

**Trap.** Using `nums[left] < nums[mid]` with a strict inequality loses the single-element left
half when `left == mid`, so keep `<=`. Computing `mid = (left + right) / 2` can overflow on
large index ranges; `left + (right - left) / 2` avoids it. Empty input is fine because `right`
becomes `-1` and the loop never runs.

**Follow-up.** "Now allow duplicates." When `nums[left] == nums[mid] == nums[right]`, you cannot
tell which half is sorted. Move `right--` one step. The code stays correct, but the worst case
drops to O(n): for `[1,1,1,1,2,1]` you effectively scan. State that drop; do not claim O(log n).

---

## 6. Trees

### P5. Binary tree zigzag level order

**Problem.** Return the node values of a binary tree level by level, alternating direction
between left-to-right and right-to-left starting left-to-right. **Constraints:** up to 10⁴
nodes; `null` root returns an empty list.

**In short:** Read the tree one row at a time, and read every other row in the opposite
direction.

Think of people standing in rows. You read one row left to right, the next right to left. A
breadth-first search (BFS, visiting nodes row by row) gives you the rows, and a flag gives you the
direction.

**Say this out loud:** "I use BFS with a direction flag. Before I start a row, I save
`queue.size()` so children added during the row do not join it. A `LinkedList` used as a deque
(a queue that can add at either end) lets me add to the front or the back in O(1). No reversing
afterwards. O(n) time, O(w) space where `w` is the maximum width."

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

**Trap.** A loop like `for (int i = 0; i < queue.size(); i++)` checks a size that keeps changing.
Children join the row while it runs, so it never ends. Save the size first. Flip the direction
once per row you actually process, not once per empty row.

**Follow-up.** "Do the same bottom-up." Reverse the finished list of rows at the end, or use a
deque of rows and `addFirst`. Both are O(n). The direction flag and the row reversal are the same
idea at different scales.

### P6. Validate a binary search tree

**Problem.** Determine whether a binary tree is a valid BST. **Constraints:** node values are
Java `int`, including `Integer.MIN_VALUE` and `Integer.MAX_VALUE`; strict ordering — no
duplicates; up to 10⁴ nodes.

**In short:** Carry a lower and an upper limit down the tree; every node must sit inside its
limits.

Think of a corridor with gates. Each turn narrows the gate, and no node may step outside it. A
depth-first search (DFS, following one branch as far as it goes before backing up) carries those
limits down.

**Say this out loud:** "Checking only the left child and the right child is not enough. A deeper
node can break a limit set by an ancestor. I carry a `(low, high)` range down the tree and widen
it to `long`, so a node equal to `Integer.MIN_VALUE` is not mistaken for the sentinel. That is
O(n) time and O(h) recursion space."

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

**Trap.** Using `int` bounds of `Integer.MIN_VALUE` and `MAX_VALUE` rejects a real leftmost node
whose value is `Integer.MIN_VALUE`. Using `<` instead of `<=` in the bound check accepts
duplicates when the contract forbids them. If duplicates are allowed on one side, change exactly
one comparison and say which side.

**Follow-up.** "Now give me the lowest common ancestor of two nodes." Recurse from the root into
both subtrees. If one target is in each subtree, or the current node is a target, that node is
the answer. If both targets sit below one side, go into that side. O(n) time, O(h) stack — and
this assumes there are no parent pointers.

---

## 7. Graphs

### P7. Number of islands

**Problem.** Given a 2D `char` grid of `'1'` (land) and `'0'` (water), count connected
components of land using 4-directional adjacency. **Constraints:** `rows × cols <= 10⁴`;
the grid may be mutated in place; diagonals are *not* connected.

**In short:** Count islands by flooding each new piece of land and marking every cell you reach.

Think of a maze of land squares. Step onto one square, mark every connected square as visited,
then move on to the next unvisited island. A grid search (BFS or DFS over cells) uses only the
four neighbours: up, down, left, right.

**Say this out loud:** "I scan every cell. The first time I see a `'1'`, I count an island and
flood-fill it, visiting connected land with BFS. I mark a cell as `'0'` when I add it to the
queue, so two neighbours cannot queue it twice. I store a cell as `row * cols + col` instead of
making a small coordinate class. Every cell is seen once: O(R·C) time, O(R·C) queue space in the
worst case."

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

**Trap.** Marking on dequeue instead of enqueue lets two neighbours queue the same land cell
before either processes it. Checking `grid[nr][nc]` before the bounds check throws
`ArrayIndexOutOfBoundsException` at the edges. And if the caller owns the grid, changing it
breaks the contract. Copy the rows first and say so.

**Follow-up.** "The grid is a live stream and cells flip from water to land." Recomputing the
flood fill for every query is too slow. Use union-find with O(α(n)) amortised union (averaged
over many operations, effectively constant) and keep a running component count. Name the
trade-off: union-find handles additions easily, deletions are the hard direction.

### P8. Course schedule (cycle detection with topological sort)

**Problem.** Given `numCourses` and a list of `[course, prerequisite]` pairs, return whether
all courses can be completed. **Constraints:** `0 <= numCourses <= 5000`; each edge has exactly
two ints; duplicate edges are possible and harmless.

**In short:** Take the courses with no remaining prerequisites first; if you cannot finish them
all, there is a cycle.

Think of a to-do list where some tasks block others. You start with tasks that block nobody.
A topological sort (an order where each prerequisite comes before the course that needs it) gives
you that order, and Kahn's algorithm is the way to build it.

**Say this out loud:** "A prerequisite must come before its course, so I draw an edge
`prereq -> course` and count the arrows into each course, its indegree. Kahn's algorithm starts
from courses with indegree zero and removes their outgoing arrows. If I process every course,
there is no cycle. This graph has direction, so an undirected cycle check would be wrong.
O(V + E) time and O(V + E) space."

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

**Trap.** Reversing the arrows makes a valid plan look cyclic, and a cyclic one look valid.
Returning `!ready.isEmpty()` at the end is also wrong: an empty queue is exactly what a fully
processed graph looks like. Compare the processed count with `numCourses`. That also counts
courses with no edges at all.

**Follow-up.** "Return an actual valid order, not just a boolean." Collect each course as you
remove it from `ready`; that list is a topological order. If several orders are valid, use a
priority queue instead of the deque to get the smallest valid order at O((V + E) log V).

---

## 8. Dynamic programming

### P9. House robber

**Problem.** Given non-negative money in each house on a street, return the maximum total you
can rob without robbing two adjacent houses. **Constraints:** `0 <= houses.length <= 10^5`;
each value up to `10^9`.

**In short:** At each house, take it or skip it. You only need two running totals to decide.

Think of walking down a street and deciding house by house. Robbing this house rules out the next
one. Dynamic programming (saving the answer to a smaller problem so you do not redo it) turns
that decision into a short loop.

**Say this out loud:** "At each house I either take it or skip it. Taking uses the best total up
to `i-2`; skipping uses the best up to `i-1`. Two rolling variables are enough, so I do not need
the whole array. O(n) time, O(1) space, and `long` for the accumulation."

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

**Trap.** The greedy rule "take every other house, starting with the larger first" fails on
`[2,1,1,2]`. It picks houses 0 and 2 for `3`, while houses 0 and 3 give `4`. The second trap is
setting `oneBack = current` before computing `twoBack`, which overwrites the value the take
branch needs. Update both from the old values.

**Follow-up.** "The houses are arranged in a circle." Now the first and last houses are
neighbours. The answer is `max(rob(A[0..n-2]), rob(A[1..n-1]))`: two straight streets, still O(n)
time and O(1) space. For `n == 1`, return that single value.

### P10. Longest common subsequence

**Problem.** Given two strings, return the length of their longest common subsequence —
characters in the same relative order, not necessarily contiguous. **Constraints:** both
lengths `<= 2000`; empty string returns `0`.

**In short:** Fill a table with the best match for every pair of prefixes, then read the last
cell.

Think of two words laid side by side. You match letters in order, and skipping a letter is
allowed. A subsequence keeps the order but allows gaps. A table saves the best match so far for
each pair of prefixes.

**Say this out loud:** "I define `dp[i][j]` as the best match for the prefixes `a[0..i-1]` and
`b[0..j-1]`. If the last letters match, I take `dp[i-1][j-1] + 1`. If not, I take the better of
dropping a letter from one side or the other. The `(m+1)×(n+1)` table makes the empty-prefix case
free: row 0 and column 0 are zeros. O(m·n) time and space."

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

**Trap.** Using `a.charAt(i)` with an `i` that reaches `m` throws on the last row. The table index
is a prefix *length*, so the letter sits at `i - 1`. Also keep this distinct from longest common
*substring*: a substring resets its counter when letters differ, while a subsequence carries the
old result forward.

**Follow-up.** "Can you reduce the space?" Each row needs only the previous row and the cell to
its left. Keep two `int[n+1]` arrays and swap them: O(n) space, O(m·n) time. To rebuild the actual
subsequence you need the full table or a divide-and-conquer rebuild, so ask whether the
interviewer wants a length or the string.

---

## 9. Heaps

### P11. Kth largest element

**Problem.** Given an unsorted integer array and `k`, return the `k`th largest element by
position, counting duplicates as separate elements. **Constraints:** `1 <= k <= nums.length`;
`nums.length <= 10^5`.

**In short:** Keep the best `k` values you have seen; the smallest of those is the kth largest.

Think of keeping a pocket of the top `k` scores. When a new score beats the worst one in your
pocket, swap them. A min-heap (a heap that keeps the smallest value on top) gives you that worst
value instantly.

**Say this out loud:** "I keep a min-heap of the `k` largest values seen so far. When a new value
beats the heap's minimum, I remove that minimum and add the new value. At the end the heap's top
is exactly the `k`th largest. O(n log k) time, O(k) space — this matters when `k` is small and
`n` is large."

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

**Trap.** A max-heap with `k - 1` polls is O(n + k log n) to build and poll, and adding values one
by one makes it O(n log n). Correct, but not the expected answer. Writing `value >=
minHeap.peek()` does extra work for no benefit. Forgetting `k > nums.length` makes `peek()`
return `null` on an empty heap.

**Follow-up.** "Can you do better than O(n log k) on average?" Quickselect splits around a pivot
and only recurses into the side holding the target: O(n) expected time, O(n) worst case, O(1)
auxiliary space with an in-place split. Ask whether the input may be changed, because an in-place
split changes it.

---

## 10. Intervals

### P12. Merge overlapping intervals

**Problem.** Given a list of inclusive intervals, merge every pair that overlaps. **Constraints:**
`0 <= intervals.size() <= 10^4`; each interval has two ints with `start <= end`; intervals that
touch at an endpoint count as overlapping; the input list must not be modified.

**In short:** Sort by start time, then walk once and join any range that touches the one you are
holding.

Think of appointment cards laid out in time order. You keep one open appointment and extend its
end whenever the next card runs into it. That single walk is a sweep (one ordered pass over
sorted data).

**Say this out loud:** "Comparing all pairs is O(n²) and still needs a merge pass. I sort by
start and sweep once, keeping the current start and end. A new range overlaps when
`next.start <= currentEnd`, using the endpoint rule we just agreed. O(n log n) time for the sort,
O(n) space for the copy and result."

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

**Trap.** Using `next.start() < end` loses the endpoint-touching case. A comparator of
`(a, b) -> a.start() - b.start()` overflows for far-apart ints; `Comparator.comparingInt` avoids
it. Sorting the caller's list in place breaks the contract, so the copy is not optional.

**Follow-up.** "Minimum number of meeting rooms needed?" Sort the same way, but keep a min-heap
of end times. If the smallest end is `<= next.start`, reuse that room; otherwise take a new one.
O(n log n) time, O(n) space. This is the sweep idea with a heap instead of one running range.

---

## 11. Backtracking

### P13. All permutations of distinct integers

**Problem.** Given an array of **distinct** integers, return every permutation. **Constraints:**
`1 <= nums.length <= 8`; output size is `n!` so the bound matters.

**In short:** Build one ordering at a time, and undo each choice so the next branch starts clean.

Think of arranging books on a shelf. Pick one book, arrange the rest, then put it back and try
another. Backtracking (try a choice, undo it, try the next) explores every ordering without
building them all at once.

**Say this out loud:** "I build one permutation at a time with a `boolean[] used` and a deque for
the path. At each level I try every unused index, mark it, recurse, then undo the mark and the
path entry. That undo is what keeps sibling branches independent. There are `n!` leaves and `n`
steps per branch: O(n·n!) time, O(n) recursion/path space besides the output."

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

**Trap.** Forgetting `used[i] = false` means later branches cannot take an index an earlier
branch used, so the result silently shrinks. Adding `path` itself to the result is just as bad:
the deque keeps changing, so every stored "answer" ends up the same. Take a snapshot with
`toArray()`.

**Follow-up.** "Now the input may contain duplicates and results must be unique." Sort first.
Then skip index `i` when `i > 0 && nums[i] == nums[i - 1] && !used[i - 1]`. That keeps one
representative of each equal-value group at each level. Say the time bound now scales with the
number of *unique* leaves, not raw `n!`.

---

## 12. Trie

### P14. Autocomplete with a bounded prefix search

**Problem.** Implement a dictionary that supports inserting words and returning up to `limit`
words that start with a given prefix, in lexicographic order. **Constraints:**
`0 <= word.length() <= 100`; up to 10⁴ words; `limit <= 0` returns an empty list.

**In short:** Walk down a letter tree to the prefix, then collect words from that branch until
you reach the limit.

Think of a family tree made of letters. Follow the spelling of the prefix, then list the names
under that branch. A trie (a tree of letters where each path spells a word or prefix) makes that
walk fast, and a depth-first walk collects the suggestions.

**Say this out loud:** "A trie makes the prefix walk O(P) instead of scanning every word. Each
node keeps a sorted map of children and a flag for 'a word ends here'. From the prefix node I
walk the subtree and stop as soon as I have `limit` results. Insert is O(L), suggest is O(P +
visited subtree), and space is the number of stored characters. A `TreeMap` keeps the order
alphabetical without sorting at query time."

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

**Trap.** Forgetting the `terminal` check means a word that is a prefix of another word never
gets suggested. Forgetting `word.setLength(...)` after the recursive call leaves stale letters on
the builder and corrupts later suggestions. Without the `limit` guard, a one-letter prefix over a
million words returns the whole dictionary.

**Follow-up.** "Ten million words, memory constrained." A trie of `Node` objects carries a lot of
per-node overhead. Switch to a compressed trie (radix tree), or keep a sorted word list and
binary search to the prefix range. Then say which operation you are willing to slow down. That
is the trade-off the interviewer wants to hear.

---

## 13. Company-flavoured framing (29 Nov 2026)

These are **recurring interview patterns reported in current guides**, not verified transcripts
of any single company. Treat them as practice themes. Product-service rounds often probe
**arrays and strings** — windows, maps, sorting. Fintech rounds lean on **trees and graphs** for
hierarchies and dependencies, plus correctness when cycles appear. Enterprise service rounds
reach for **dynamic programming** and careful boundary reasoning. The same problem can appear
in any of them. What changes is the framing and how strictly the interviewer asks about scale
and mutation.

- [DataCamp — Java interview questions](https://www.datacamp.com/blog/java-interview-questions). Broad question inventory; used as a coverage checklist for fundamental Java topics, not for coding solutions.
- [JavaMakeUse — 50 most asked Java interview questions (2026)](https://javamakeuse.com/2026/10/50-most-asked-java-interview-questions.html). Frequency signal for collection, JVM, and concurrency themes that surround a coding round; no content copied.
- [GeeksforGeeks — DSA](https://www.geeksforgeeks.org/dsa/). Pattern coverage reference for arrays, trees, graphs, DP, heaps, and backtracking; all solutions and talk-tracks in this module are original.

Do not memorise "company X asks problem Y". Memorise the left column of the pattern table and
the failure mode of each pattern. Those transfer to prompts you have never seen.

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
