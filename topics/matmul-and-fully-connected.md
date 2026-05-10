# Matrix Multiplication (MatMul) & Fully Connected Layers

## Overview
- **Roadmap Stage:** Stage 1: Deep Learning Fundamentals
- **Tags:** #MatMul #LinearLayer #FullyConnected #GEMM #Optimization

## Technical Deep Dive
If Convolution is a "flashlight" scanning for patterns, **Matrix Multiplication (MatMul)** is a **"Weighting Scale."** It is used in **Fully Connected (FC)** layers (also called **Linear Layers**) to take all the features we've found and weigh them to make a final decision.

### 1. The Dot Product
At its heart, MatMul is just a series of **Dot Products**.
- Imagine you have 3 inputs (e.g., "Is it red?", "Is it round?", "Is it small?").
- You have 3 weights (importance levels) for the category "Apple."
- You multiply them and sum them up. If the total is high, the AI "decides" it's an apple.

### 2. Matrix x Matrix
In deep learning, we don't just do one calculation. We do thousands at once by stacking inputs and weights into matrices.
- **Input Matrix (A):** The data flowing through the network.
- **Weight Matrix (B):** The "knowledge" the AI learned during training.
- **Output Matrix (C):** The result of the weighing process.

**The Shape Rule:** To multiply two matrices, the "inside" numbers must match:
`(Batch x K) * (K x Output_Features) = (Batch x Output_Features)`

## SDK Integration & C++ Implementation
In a C++ inference engine, the Fully Connected layer is implemented as a **GEMM** (General Matrix-to-Matrix Multiplication) operation.

### Why naive C++ is slow:
If you write MatMul with three nested `for` loops, it will be incredibly slow on a mobile device because the CPU has to keep jumping around in memory to find the next number.

```cpp
// Naive (Slow) MatMul
for (int i = 0; i < M; ++i) {
    for (int j = 0; j < N; ++j) {
        float sum = 0;
        for (int k = 0; k < K; ++k) {
            // A is accessed row-by-row (fast)
            // B is accessed column-by-column (slow! cache misses)
            sum += A[i * K + k] * B[k * N + j];
        }
        C[i * N + j] = sum;
    }
}
```

**Mobile SDK Reality:** You will rarely write this loop. Instead, your SDK will call a **BLAS** (Basic Linear Algebra Subprograms) library like:
- **Apple:** Accelerate Framework (`vDSP` or `BNNS`).
- **Android/ARM:** ARM Compute Library or OpenBLAS.
- **Qualcomm:** QNN HTP Kernels.

## Performance & Optimization
For On-Device AI, MatMul optimization is all about **Cache Locality** and **Parallelism**:

1.  **Tiling (Blocking):** Breaking the giant matrix into tiny "tiles" that fit perfectly into the CPU's L1/L2 cache. This prevents the "memory jumping" mentioned above.
2.  **SIMD (Single Instruction, Multiple Data):** Using NEON instructions on ARM (Android/iOS) to multiply 4 pairs of floats in a single clock cycle.
3.  **Weight Transposition:** Sometimes the SDK will "flip" (transpose) the Weight Matrix in memory before inference starts, so that the CPU can read it linearly (row-major) instead of jumping across columns.
4.  **Quantization:** Converting 32-bit floats to 8-bit integers (INT8) makes MatMul roughly 4x faster and uses 4x less memory.

## Related Documents
- [[tensors-and-memory-layout]]
- [[computation-graphs-and-ops]]
- [[convolution-basics]]

## Related Topics
- #GEMM
- #BLAS
- #LinearAlgebra
- #CacheOptimization
