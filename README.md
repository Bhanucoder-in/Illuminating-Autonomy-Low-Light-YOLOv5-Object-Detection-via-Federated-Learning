# 🌟 Illuminating Autonomy: Federated Learning for Object Detection under Low-Light Conditions

A distributed and privacy-preserving Deep Learning application developed to accurately detect traffic obstacles and pedestrians (`Bus, Car, Motorbike, Person, Truck`) under low-illumination and night conditions using **YOLOv5** and **Federated Learning** frameworks.

---

## 🎯 Project Purpose

* **The Challenge:** Autonomous navigation systems perform poorly under low-light or night driving scenarios[cite: 5]. Additionally, uploading raw user video data to a centralized cloud server risks severe user data privacy violations[cite: 5].
* **The Solution:** This project utilizes **Local Gamma Adjustments** to digitally illuminate dark camera images, deploys **YOLOv5** for rapid multi-class object detection[cite: 1, 5], and utilizes **Python Sockets** to train the global AI model over a network without centralizing raw data assets[cite: 1, 6].

---

## 💻 Tech Stack & Architecture

* **AI & Vision Layers:** `PyTorch`, `YOLOv5`, `OpenCV` — Executes low-light enhancement algorithms and multi-object tracking networks[cite: 1, 2, 5].
* **Data Engineering Subsystem:** `NumPy`, `Pandas` — Manages real-time image pixel matrix operations and telemetry pre-processing arrays[cite: 1, 2].
* **Network & MLOps Pipelines:** `Python Sockets`, `Multi-Threading` — Aggregates decentralized local node weights (`best.pt`) to the global server model[cite: 1, 6].
* **Graphical Interface Layer:** `Tkinter UI`, `Windows Batch Scripts` — Deploys 1-click launch automation capabilities on Windows clients[cite: 1, 3, 4].

---

## 🔄 Core Workflow Operations

### 1️⃣ Adaptive Contrast Optimization
When a dark night camera feed is loaded into the client node, the application triggers a **Gamma adjustment algorithm** (`adjust_gamma`)[cite: 1]. This pre-adjusts spatial contrast boundaries to expose hidden obstacle outlines[cite: 1].

### 2️⃣ On-Device Custom Detection
The newly illuminated frames are sent straight to a localized **YOLOv5 infrastructure**, which instantly predicts and applies green bounding boxes around critical obstacles[cite: 1, 5].

### 3️⃣ Central Master Parameter Aggregation
Instead of migrating data-heavy raw images, the client application locks localized optimization weights into a secure file (`best.pt`)[cite: 1, 6]. Over a multi-threaded **TCP/IP socket network**, it securely pushes parameters to `Server.py`, updating the global network master dynamically[cite: 1, 6].

---

## 🚀 Step-by-Step Execution Guide

1. **Fire up the Centralized Server Node first** to initialize incoming network socket listeners[cite: 1, 6]:
```bash
   runServer.bat
