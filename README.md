<p align="center">
  <img src="https://raw.githubusercontent.com/Ink01101011/exsorted/main/assets/logo-wordmark.svg" alt="exsorted logo" width="420" />
</p>

# exsorted

**Pick the sort that fits your data (stable, in place, or built for integer keys) and import only that one.**

exsorted is a zero-dependency TypeScript sorting library with 20 algorithms plus 4 meme sorts. Every comparison sort accepts the same `(arr, compareFn?)` arguments, so changing algorithm is a one-word change. It ships as ESM and CommonJS, with a subpath per algorithm.

[![npm version](https://img.shields.io/npm/v/exsorted.svg)](https://www.npmjs.com/package/exsorted)
[![npm downloads](https://img.shields.io/npm/dm/exsorted.svg)](https://www.npmjs.com/package/exsorted)
[![CI](https://github.com/Ink01101011/exsorted/actions/workflows/ci.yml/badge.svg)](https://github.com/Ink01101011/exsorted/actions/workflows/ci.yml)
[![Bundle size](https://img.shields.io/bundlephobia/minzip/exsorted)](https://bundlephobia.com/package/exsorted)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Quick start](#quick-start) · [Pick a sort](#pick-a-sort) · [Algorithms](#algorithms) · [API and imports](docs/api.md) · [Changelog](CHANGE.md) · [Contributing](#contributing)

## See it work

```typescript
import { timSort, compareBy } from 'exsorted';

timSort([5, 3, 8, 1, 2]); // [1, 2, 3, 5, 8]

const people = [
  { name: 'Alice', age: 30 },
  { name: 'Bob', age: 25 },
  { name: 'Charlie', age: 35 },
];

timSort(
  people,
  compareBy((p) => p.age),
).map((p) => p.name); // ['Bob', 'Alice', 'Charlie']
```

## Quick start

```bash
npm install exsorted
```

```typescript
import { quickSort } from 'exsorted';

quickSort([5, 3, 8, 1, 2], (a, b) => b - a); // [8, 5, 3, 2, 1]
```

<details>
<summary>Import one algorithm only</summary>

Each algorithm has its own subpath, so a bundle carries only the one you import.

```typescript
import { heapSort } from 'exsorted/heap';

heapSort([5, 3, 8, 1, 2]); // [1, 2, 3, 5, 8]
```

The full list of subpaths is in [API and imports](docs/api.md#import-paths).

</details>

<details>
<summary>CommonJS</summary>

```javascript
const { quickSort } = require('exsorted');
const { heapSort } = require('exsorted/heap');
```

</details>

<details>
<summary>Keep the original array</summary>

Most algorithms sort **in place** and return the same array. Pass a copy to keep the original:

```typescript
const sorted = timSort([...original]);
```

`mergeSort`, `countingSort`, `radixSort`, `bucketSort`, `pigeonholeSort`, `stalinSort` and `sleepSort` return a **new array** instead.

</details>

## Pick a sort

<p align="center">
  <img src="https://raw.githubusercontent.com/Ink01101011/exsorted/main/docs/img/which-sort.png" alt="Map from your array to the algorithms that fit it. General purpose: Tim Sort, Intro Sort. Stable order: Merge Sort, Tim Sort, Block Sort. In place: Quick Sort, Heap Sort, Intro Sort. Integer keys: Counting Sort, Radix Sort, Bucket Sort, Pigeonhole Sort. Nearly sorted: Insertion Sort, Tim Sort. Just for fun: Bogo Sort, Stalin Sort, Sleep Sort, Stooge Sort." width="100%" />
</p>

| Your data needs                            | Use                                                         |
| ------------------------------------------ | ----------------------------------------------------------- |
| A safe default for most inputs             | `timSort`, `introSort`                                      |
| Equal items to keep their order            | `mergeSort`, `timSort`, `blockSort`                         |
| No second array                            | `quickSort`, `heapSort`, `introSort`                        |
| Sorting by integer keys                    | `countingSort`, `radixSort`, `bucketSort`, `pigeonholeSort` |
| Sorting data that is already nearly sorted | `insertionSort`, `timSort`                                  |
| A joke, a demo or a lesson                 | `bogoSort`, `stalinSort`, `sleepSort`, `stoogeSort`         |

More cases (fewest writes, sorting networks, learning) are in [When to use which algorithm](docs/algorithms.md#when-to-use-which-algorithm).

## Without / With

| Without                                                                                                | With exsorted                                                       |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------- |
| You need a stable merge sort, an in-place heap sort or a radix sort, so you write and test it yourself | One import. Every algorithm is typed and covered by the test suite. |
| Sorting objects means writing `(a, b) => a.age - b.age` again each time                                | `compareBy((p) => p.age)`, typed from your own object               |
| You want one algorithm, not a whole library in your bundle                                             | A subpath per algorithm, such as `exsorted/quick`                   |

## What you get

- **20 sorting algorithms** across four groups: base, standard, non-comparison and parallel
- **4 meme sorts 🃏** (bogo, stalin, sleep, stooge) for fun and teaching
- **Full TypeScript types**: generics with `CompareFn`, `KeySelector` and `SortedArray`
- **Custom ordering**: a comparator for any data shape, or a key selector for integer-key sorts
- **Zero runtime dependencies**, ESM and CommonJS, tree-shakeable

## Algorithms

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

> Counting Sort, Radix Sort, Bucket Sort, and Pigeonhole Sort operate on integer keys. _k_ = key range, _d_ = number of digits, _b_ = radix base.

\* Shell Sort average complexity depends on the chosen gap sequence.

<details>
<summary>Meme sorts 🃏</summary>

| Algorithm   | Average Time    | Worst Time      | Space    | Stable | In-place | Note                             |
| ----------- | --------------- | --------------- | -------- | ------ | -------- | -------------------------------- |
| Bogo Sort   | O(n · n!)       | unbounded       | O(1)     | ❌     | ✅       | gives up after `maxShuffles`     |
| Stalin Sort | O(n)            | O(n)            | O(n)     | ✅     | ❌       | **lossy**: drops unordered items |
| Sleep Sort  | O(n + max · ms) | O(n + max · ms) | O(n)     | ✅     | ❌       | async, returns a `Promise`       |
| Stooge Sort | O(n^2.71)       | O(n^2.71)       | O(log n) | ❌     | ✅       | correct, just very slow          |

```typescript
stalinSort([1, 2, 5, 3, 4, 7, 6]); // [1, 2, 5, 7] — 3, 4 and 6 were sent to the gulag
```

</details>

Per-algorithm notes and tips are in [Algorithms](docs/algorithms.md).

## What this is / is not

- **It is** a set of classic sorting algorithms to use when you need to choose the algorithm: for its stability, its memory use, its behaviour on integer keys, or to learn how it works.
- **It is not** a claim to beat `Array.prototype.sort`. The repository publishes no benchmark results; run `pnpm run benchmark` to measure on your own machine.
- **Meme sorts are not for production.** `stalinSort` drops items, `sleepSort` is asynchronous and timer-based, and `bogoSort` gives up after `maxShuffles`.

## Under the hood

- The default comparator handles strings and numbers directly. For arrays and objects it is a deterministic fallback, not a fast path, so pass an explicit comparator or `compareBy`. Details are in [Tips](docs/algorithms.md#tips).
- **Runtime**: Node.js (see the CI badge for tested versions). **Language**: TypeScript and JavaScript. **Modules**: ESM and CommonJS via package exports.

## Docs

| Page                             | What is in it                                                        |
| -------------------------------- | -------------------------------------------------------------------- |
| [API and imports](docs/api.md)   | Examples, every import path, function signatures, mutation behaviour |
| [Algorithms](docs/algorithms.md) | Complexity tables, when to use which, per-algorithm notes, tips      |
| [CHANGE.md](CHANGE.md)           | Changelog                                                            |
| [DEVELOP.md](DEVELOP.md)         | Build, test, lint and format commands                                |
| [SKILL.md](SKILL.md)             | Step-by-step guide for adding a new algorithm                        |

## Contributing

Bug reports and pull requests are welcome at [github.com/Ink01101011/exsorted/issues](https://github.com/Ink01101011/exsorted/issues). Start with [DEVELOP.md](DEVELOP.md) and [SKILL.md](SKILL.md).

## License

[MIT](LICENSE)
