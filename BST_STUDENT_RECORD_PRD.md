# University Student Record Management System: Comprehensive Algorithmic Analysis & Visualizer PRD

**Academic Data Structures & Algorithms Specification | Version 1.0 | 24 November 2026**  
**Coursework: Data Structures Lab / Examination Viva Preparation**  
**Target Problem: Q1. University Student Record Management System – Binary Search Tree**  
**Core Technologies: HTML5, CSS3 Tokens, Vanilla ES6 JavaScript (Modules), SVG Rendering Engine**

---

## 1. Problem Statement & Academic Requirements

A university maintains student records containing:
* **Roll Number** (Unique integer primary search key)
* **Name** (Student full name, string)
* **Course** (Degree program / course code, e.g., CS101, string)
* **Marks** (Floating point percentage, e.g., 88.5%)
* **Calculated GPA & Letter Grade** (Derived payload)

### System Functional Requirements
1. **Frequent Insertion**: Support enrolling new student records dynamically while maintaining strict BST invariants.
2. **Frequent Deletion**: Support student withdrawals or dropouts, correctly handling all three deletion topologies (Leaf node, Single-child node, Two-children node via In-Order Successor swap).
3. **Frequent Search**: Instant search and retrieval of complete student profiles by roll number with visual comparison tracing.
4. **Ascending Order Display**: Render all active university records in strictly ascending order of roll numbers natively in $\Theta(N)$ time via In-Order Traversal ($\text{Left} \rightarrow \text{Root} \rightarrow \text{Right}$) without secondary sorting.

---

## 2. Theoretical Analysis & Academic Viva Answers

### 2.1 How a Binary Search Tree (BST) Manages Student Records
* **Primary Key vs. Satellite Data**: The `rollNumber` acts as the primary comparator. The `StudentRecord` object containing `name`, `course`, `marks`, and `gpa` represents satellite data carried inside the node payload.
* **BST Ordering Invariant**:
  $$\forall v \in \text{LeftSubtree}(u), \; \text{rollNumber}(v) < \text{rollNumber}(u)$$
  $$\forall w \in \text{RightSubtree}(u), \; \text{rollNumber}(w) > \text{rollNumber}(u)$$
* **Uniqueness Invariant**: No duplicate roll numbers are permitted. Attempting to insert an existing roll number updates the student's payload in place.
* **Ascending Order Display (In-Order Traversal)**:
  By recursively visiting $\text{Left} \rightarrow \text{Root} \rightarrow \text{Right}$, elements are yielded in strictly increasing order. Because every node is visited exactly once, the traversal takes optimal $\Theta(N)$ linear time and $O(H)$ recursion stack space.

### 2.2 Comparison: Binary Search Tree vs. Hash Table

| Criterion | Binary Search Tree (Unbalanced) | Self-Balancing BST (AVL Tree) | Chained Hash Table |
| :--- | :--- | :--- | :--- |
| **Search / Lookup** | $O(\log N)$ avg, $O(N)$ worst | $O(\log N)$ guaranteed | $O(1)$ expected, $O(N)$ worst |
| **Insertion / Update** | $O(\log N)$ avg, $O(N)$ worst | $O(\log N)$ guaranteed | $O(1)$ expected, $O(N)$ worst |
| **Deletion** | $O(\log N)$ avg, $O(N)$ worst | $O(\log N)$ guaranteed | $O(1)$ expected, $O(N)$ worst |
| **Ascending Order Display** | **$\Theta(N)$ Native** (Zero extra sort) | **$\Theta(N)$ Native** (Zero extra sort) | **$O(N \log N)$** (Requires dump & sort) |
| **Range Queries ($[K_1, K_2]$)** | $O(\log N + K)$ Pruned search | $O(\log N + K)$ Pruned search | $O(N)$ Full table scan |
| **Sequential Roll Resiliency**| **Fails**: Degenerates to $O(N)$ list | **Succeeds**: Rotations bound $H \le 1.44 \log_2 N$ | **Succeeds**: $O(1)$ expected |
| **Memory Overhead** | 2 pointers per node ($16$ bytes) | 2 pointers + height/BF ($20$ bytes) | Bucket array + chain pointers + resize |

### 2.3 Time & Space Complexity Derivation

```
┌──────────────────────────────┬──────────────┬──────────────┬──────────────┐
│ Data Structure               │ Best Case    │ Average Case │ Worst Case   │
├──────────────────────────────┼──────────────┼──────────────┼──────────────┤
│ Unbalanced BST (Search/Ins)  │ O(1)         │ O(log N)     │ O(N)         │
│ AVL Tree (Search/Ins/Del)    │ O(1)         │ O(log N)     │ O(log N)     │
│ Chained Hash Table (Lookup)  │ O(1)         │ O(1)         │ O(N)         │
│ BST In-Order Traversal       │ Θ(N)         │ Θ(N)         │ Θ(N)         │
│ Hash Table Ascending Report  │ O(N log N)   │ O(N log N)   │ O(N log N)   │
└──────────────────────────────┴──────────────┴──────────────┴──────────────┘
```

* **Best Case**: The searched roll number resides directly at the root node ($O(1)$ time).
* **Average Case**: Randomly distributed arrivals generate a bushy tree with average height $H \approx 2 \ln N \approx 1.386 \log_2 N \implies O(\log N)$.
* **Worst Case (The Sequential Roll Flaw)**: If university roll numbers arrive in strictly sequential order ($1001, 1002, 1003...$), every newcomer branches to the right. The tree degenerates into a singly linked list of height $H = N$. All search, insert, and delete operations collapse to $O(N)$.
* **Self-Balancing Resolution**: An AVL tree maintains $|BF(u)| \le 1$ using single (LL, RR) and double (LR, RL) rotations, guaranteeing $H < 1.44 \log_2(N + 2)$ and $O(\log N)$ time for all operations.

### 2.4 Academic Recommendation & Justification
* **Recommended Data Structure**: **Self-Balancing Binary Search Tree (AVL Tree)**.
* **Justification**:
  1. **Ascending Order Requirement**: The primary mandate requires frequently displaying student records in ascending order of roll numbers. A BST delivers this in $\Theta(N)$ native time, whereas a hash table scatters keys across buckets, requiring an expensive $O(N \log N)$ sorting pass on every report.
  2. **Range Reporting**: Registrars frequently query roll number blocks (e.g., Department range $1020-1080$). A BST prunes unrelated branches in $O(\log N + K)$ time, whereas a hash table must perform an exhaustive $O(N)$ full scan.
  3. **Sequential Admissions Resilience**: Real-world student roll numbers are generated sequentially. While standard BSTs degenerate into $O(N)$ linked lists, an AVL tree enforces logarithmic height via $O(1)$ rotations.

---

## 3. Visualizer Application Architecture

The visualizer lives in the self-contained `bst-visualizer/` directory:

1. **`index.html` (Overview & Scenario Hub)**:
   - Hero banner and project orientation.
   - 5 Quick-launch examination scenario cards:
     1. Standard Balanced Class & Ascending Order
     2. Sequential Skew (Degenerate $O(N)$ Tree)
     3. Case 3 Deletion (In-Order Successor Swap)
     4. BST vs. Hash Table Comparison Studio
     5. Theory, Diagrams & Interactive Viva Self-Quiz

2. **`visualizer.html` (Interactive Classroom Studio)**:
   - 4 guided one-click story buttons (`1. Enroll Sample Class`, `2. Print Graduation Roll`, `3. Student Drops Out`, `4. Sequential Roll Trap`).
   - Collapsible custom student enrollment form.
   - Standard BST vs. Self-Balancing AVL mode toggle.
   - High-contrast SVG tree canvas with dynamic Bézier branches.
   - Bidirectional scrubber with play, pause, step forward, step backward, and speed controls.
   - Live pseudocode tracker and plain-English teacher narration banner.

3. **`compare.html` (The Neat Bookshelf vs. The Fast Mailbox Jumble)**:
   - Simultaneous side-by-side execution of BST and Chained Hash Table.
   - Live visual counter comparison: Comparisons, Pointer moves, and Sorted Report Cost.
   - Demonstrates the Hash Table dump-and-sort penalty ($O(N \log N)$) vs BST native In-Order ($\Theta(N)$).

4. **`learn.html` (Theory, Proofs & Viva Guide)**:
   - Node memory layout and structural anatomy diagrams.
   - Exhaustive SVG diagrams for all 3 cases of node deletion.
   - Inductive proof and "Chronological Bookshelf" intuition for In-Order traversal.
   - Degenerate tree breakdown and the "100-Student Conga Line" analogy.
   - AVL 4 rotations diagram and "Playground Seesaw" principle.
   - Interactive 6-question viva exam self-quiz with real-time scoring.
   - Master 6-question viva question bank.

---

## 4. Test Suite & Verification

The project includes 30 automated unit tests executed via Node.js built-in test runner:
```bash
node --test bst-visualizer/tests/*.test.js
```
- `studentRecord.test.js` (5 tests): Entity validation, GPA and letter grade calculation.
- `bst.test.js` (8 tests): Insertion, search, 3-case deletion, in-order ordering, and 50-op random property tests.
- `avl.test.js` (5 tests): LL, RR, LR, RL rotations and $H \le 1.44 \log_2(N+2)$ height bound verification.
- `hashTable.test.js` (5 tests): Modulo hashing, collision chaining, search, deletion, and dump-and-sort.
- `steps.test.js` (3 tests): Snapshot immutability and monotonically increasing counters.
- `player.test.js` (4 tests): Play/pause state machine and reversible bi-directional scrubbing.
