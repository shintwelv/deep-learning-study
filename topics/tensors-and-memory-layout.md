# Tensors and Memory Layout

## Overview
- **Roadmap Stage:** Stage 1: Deep Learning Fundamentals
- **Tags:** #Tensors #MemoryLayout #Cpp #Optimization

## What is a Tensor? (A Beginner's Guide)
If you are new to deep learning, the word "Tensor" might sound intimidating, but you likely already know what they are.

### 1. The "Container" Analogy
Think of a tensor as a structured **container for numbers**. The "Rank" of a tensor tells you how many directions (dimensions) you need to travel to find a specific number.

*   **Rank 0 (Scalar):** A single number. Like a single price tag. (e.g., `5.0`)
*   **Rank 1 (Vector):** A list of numbers. Like a shopping list. You only need one index to find a value. (e.g., `[1.2, 0.5, 3.3]`)
*   **Rank 2 (Matrix):** A table or spreadsheet of numbers. You need a row and a column (two indices) to find a value.
*   **Rank 3 (3D Tensor):** A stack of spreadsheets. Think of a book where each page is a table of numbers. You need (page, row, column) to find a value.
*   **Rank 4+:** This is where it gets hard to visualize, but the logic stays the same. For example, a video is often a Rank 4 tensor: `[Time, Height, Width, Color]`.

### 2. Why use Tensors instead of Arrays?
In software engineering, we use arrays. In Deep Learning, we call them Tensors because:
1.  **Uniformity:** Every element in a tensor must be the same data type (usually `float32` or `int8`).
2.  **Mathematical Power:** Tensors are designed to be operated on all at once. Instead of writing a `for-loop` to add two lists, AI engines use hardware (like GPUs) to add millions of numbers in a tensor simultaneously.

## Technical Deep Dive
In the context of on-device AI, a **Tensor** is a multi-dimensional array that serves as the fundamental data structure for all computations. While mathematically they represent mappings, in engineering, they are contiguous or non-contiguous blocks of memory.

Key concepts include:
- **Rank:** The number of dimensions (e.g., Scalar = 0, Vector = 1, Matrix = 2).
- **Shape:** The size of each dimension (e.g., `[1, 224, 224, 3]` for an NHWC image).
- **Stride:** The number of elements to skip in memory to move to the next element in a specific dimension.

## SDK Integration & C++ Implementation
In a C++ inference engine (like LiteRT or ONNX Runtime), tensors are often managed as raw pointers with metadata. Understanding the memory layout is critical when bridging from Mobile (Kotlin/Swift) to C++.

### Row-Major vs. Column-Major
Most C++ runtimes use **Row-Major** layout (C-style), where the last dimension changes fastest.

```cpp
// Example: Accessing a 3D Tensor [H, W, C] in flat memory
// flat_index = h * (W * C) + w * (C) + c;

float* data = tensor.data<float>();
int H = 224, W = 224, C = 3;

for (int h = 0; h < H; ++h) {
    for (int w = 0; w < W; ++w) {
        for (int c = 0; c < C; ++c) {
            float value = data[h * W * C + w * C + c];
            // Process value...
        }
    }
}
```

## Performance & Optimization
On-device performance is heavily gated by memory bandwidth.
- **Memory Alignment:** Ensure tensor buffers are aligned (e.g., 16, 32, or 64 bytes) to enable SIMD instructions (NEON/AVX).
- **NHWC vs. NCHW:** 
    - **NHWC (Channels-Last):** Generally preferred for mobile CPUs and some NPUs as it provides better data locality for pointwise operations.
    - **NCHW (Channels-First):** Often preferred by older GPU kernels.
- **Zero-Copy:** When bridging from Android (HardwareBuffer) or iOS (CVPixelBuffer), aim for zero-copy memory mapping to avoid expensive `memcpy` between the SDK wrapper and the inference engine.

## Related Documents
- [[AGENTS]]
- [[model-formats-and-interop]]

## Related Topics
- #SIMD
- #ZeroCopy
- #LiteRT
- #MemoryManagement
