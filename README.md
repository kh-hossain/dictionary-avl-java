# Dictionary — AVL Tree (Java)

A Java implementation of a **Dictionary** backed by an **AVL Tree** (self‑balancing BST). It supports adding, searching, deleting words, finding similar words (edit distance 1 by substitution or single insertion/deletion as implemented), and exporting the dictionary to a sorted text file via in‑order traversal.

## Project Structure

```
dictionary-avl-java/
├─ README.md
├─ docs/
│  ├─ Report.md           # Converted from Report.docx
│  └─ images/             # Images extracted from the report
├─ src/                   # Java sources
│  ├─ AVLTree.java  BST.java  BSTNode.java  Dictionary.java  Main.java  Queue.java  Stack.java
├─ data/
│  └─ mydictionary.txt    # Sample word list (one term per line)
├─ efficiency.md          # Cleaned & corrected complexity notes
└─ .gitignore
```

## Requirements

- Java 8 or newer (JDK)
- No external dependencies

## Build & Run

From the repository root:

```bash
# Compile to ./out
mkdir -p out
javac -d out src/*.java

# Run (main class: Main)
java -cp out Main
```

If `Main` expects a dictionary file, copy or point it to `data/mydictionary.txt` or your own text file (one word per line).

## Features (from the report)

- AVL‑backed `Dictionary` with three constructors: empty, single seed word, or from a text file.
- `addWord`, `searchWord`, `deleteWord` use balanced BST operations for O(log n) behavior on tree size.
- `findSimilar(word)` scans for words that differ by exactly one letter or by one insertion/deletion, returning a formatted list.
- `exportDictionary(fileName)` writes the dictionary contents in sorted order using in‑order traversal.

See **docs/Report.md** for the full report and screenshots.
