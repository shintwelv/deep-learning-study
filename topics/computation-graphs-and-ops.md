# Computation Graphs and Basic Operations

## Overview
- **Roadmap Stage:** Stage 1: Deep Learning Fundamentals
- **Tags:** #ComputationGraph #Operators #Inference #Netron

## Technical Deep Dive
If "What is Deep Learning" is the theory and "Tensors" are the data, then the **Computation Graph** is the **Source Code** of a neural network.

### 1. The Model as a Graph
A Deep Learning model is not a linear script; it is a **Directed Acyclic Graph (DAG)**.
- **Nodes:** Represent **Operations** (also called Operators or Kernels). Examples: `Add`, `Multiply`, `Convolution`, `ReLU`.
- **Edges:** Represent **Tensors** flowing between operations.

When you perform "Inference," the engine starts at the Input nodes and "executes" the graph node-by-node until it reaches the Output nodes.

### 2. Common Operations for SDK Developers
You don't need to know the complex calculus, but you must recognize these "Lego bricks":
- **MatMul (Matrix Multiplication):** The "Workhorse." Most layers (like Fully Connected) are just large multiplications.
- **Conv (Convolution):** The standard for Image processing. It "slides" a filter over an image to find patterns.
- **Activation Functions (ReLU, Sigmoid):** The "Decision Makers." They decide if a signal should pass through. ReLU is the most common (`output = max(0, input)`).

## SDK Integration & C++ Implementation
In C++ SDKs, the inference engine (LiteRT, ONNX Runtime) acts as a **Graph Executor**.

1. **Parsing:** The engine reads the model file and builds an in-memory map of the graph.
2. **Scheduling:** The engine decides the order in which to run operations (Topological Sort).
3. **Kernel Execution:** For each node (e.g., a Convolution), the engine calls a "Kernel"—a highly optimized C++ function or assembly code—to do the actual math.

> **Tool Tip:** Use **Netron** (netron.app) to visualize these graphs. It's like a "Debugger" for model structures.

## Performance & Optimization
- **Operator Fusion:** A key optimization where the engine combines two operations (e.g., `Conv` + `ReLU`) into a single C++ function to save memory trips.
- **Graph Pruning:** Removing parts of the graph that aren't needed for the final output.
- **Parallelism:** Running independent branches of the graph at the same time on multiple CPU cores.

## Related Documents
- [[what-is-deep-learning]]
- [[tensors-and-memory-layout]]
- [[matmul-and-fully-connected]]

## Related Topics
- #Operators
- #GraphOptimization
- #Netron
- #InferenceEngine
