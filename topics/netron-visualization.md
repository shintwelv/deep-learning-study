# Netron Visualization

## Overview
- **Roadmap Stage:** Stage 1: Deep Learning Fundamentals
- **Tags:** #Netron #Visualization #Debugging #SDK

## What is Netron? (The "X-ray" for AI)
As an SDK developer, you will often receive a model file (like `.tflite` or `.onnx`) from an AI researcher. You can't "read" these files like code. **Netron** is the tool that lets you see inside them.

Think of Netron as the **Inspector/Debugger** for AI models. It turns a binary file into a visual map of the Computation Graph.

## Why SDK Developers Need Netron
Before you write a single line of C++, you need to answer these questions:
1.  **Inputs:** What is the name and shape of the input? (e.g., Is it `[1, 224, 224, 3]`?)
2.  **Outputs:** Where does the result come out, and what format is it?
3.  **Operators:** Does this model use any weird operators that my C++ engine doesn't support?
4.  **Weights:** Are the weights 32-bit floats or 8-bit integers (Quantized)?

## How to use it
1.  Go to **[netron.app](https://netron.app)**.
2.  Drag and drop your model file (TFLite, ONNX, CoreML, etc.).
3.  Click on any node to see its details in the sidebar.

## Technical Deep Dive
When you click a node in Netron, look for these specific fields:

### 1. Type (The Operator)
It might say `Conv2D`, `Softmax`, or `Add`. This tells you which C++ "Kernel" your inference engine will run.

### 2. Attributes
These are the "Settings" for the operator.
- For a `Conv2D`, look for `strides`, `pads`, and `dilations`.
- These attributes change the math logic in your C++ loops.

### 3. Inputs/Outputs (Tensor Shapes)
This is the most critical part for your SDK bridge.
- **Input Shape:** `1 x 224 x 224 x 3` (Batch x Height x Width x Channels).
- Your mobile app (Kotlin/Swift) must provide a buffer that matches this exact size.

## Recommended Models for Practice
If you want to try Netron, start with these "classic" mobile-friendly models. They are small, fast, and easy to visualize.

1.  **MobileNetV2 (`.tflite` or `.onnx`):** 
    - The "industry standard" for mobile vision. 
    - **Why:** It uses a special type of convolution (Depthwise) that is very efficient. In Netron, you can see how it stacks these layers.
2.  **SqueezeNet (`.onnx`):**
    - One of the first models designed to be tiny (under 5MB).
    - **Why:** Its "Fire modules" look very distinct in Netron, making it a great way to learn how different graph branches work.
3.  **MNIST Digit Classifier:**
    - The "Hello World" of AI.
    - **Why:** The graph is very short and simple. Great for your first time clicking around.

**Where to find them?**
- Search for the **"ONNX Model Zoo"** or **"TensorFlow Hub"** on GitHub. Most of these models are free to download and inspect.

## Performance & Optimization
Netron can help you spot "Red Flags" in a model:
- **Redundant Nodes:** If you see many small `Add` or `Reshape` nodes, the model might be poorly optimized.
- **Unsupported Ops:** If you are using a specific NPU (like Qualcomm QNN), Netron helps you check if the model's ops are compatible with that hardware.

## Related Documents
- [[computation-graphs-and-ops]]
- [[tensors-and-memory-layout]]
- [[matmul-and-fully-connected]]

## Related Topics
- #ModelInspection
- #ONNX
- #TFLite
- #Metadata
