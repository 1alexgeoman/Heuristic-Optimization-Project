# 📦 Heuristic Search & Bin Packing Optimization

This research project explores the design, implementation, and performance benchmarking of **Meta-heuristics** and **Hyper-heuristics** applied to the **One-Dimensional Bin Packing Problem (BPP)**. Using a flexible framework, I developed and evaluated various search strategies to solve complex resource allocation challenges.

## 🚀 Overview

The core objective of this project was to implement a robust suite of low-level heuristics and analyze their efficiency across multiple problem instances using different initialization and search configurations.

### 1. Heuristic Implementation
* **Constructive Heuristics:** Designed greedy strategies to build initial solutions efficiently by prioritizing item placement based on weight and capacity.
* **Local Search (Hill Climbing):** Developed iterative improvement algorithms to navigate the solution space and converge on local optima.
* **Stochastic Search:** Established baseline performance metrics through random search methods to validate the efficacy of more complex heuristics.

### 2. Experimental Benchmarking
* **Configuration Analysis:** Conducted comparative testing between Constructive and Random initialization states to determine the most effective starting conditions for optimization.
* **Performance Profiling:** Executed intensive search runs with fixed execution windows to track objective function improvements and algorithm stability.
* **Data-Driven Evaluation:** Utilized generated performance datasets to map convergence rates and identify the most reliable heuristic for high-capacity instances.

### 3. Methodology & Lifecycle

The optimization engine follows a rigorous cycle:
1. **Initialization:** Selecting a starting state (Random vs. Constructive).
2. **Heuristic Selection:** Selecting a low-level strategy such as Mutation, Ruin & Recreate, or Local Search.
3. **Objective Evaluation:** Calculating the cost function by minimizing total bin usage.
4. **Acceptance Criteria:** Determining state transitions based on defined search parameters.

## 🛠️ Technical Stack
* **Language:** Java
* **Optimization Framework:** HyFlex (Hyper-heuristics Flexible framework)
* **Data Analysis:** CSV, Python (Pandas/Matplotlib for result visualization)

---
**Note:** In alignment with University of Nottingham policies, the source code for these heuristics remains private. Detailed performance charts and methodology walkthroughs are available for professional review upon request.
