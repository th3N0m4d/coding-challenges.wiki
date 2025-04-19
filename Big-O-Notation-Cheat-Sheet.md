

Big O describes how an algorithm's performance **scales** with input size `n`. It doesn’t care about hardware or specific constants—it’s all about the growth trend.

| Big O     | Name                | Description                                                                 | Example                |
|-----------|---------------------|-----------------------------------------------------------------------------|------------------------|
| `O(1)`    | Constant             | Fastest: doesn’t depend on input size                                       | Accessing array index  |
| `O(log n)`| Logarithmic          | Great: input size halves each step                                          | Binary search          |
| `O(n)`    | Linear               | Grows directly with input size                                              | Loop through array     |
| `O(n log n)` | Linearithmic      | Good: common in efficient sorts                                             | Merge/Quick sort       |
| `O(n^2)`  | Quadratic            | Meh: double loop, slow with big input                                       | Bubble sort, 2D grid   |
| `O(2^n)`  | Exponential          | Brutal: doubles with each step                                              | Recursive Fibonacci    |
| `O(n!)`   | Factorial            | Nightmare: every permutation                                                 | Traveling Salesman     |


![image](https://github.com/user-attachments/assets/98fb39ca-5e6e-4915-997a-a6bdc6573963)


🧠 **Pro Tips:**
- `log n` usually means `log₂(n)`
- If you nest loops → likely `O(n²)` or worse
- Ignore constants and lower terms: `O(3n + 100)` → `O(n)`

---

## 🧮 Common Algorithms & Their Runtimes

### ✅ Searching Algorithms

| Algorithm          | Best Case | Average | Worst Case | Notes                         |
|--------------------|-----------|---------|------------|-------------------------------|
| Linear Search      | O(1)      | O(n)    | O(n)       | No sort required              |
| Binary Search      | O(1)      | O(log n)| O(log n)   | Only works on sorted data     |

---

### 🔁 Sorting Algorithms

| Algorithm       | Best     | Average     | Worst       | Notes                          |
|------------------|----------|-------------|-------------|-------------------------------|
| Bubble Sort      | O(n)     | O(n²)       | O(n²)       | Never use this in real life   |
| Insertion Sort   | O(n)     | O(n²)       | O(n²)       | Good for small/mostly-sorted  |
| Selection Sort   | O(n²)    | O(n²)       | O(n²)       | Simple but inefficient        |
| Merge Sort       | O(n log n)| O(n log n) | O(n log n)  | Stable sort, good default     |
| Quick Sort       | O(n log n)| O(n log n) | O(n²)       | Fast in practice, but worst case exists
| Heap Sort        | O(n log n)| O(n log n) | O(n log n)  | Not stable, uses heap         |

---

### 🧵 Recursion & Backtracking

| Problem Type           | Time Complexity |
|------------------------|-----------------|
| Fibonacci (naive)      | O(2^n)          |
| Fibonacci (memoized)   | O(n)            |
| N-Queens               | O(n!)           |
| Subset generation      | O(2^n)          |

---

### 🌳 Trees & Graphs

| Algorithm               | Time Complexity      | Notes                           |
|------------------------|----------------------|---------------------------------|
| Tree Traversal (DFS/BFS)| O(n)                | Visit every node                |
| Graph BFS/DFS          | O(V + E)             | V = vertices, E = edges         |
| Dijkstra’s Algorithm   | O((V + E) log V)     | With min-heap (priority queue)  |
| Kruskal’s MST          | O(E log E)           | Sorting edges                   |
| Prim’s MST             | O(E + V log V)       | With min-heap                   |

