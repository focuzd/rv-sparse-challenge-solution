# rv-sparse Coding Challenge Solution (v1)

Solution for the [rv-sparse LFX Mentorship](https://riscv.org/job/rv-sparse-open-source-risc-v-vector-accelerated-sparse-linear-algebra-library-risc-v-mentorship/) coding challenge.

This is v1 — a clean, correct implementation. Not optimized yet.

## How to Run

```bash
gcc -lm -o run challenge.c
./run
```

## Solution

The function does two things: convert the dense matrix to CSR format, then use the CSR data to compute y = A * x.

### 1. Dense to CSR Conversion

I traverse the entire matrix row by row. For each non-zero entry, I store its value and column index in the respective buffers and increment the nnz counter. After finishing each row, I update `row_ptrs[i+1]` to the current nnz count, this marks where the next row starts in the values/col_indices arrays.

### 2. SpMV (Sparse Matrix-Vector Multiply)

In CSR, the non-zero elements belonging to row `i` are present at the half-open range `[row_ptrs[i], row_ptrs[i+1])`. So for each row, I iterate through its non-zero elements, multiply each value with the corresponding element from x using the column index, and sum them up to get `y[i]`.

## Complexity

| Operation | Time |
|-----------|------|
| Dense → CSR conversion | O(rows × cols) |
| SpMV | O(nnz) |

## Test Results

All 100 test cases passed with zero error across random matrices of varying sizes (5–45 rows/cols) and densities (5–40%). Full output is in `run.txt`.

```
All tests passed! (100/100 iterations passed)
```