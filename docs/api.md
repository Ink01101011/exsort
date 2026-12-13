# API and imports

[← Back to the README](../README.md)

## Examples

### Sort with a custom comparator

```typescript
import { quickSort, insertionSort } from 'exsorted';

// Descending order
quickSort([5, 3, 8, 1, 2], (a, b) => b - a); // [8, 5, 3, 2, 1]

// Strings
insertionSort(['banana', 'apple', 'cherry']); // ['apple', 'banana', 'cherry']
```

### Sort objects

```typescript
import { heapSort, quickSort, compareBy } from 'exsorted';

interface Person {
  name: string;
  age: number;
}

const people: Person[] = [
  { name: 'Alice', age: 30 },
  { name: 'Bob', age: 25 },
  { name: 'Charlie', age: 35 },
];

// Manual comparator
heapSort(people, (a, b) => a.age - b.age);

// compareBy helper — less boilerplate for object sorting
quickSort(
  people,
  compareBy((p) => p.age),
);
```

### Non-comparison sorts (integer keys)

```typescript
import { countingSort, radixSort } from 'exsorted';

// Sort integers
countingSort([5, 3, 8, 1, 2]); // [1, 2, 3, 5, 8]

// Radix Sort supports negative integers
radixSort([3, -1, 3, 0, -1, 2]); // [-1, -1, 0, 2, 3, 3]

// Sort objects by integer key
const users = [
  { name: 'Alice', score: 23 },
  { name: 'Bob', score: 18 },
  { name: 'Charlie', score: 45 },
];
countingSort(users, (u) => u.score);
// [{ name: 'Bob', score: 18 }, { name: 'Alice', score: 23 }, { name: 'Charlie', score: 45 }]

const items = [
  { id: 'a', score: -2 },
  { id: 'b', score: 4 },
  { id: 'c', score: -1 },
];
radixSort(items, (item) => item.score);
// [{ id: 'a', score: -2 }, { id: 'c', score: -1 }, { id: 'b', score: 4 }]
```

### introSort threshold

```typescript
import { introSort } from 'exsorted';

introSort([5, 3, 8, 1, 2], 24); // threshold only
introSort([5, 3, 8, 1, 2], (a, b) => a - b, 24); // comparator + threshold
```

`threshold` controls when introSort switches to insertion sort. Must be `>= 2`; recommended range: 8–32; default: 16.

## Import paths

### Root import (recommended)

```typescript
import { quickSort, timSort, compareBy } from 'exsorted';
```

### Grouped subpath imports

```typescript
import { bubbleSort, mergeSort } from 'exsorted/base';
import { timSort, gnomeSort, shellSort, introSort, blockSort } from 'exsorted/standard';
import { countingSort, radixSort, bucketSort, pigeonholeSort } from 'exsorted/non-compare';
import { cycleSort, bitonicSort, cocktailShakerSort, combSort, circleSort } from 'exsorted/parallel';
import { bogoSort, stalinSort, sleepSort, stoogeSort } from 'exsorted/meme';
import { compareBy, defaultCompareFn } from 'exsorted/helper';
import type { CompareFn, SortedArray } from 'exsorted/types';
```

### Per-algorithm imports (smallest bundle)

```typescript
import { bubbleSort } from 'exsorted/bubble';
import { gnomeSort } from 'exsorted/gnome';
import { countingSort } from 'exsorted/counting';
import { radixSort } from 'exsorted/radix';
import { cycleSort } from 'exsorted/cycle';
import { bitonicSort } from 'exsorted/bitonic';
import { cocktailShakerSort } from 'exsorted/cocktail';
import { circleSort } from 'exsorted/circle';
import { combSort } from 'exsorted/comb';
import { stoogeSort } from 'exsorted/stooge';
// ...and so on for each algorithm
```

**Available subpaths:**

- `exsorted/base`: bubbleSort, insertionSort, selectionSort, mergeSort, quickSort, heapSort
- `exsorted/standard`: timSort, gnomeSort, shellSort, introSort, blockSort
- `exsorted/non-compare`: countingSort, radixSort, bucketSort, pigeonholeSort
- `exsorted/parallel`: cycleSort, bitonicSort, cocktailShakerSort, circleSort, combSort
- `exsorted/meme`: bogoSort, stalinSort, sleepSort, stoogeSort
- `exsorted/helper`: compareBy, defaultCompareFn
- `exsorted/types`: CompareFn, KeySelector, SortedArray, SelectorFn
- `exsorted/<name>`: Single algorithm subpaths: bubble, insertion, selection, merge, quick, heap, tim, gnome, shell, intro, block, counting, radix, bucket, pigeonhole, cycle, bitonic, cocktail, circle, comb, bogo, stalin, sleep, stooge

## API reference

### Comparator-based algorithms

Every comparison-based function shares the same signature:

```typescript
function algorithmName<T>(arr: T[], compareFn?: (a: T, b: T) => number): T[];
```

- `arr` — the array to sort
- `compareFn` _(optional)_ — same contract as `Array.prototype.sort`:
  - negative → `a` comes before `b`
  - positive → `a` comes after `b`
  - `0` → order does not matter

#### Base algorithms

```typescript
bubbleSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
insertionSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
selectionSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
mergeSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]   // returns new array
quickSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
heapSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
```

#### Standard algorithms

```typescript
timSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
gnomeSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
shellSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
blockSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]

// introSort overloads
introSort<T>(arr: T[]): T[]
introSort<T>(arr: T[], threshold: number): T[]
introSort<T>(arr: T[], compareFn: CompareFn<T>): T[]
introSort<T>(arr: T[], compareFn: CompareFn<T>, threshold: number): T[]
```

#### Parallel algorithms

```typescript
cycleSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
bitonicSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
cocktailShakerSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
circleSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
combSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]
```

#### Meme sorts 🃏

```typescript
bogoSort<T>(arr: T[], compareFn?: CompareFn<T>, options?: { maxShuffles?: number; random?: () => number }): T[]
stalinSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]   // returns new, possibly shorter array
stoogeSort<T>(arr: T[], compareFn?: CompareFn<T>): T[]

sleepSort<T extends number>(arr: T[], keySelector?: undefined, options?: { msPerUnit?: number }): Promise<T[]>
sleepSort<T>(arr: T[], keySelector: (item: T) => number, options?: { msPerUnit?: number }): Promise<T[]>
```

```typescript
stalinSort([1, 2, 5, 3, 4, 7, 6]); // [1, 2, 5, 7] — 3, 4 and 6 were sent to the gulag
await sleepSort([3, 1, 2]); // [1, 2, 3] after ~3 ms
```

### Non-comparison algorithms

These operate on integer keys and always return a new array:

```typescript
countingSort<T extends number>(arr: T[]): T[]
countingSort<T>(arr: T[], keySelector: (item: T) => number): T[]

radixSort<T extends number>(arr: T[]): T[]
radixSort<T>(arr: T[], keySelector: (item: T) => number): T[]

bucketSort<T extends number>(arr: T[]): T[]
bucketSort<T>(arr: T[], keySelector: (item: T) => number): T[]

pigeonholeSort<T extends number>(arr: T[]): T[]
pigeonholeSort<T>(arr: T[], keySelector: (item: T) => number): T[]
```

The `keySelector` must return a safe integer. Non-integer keys throw a `TypeError`.

### Helper APIs

```typescript
compareBy<T>(selector: (item: T) => unknown, compareFn?: CompareFn): CompareFn<T>
defaultCompareFn(a: unknown, b: unknown): number
```

`compareBy` builds a typed object comparator with less boilerplate than a manual `(a, b) => a.field - b.field`.

### Mutation behavior

- In-place: all algorithms except mergeSort, countingSort, radixSort, bucketSort, pigeonholeSort, stalinSort, and sleepSort
- New array: mergeSort, countingSort, radixSort, bucketSort, pigeonholeSort, stalinSort, sleepSort (via `Promise`)

To preserve the original array with an in-place algorithm: `algorithm([...arr])`.
