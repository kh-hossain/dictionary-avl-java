# Time & Space Complexity Notes

Below are complexity notes for the `Dictionary` API implemented atop an AVL tree. The AVL tree maintains height **O(log n)**, where *n* is the number of nodes (words).

> **Notation**: Use `log n` for logarithm base 2. Sequential operations add, not multiply, their complexities.

---

## Constructors

### `public Dictionary(String s)`
- **What it does:** Creates a dictionary with a single root word.
- **Time:** **O(1)**
- **Space:** **O(1)**

### `public Dictionary()`
- **What it does:** Creates an empty dictionary.
- **Time:** **O(1)**
- **Space:** **O(1)**

### `public Dictionary(File f)`
- **What it does:** Reads words (one per line) from a file and inserts each into the AVL tree.
- **Time:** **O(n log n)** overall for *n* words (each insert is O(log n) on current size; sum over n inserts is Θ(n log n)).
- **Space:** **O(n)** to store all words.

---

## Dictionary Operations

### `public boolean searchWord(String s)`
- **What it does:** Looks up a word using BST search on the AVL tree.
- **Time:** **O(log n)**
- **Space:** **O(1)**

### `public void addWord(String s)`
- **What it does:** Checks if the word exists; if not, inserts via AVL insert.
- **Time:** **O(log n)** (search O(log n) + insert O(log n) = O(log n)).
- **Space:** **O(1)** auxiliary; **O(1)** amortized growth per insertion.

### `public void deleteWord(String s)`
- **What it does:** Checks existence; if present, deletes via AVL delete (with possible rotations).
- **Time:** **O(log n)** (search O(log n) + delete O(log n) = O(log n)).
- **Space:** **O(1)**

### `public void exportDictionary(String fileName)`
- **What it does:** Writes words in sorted order using in‑order traversal.
- **Time:** **O(n)** — visits each node once; file writes are O(1) per node.
- **Space:** **O(h)** recursion depth where **h = O(log n)**.

### `public String findSimilar(String s)`
- **What it does:** Traverses the tree and pushes words that differ by exactly one edit (single substitution or a single insertion/deletion) onto a stack, then formats them as a comma‑separated list.
- **Time:** **O(n · k)**, where *k* is the maximum word length compared. The method walks the entire tree (in‑order) and performs O(k) character comparisons per candidate.
- **Space:** **O(h + m)** where **h = O(log n)** recursion depth and *m* is the number of matches stacked.

---

## Notes on Previous Errors
- Replaced misspelling **“complexcity”** → **“complexity.”**
- Fixed `O(log^2 n)` claims for `addWord` and `deleteWord` (they are sequential `search + update`, hence **O(log n)**, not nested).
- Corrected `exportDictionary` from **O(log n)** to **O(n)**.
- Corrected file‑constructor from **O(n)** to **O(n log n)**.
- Clarified that `findSimilar` traverses the **entire** tree (not a single search path), hence **O(n · k)**.
