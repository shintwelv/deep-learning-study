# Fully Connected Layer (Dense Layer)

## Overview
- **Roadmap Stage:** Stage 1: Deep Learning Fundamentals
- **Tags:** #FullyConnected #DenseLayer #LinearLayer #DeepLearning

## Technical Deep Dive
A **Fully Connected (FC) Layer** (often called a **Dense Layer** or **Linear Layer** in frameworks like PyTorch) is one of the most fundamental building blocks in a neural network. In an FC layer, **every single neuron (or node) in the input is connected to every single neuron in the output.**

### How It Works (The "Decision Maker")
If Convolutional Layers act as "eyes" that scan for features (like edges or textures), Fully Connected Layers act as the "brain" that weighs all those features together to make a final decision. 

1. **Inputs:** A flat list of numbers representing features extracted from previous layers.
2. **Weights:** Each connection between an input neuron and an output neuron has a "weight." This weight determines how important that specific input is to that specific output.
3. **Biases:** An extra adjustable value added to the output to shift the result up or down, making the network more flexible.
4. **The Math:** The operation is essentially $Y = X \times W + B$, where:
   - $X$ is the input matrix.
   - $W$ is the weight matrix.
   - $B$ is the bias vector.
   - $Y$ is the output matrix.

## SDK Integration & C++ Implementation
In a C++ inference engine, the mathematical operation behind an FC layer is Matrix Multiplication (MatMul), specifically a **GEMM** (General Matrix-to-Matrix Multiplication) operation.

### Mobile Analogy
Think of an FC layer like a massive Swift `reduce` or Kotlin `fold` operation, but running in parallel across thousands of elements. You have an array of inputs, and you are calculating a weighted sum for each possible output category.

### C++ Perspective
In C++ inference backends (like LiteRT/TFLite or ONNX Runtime), you won't see individual "neurons." Instead, the entire layer is represented as a single linear algebra operation.

```cpp
// A simplified conceptual view of an FC Layer using a C-API structure
struct FullyConnectedNode {
    float* input_tensor;      // Shape: [BatchSize, InputFeatures]
    float* weight_tensor;     // Shape: [InputFeatures, OutputFeatures]
    float* bias_tensor;       // Shape: [OutputFeatures]
    float* output_tensor;     // Shape: [BatchSize, OutputFeatures]

    void compute() {
        // 1. Perform Matrix Multiplication (GEMM): output = input * weight
        run_optimized_gemm(input_tensor, weight_tensor, output_tensor);
        
        // 2. Add Biases to the output
        add_bias(output_tensor, bias_tensor);
        
        // 3. (Optional) Apply Activation Function like ReLU
        apply_activation(output_tensor);
    }
};
```

## Performance & Optimization
For On-Device AI, Fully Connected layers are notorious for being **Memory Bound** (as opposed to compute-bound).

1. **High Memory Bandwidth Requirements:** Because every input connects to every output, the weight matrix ($W$) can be enormous. Loading this giant matrix from RAM into the CPU/NPU cache is often the bottleneck, not the actual multiplication.
2. **Quantization is Crucial:** Converting the 32-bit float (FP32) weights to 8-bit integers (INT8) reduces the memory footprint by 75%. This directly translates to faster load times from RAM to cache, drastically reducing inference latency and saving mobile battery life.
3. **Hardware Acceleration:** On mobile, you should never run FC layers on the CPU if an NPU (like Apple Neural Engine or Qualcomm HTP) is available. NPUs have massive internal bandwidth designed specifically for these dense operations. If running on CPU, the SDK relies heavily on BLAS libraries and SIMD (NEON) instructions to process the math in chunks.

## Related Documents
- [[matmul-and-fully-connected]]
- [[tensors-and-memory-layout]]
- [[activation-functions]]

## Related Topics
- #GEMM
- #MemoryBound
- #Quantization
- #NPU
