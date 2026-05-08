# What is Deep Learning?

## Overview
- **Roadmap Stage:** Stage 1: Deep Learning Fundamentals
- **Tags:** #Introduction #NeuralNetworks #SDK

## Technical Deep Dive
For a software engineer, the best way to understand Deep Learning is to compare it to **Traditional Programming**.

### 1. Traditional Programming (Rule-Based)
In traditional development, you write **Logic (Rules)** and provide **Data**. The computer then produces an **Output**.
- *Example:* `if (pixel > 128) return "bright";`

### 2. Deep Learning (Data-Driven)
In Deep Learning, you provide the **Data** and the **Desired Output (Answers)**. The computer then finds the **Logic (the Model)** itself.
- *Example:* You show the computer 10,000 photos of cats and 10,000 photos of dogs. It "learns" the complex mathematical patterns (rules) that distinguish them.

### Why "Deep"?
Deep Learning uses **Artificial Neural Networks**—mathematical structures inspired by the human brain. 
- A "Neural Network" is just a series of mathematical layers.
- "Deep" refers to having **many layers** stacked on top of each other. Each layer extracts increasingly complex features (e.g., Layer 1 finds edges, Layer 2 finds shapes, Layer 3 finds faces).

## SDK Integration & C++ Implementation
As an SDK developer, you usually don't "teach" (train) the model. Instead, you focus on **Inference**.

- **Training:** The process of creating the model (usually done on powerful servers with Python/GPUs).
- **Inference:** The process of *using* the finished model to make predictions. **This is where your C++ engine lives.**

Your SDK's job is to:
1. Load a pre-trained model file (e.g., `.tflite`, `.onnx`).
2. Pass input data (like a camera frame) into the engine.
3. Execute the mathematical operations (the "Layers") as fast as possible.
4. Return the result to the mobile app.

## Performance & Optimization
Deep Learning is computationally "expensive" because it involves billions of multiplications and additions for a single prediction.
- **Hardware Acceleration:** This is why we use GPUs or NPUs. They are designed to do these billions of simple math operations in parallel.
- **Latency:** On mobile, we care about "milliseconds per inference." If the math is too heavy, the app feels laggy.

## Related Documents
- [[tensors-and-memory-layout]]
- [[AGENTS]]

## Related Topics
- #Inference
- #NeuralNetworks
- #MobileAI
