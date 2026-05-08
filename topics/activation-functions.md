# Activation Functions

## Overview
- **Roadmap Stage:** Stage 1: Deep Learning Fundamentals
- **Tags:** #ActivationFunctions #ReLU #NonLinearity #Operators

## What is an Activation Function? (The "Light Switch" Analogy)
In a neural network, information flows through layers. An **Activation Function** is like a **Light Switch** or a **Bouncer** at the end of each layer.

1.  **The Input:** The previous layer sends a bunch of calculated numbers (signals).
2.  **The Decision:** The activation function looks at each number and decides: "Is this signal strong enough to pass to the next layer?"
3.  **The Output:** If the signal is weak (e.g., a negative number), the switch stays "OFF" (outputs 0). If the signal is strong, the switch turns "ON" and passes the information along.

Without these "switches," a neural network would just be doing simple multiplication over and over again. These functions allow the network to learn complex, non-linear patterns (like the curve of a face).

## Technical Deep Dive
The most common activation functions you will see in mobile SDKs are:

### 1. ReLU (Rectified Linear Unit)
The most popular "switch." Its rule is very simple:
- If the number is negative, make it `0`.
- If the number is positive, leave it alone.
- **Math:** `f(x) = max(0, x)`

### 2. Sigmoid / Tanh
These squash any number into a small range (like `0 to 1` or `-1 to 1`). They are often used at the very end of a model to give a probability (e.g., "95% sure this is a cat").

## SDK Integration & C++ Implementation
For an SDK developer, an activation function is an **Element-wise Operation**. This means you apply the same math to every single number in a Tensor, one by one.

**Parallel to Mobile:** Think of this like calling `.map { max(0, it) }` on a List in Kotlin or Swift.

```cpp
// Simple C++ Implementation of ReLU
void apply_relu(float* tensor_data, int size) {
    for (int i = 0; i < size; ++i) {
        // The "Switch" logic
        if (tensor_data[i] < 0) {
            tensor_data[i] = 0;
        }
    }
}
```

## Performance & Optimization
Because activation functions touch every single number in a tensor, they can be a bottleneck if not optimized.

- **Operator Fusion:** This is the most important optimization for you. Instead of running a `Convolution` and then a `ReLU` separately (which requires two memory passes), modern engines combine them into one loop. This is called **Fusing**.
- **Vectorization (SIMD):** Instead of checking one number at a time, the CPU can check 4, 8, or 16 numbers simultaneously using special instructions.
- **Branching:** In the C++ code above, the `if` statement can be slow for a CPU. Highly optimized engines use "branchless" math to do the same thing without the `if` check.

## Related Documents
- [[what-is-deep-learning]]
- [[computation-graphs-and-ops]]
- [[convolution-basics]]

## Related Topics
- #ReLU
- #OperatorFusion
- #NonLinearity
- #InferenceOptimization
