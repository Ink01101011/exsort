# Algorithms

[← Back to the README](../README.md)

## Complexity

| Algorithm       | Average Time  | Worst Time  | Space    | Stable | In-place |
| --------------- | ------------- | ----------- | -------- | ------ | -------- |
| Bubble Sort     | O(n²)         | O(n²)       | O(1)     | ✅     | ✅       |
| Insertion Sort  | O(n²)         | O(n²)       | O(1)     | ✅     | ✅       |
| Selection Sort  | O(n²)         | O(n²)       | O(1)     | ❌     | ✅       |
| Merge Sort      | O(n log n)    | O(n log n)  | O(n)     | ✅     | ❌       |
| Quick Sort      | O(n log n)    | O(n²)       | O(log n) | ❌     | ✅       |
| Heap Sort       | O(n log n)    | O(n log n)  | O(1)     | ❌     | ✅       |
| Tim Sort        | O(n log n)    | O(n log n)  | O(n)     | ✅     | ✅       |
| Gnome Sort      | O(n²)         | O(n²)       | O(1)     | ✅     | ✅       |
| Shell Sort      | O(n log² n)\* | O(n²)       | O(1)     | ❌     | ✅       |
| Intro Sort      | O(n log n)    | O(n log n)  | O(log n) | ❌     | ✅       |
| Block Sort      | O(n log n)    | O(n log n)  | O(n)     | ✅     | ✅       |
| Counting Sort   | O(n + k)      | O(n + k)    | O(n + k) | ✅     | ❌       |
| Radix Sort      | O(d(n + b))   | O(d(n + b)) | O(n + b) | ✅     | ❌       |
| Bucket Sort     | O(n + k)      | O(n²)       | O(n + k) | ✅     | ❌       |
| Pigeonhole Sort | O(n + k)      | O(n + k)    | O(n + k) | ✅     | ❌       |
| Cycle Sort      | O(n²)         | O(n²)       | O(1)     | ❌     | ✅       |
| Bitonic Sort    | O(n log² n)   | O(n log² n) | O(n)     | ❌     | ✅       |
| Cocktail Sort   | O(n²)         | O(n²)       | O(1)     | ✅     | ✅       |
| Circle Sort     | O(n²)         | O(n²)       | O(log n) | ❌     | ✅       |
| Comb Sort       | O(n²)         | O(n²)       | O(1)     | ❌     | ✅       |

### Meme sorts 🃏

| Algorithm   | Average Time    | Worst Time      | Space    | Stable | In-place | Note                             |
| ----------- | --------------- | --------------- | -------- | ------ | -------- | -------------------------------- |
| Bogo Sort   | O(n · n!)       | unbounded       | O(1)     | ❌     | ✅       | gives up after `maxShuffles`     |
| Stalin Sort | O(n)            | O(n)            | O(n)     | ✅     | ❌       | **lossy**: drops unordered items |
| Sleep Sort  | O(n + max · ms) | O(n + max · ms) | O(n)     | ✅     | ❌       | async, returns a `Promise`       |
| Stooge Sort | O(n^2.71)       | O(n^2.71)       | O(log n) | ❌     | ✅       | correct, just very slow          |

> Counting Sort, Radix Sort, Bucket Sort, and Pigeonhole Sort operate on integer keys. _k_ = key range, _d_ = number of digits, _b_ = radix base.

\* Shell Sort average complexity depends on the chosen gap sequence.

## When to use which algorithm

- **General-purpose**: `timSort` or `introSort` — production-grade performance across most inputs
- **Stable + fast**: `mergeSort`, `timSort`, or `blockSort` — preserves relative order of equal elements
- **In-place + fast**: `quickSort`, `heapSort`, or `introSort` — no extra memory allocation
- **Integer data**: `countingSort`, `radixSort`, `bucketSort`, or `pigeonholeSort` — linear time for bounded integer keys
- **Nearly sorted data**: `insertionSort` or `timSort` — highly efficient on already-ordered arrays
- **Learning/comparison**: `bubbleSort`, `insertionSort`, `selectionSort` — simple to trace and understand
- **Minimum writes**: `cycleSort` — minimises array writes; useful when write cost is expensive
- **Predictable sorting network**: `bitonicSort` — fixed compare/swap structure with support for non-power-of-2 lengths
- **Jokes, demos and teaching**: `bogoSort`, `stalinSort`, `sleepSort`, `stoogeSort` — never in production

## Algorithm notes

- **Block Sort** — block-chunked insertion sorting followed by stable buffered merges.
- **Shell Sort** — not stable; equal elements may change relative order.
- **Bitonic Sort** — pads to the next power of two internally so arbitrary-length arrays still work with the bitonic network.
- **Circle Sort** — recursively compares mirrored pairs in each segment until a no-swap pass.
- **Comb Sort** — uses a shrink factor on comparison gap to remove turtles (small values near the end) before the final gap-1 pass.
- **Counting Sort** — optimal for small, dense integer ranges. Avoid sparse ranges > 1,000,000.
- **Radix Sort** — efficient for integer data with bounded digit length; supports negative integers.
- **Bucket Sort** — range-based integer buckets with per-bucket insertion sort; best for well-distributed data.
- **Bitonic Sort (performance)** — padding to the next power of two means a length just above 2^k does nearly twice the work, and it is typically 3–4× slower than other O(n log n) sorts.
- **Bucket Sort (clustered keys)** — keys clustered in a narrow part of a wide range (e.g. many small keys plus one large outlier) land in one bucket and fall back to insertion sort.
- **Pigeonhole Sort** — best for dense integer key ranges; memory usage scales with key range size.
- **Bogo Sort** 🃏 — shuffles until sorted; throws a `RangeError` after `maxShuffles` (default 1,000,000) so it cannot hang forever.
- **Stalin Sort** 🃏 — single pass that drops every element smaller than the last kept one; the output is sorted but usually shorter.
- **Sleep Sort** 🃏 — one timer per element, delayed by its key; keys must be finite and non-negative. Close keys can come out of order because of timer resolution; raise `msPerUnit` to spread them.
- **Stooge Sort** 🃏 — recursively sorts the first 2/3, last 2/3, then first 2/3 again.

## Tips

- For stable ordering of equal keys, use a stable algorithm: bubbleSort, insertionSort, mergeSort, timSort, gnomeSort, blockSort, countingSort, radixSort, bucketSort, or pigeonholeSort.
- For objects, pass an explicit comparator or use `compareBy` for domain-specific ordering.
- The default comparator on arrays/objects is a **deterministic fallback, not a fast path**: it compares a structural serialization of each value (cached once per element for the duration of a sort). An explicit comparator such as `compareBy((p) => p.id)` is much faster. Strings and numbers take a direct fast path.
