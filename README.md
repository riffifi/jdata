# jdata 0.1.0

## Install from GitHub

From a Ject 1.0 application directory:

```sh
ject add jdata --git https://github.com/riffifi/jdata --branch main
ject install --locked
```

Source-only helpers for small Ject 1.0 training datasets. No Cargo required.

```sh
ject add jdata --path /path/to/jdata
```

## Splits and batches

```ject
import "jdata" as data

let samples = [[0.1, 0.2], [0.2, 0.4], [0.8, 0.9], [0.9, 0.8]]
let labels = [0, 0, 1, 1]
let parts = data.stratified_indices(labels, 0.5, 42)

let train_samples = data.take(samples, parts.train)
let train_labels = data.take(labels, parts.train)
let test_samples = data.take(samples, parts.test)
let test_labels = data.take(labels, parts.test)
print train_samples, train_labels
print test_samples, test_labels
```

- `permutation(count, seed=1)` returns reproducibly shuffled indices.
- `train_test_indices(count, test_count, seed=1)` gives two disjoint partitions with exactly the requested test size.
- `stratified_indices(labels, test_fraction=0.2, seed=1)` gives each class with at least two rows a train and test sample. Singletons stay in train, so the realized test size is approximate and can be zero.
- `batches(indices, batch_size, drop_last=false)` groups indices without changing their order. Call `permutation` at each epoch if you need a new reproducible order.
- `take(array, indices)` selects elements by index. Features and labels remain aligned when selected with the same indices. Returned row objects are not deep-copied.

The seed is a reproducibility setting, not a cryptographic seed. For repeated subjects, near duplicates, or time series, separate data by group or chronology yourself rather than randomly splitting rows.

## Character-level language-model data

```ject
let vocab = data.char_vocab("hello world")
let ids = data.encode_chars(vocab, "hello")
let windows = data.lm_windows(ids, 3)
print windows.inputs
print windows.targets
```

`char_vocab` assigns Unicode code-point IDs in first-seen order and reserves ID 0
for unknown symbols. Fit it on training text only. `decode_chars` displays
unknown IDs as U+FFFD by default. This is not a subword tokenizer or an adapter
for pretrained vocabularies. `lm_windows(ids, context, stride=1)` makes input
and next-token target arrays, dropping any incomplete window. Split corpora
**before** making windows to avoid overlapping train and evaluation examples.
These helpers materialize at most one million indices or window cells per array;
they are not streaming dataset loaders.

Run `ject check` and `ject test` from this folder.
