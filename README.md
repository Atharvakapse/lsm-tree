# LSM-Tree (Log-Structured Merge-Tree) in C++

A C++11 implementation of a Log-Structured Merge-Tree (LSM-Tree) key-value store supporting high-throughput writes, point lookups, range queries, tombstone deletions, Bloom filters, and multi-level disk compaction.

## Features

- **In-Memory Component (`C_0`):** Uses a SkipList (`skipList.hpp`) for fast ordered inserts, lookups, and range scans.
- **Bloom Filters:** Per-run Bloom filters (`bloom.hpp`) backed by MurmurHash (`MurmurHash.h` / `MurmurHash.cpp`) to skip unnecessary disk/run lookups.
- **On-Disk Levels & Runs:** Memory-mapped sorted disk runs (`diskRun.hpp`, `diskLevel.hpp`) with fence pointers for efficient binary search.
- **Background Compaction:** Asynchronous merging of runs across levels using `std::thread` and `std::mutex`.
- **Operations:** Put (insert/update), Get (lookup), Range query, Delete (via tombstones), Bulk binary load, and Stats reporting.
- **Interactive DSL & Batch Mode:** Run commands interactively or pass workload files via CLI.

## Project Structure

```text
├── CMakeLists.txt
├── benchmarks/
│   └── LSM_Testing.xlsx
└── src/
    ├── main.cpp           # Entry point, DSL interpreter, and benchmark tests
    ├── lsm.hpp            # Core LSM-Tree implementation
    ├── skipList.hpp       # In-memory SkipList run
    ├── run.hpp            # Abstract Run interface and KVPair definition
    ├── bloom.hpp          # Bloom filter implementation
    ├── diskLevel.hpp      # Multi-run disk level management
    ├── diskRun.hpp        # Memory-mapped on-disk sorted run
    ├── hashMap.hpp        # Hash table used for deduplication in range queries
    ├── MurmurHash.h/cpp   # MurmurHash implementation
    └── Makefile
```

## Build & Run

### Option 1: Using Make (Linux / WSL / MinGW)
```bash
cd src
make
```

### Option 2: Using CMake
```bash
mkdir build && cd build
cmake ..
cmake --build .
```

### Running the Program
- **Interactive mode** (pass any single argument):
  ```bash
  ./main.out interactive
  ```
- **Workload file mode** (pass one or more command files):
  ```bash
  ./main.out workload1.txt workload2.txt
  ```

### DSL Commands
| Command | Example | Description |
| :--- | :--- | :--- |
| `p <key> <value>` | `p 10 42` | Insert or update a key-value pair |
| `g <key>` | `g 10` | Lookup a key |
| `r <k1> <k2>` | `r 1 100` | Range query for keys between `k1` and `k2` |
| `d <key>` | `d 10` | Delete a key (inserts a tombstone) |
| `l <file>` | `l data.bin` | Load key-value pairs from a binary file |
| `s` | `s` | Print LSM-Tree statistics |

## Benchmarks
Performance testing and experimental results are documented in `benchmarks/LSM_Testing.xlsx`.
