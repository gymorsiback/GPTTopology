# GPTTopology: A System-Level Distributed MoE Dataset

**GPTTopology** is a unified, large-scale benchmark dataset designed for researching **Distributed Mixture-of-Experts (MoE)** systems. It integrates real-world LLM service traces with realistic network topologies to facilitate system-level experiments on routing, scheduling, and resource allocation.

---

## Introduction & Contribution

We constructed **GPTTopology** by deeply coupling real-world LLM production workloads (BurstGPT) with physical network topologies.

> **Core Contribution:**
> We propose a **"Fidelity-preserving Spatio-Temporal Alignment"** technique to fuse heterogeneous data sources. By retaining the authentic arrival patterns, session contexts, and long-tail failure distributions from the original traces, we synthesize complex inference tasks with multi-step dependencies and map them precisely into physical network coordinates.
>
> GPTNT covers **three hierarchical topological scales** (Small/25-node, Medium/50-node, Large/150-node). It contains over **5.3 million real request records** and dynamically generated multimodal workflows, providing a highly reproducible environment for evaluating MoE routing strategies under realistic tail-latency and quality constraints.

## Repository Structure

The dataset is organized into three distinct clusters to support **Weak Scaling** experiments. Each cluster acts as an independent experimental environment.

```text
GPTNT/
├── data/
│   ├── Server1/          # Small Scale (25 Nodes, ~1.2k Tasks)
│   │   ├── request_log.csv
│   │   ├── session_stats.csv
│   │   ├── tasks.csv
│   │   ├── task_request_mapping.csv
│   │   ├── servers.csv
│   │   ├── network_links.csv
│   │   └── model_instances.csv
│   ├── Server2/          # Medium Scale (50 Nodes, ~2.4k Tasks)
│   │   └── ... (same schema)
│   └── Server3/          # Large Scale (150 Nodes, ~4.8k Tasks)
│       └── ... (same schema)
└── README.md
```

## Data Schema

### 1. The "Skeleton" 

*   **`tasks.csv`**: The entry point for experiments.
    *   `TaskID`: Unique identifier.
    *   `Split`: **CRITICAL**. Values are `'train'` or `'test'`. Use this to separate your RL training and evaluation sets.
    *   `RequiredModelTypes`: Sequence of models needed (e.g., `["GPT-3.5", "GPT-4"]`).
    *   `TaskSize`: Proxy for complexity.
*   **`task_request_mapping.csv`**: Connects abstract Tasks to concrete Traces.
    *   Maps a `TaskID` + `StepIndex` -> `MappedRequestID`.
*   **`request_log.csv`**: The ground truth payload.
    *   `RequestID`, `RequestLengthTokens`, `ResponseLengthTokens`.
    *   `IsFailure`: Indicates if the request failed in the real world (0 tokens).

### 2. The "Environment"

*   **`servers.csv`**: Node attributes.
    *   `ComputationCapacity`, `StorageCapacity`, `TrafficRate`.
    *   `Longitude`, `Latitude`.
*   **`model_instances.csv`**: The **Experts**.
    *   `ModelInstanceID`: The target for your routing decision.
    *   `ArenaScore`: Quality proxy (higher is better).
    *   `CostPerToken`: Cost proxy.
*   **`network_links.csv`**: Topology graph.
    *   `SrcServerID`, `DstServerID`, `LinkBandwidth`, `BaseLatencyMs`.

### 3. The "Context" 

*   **`session_stats.csv`**: Aggregated session-level features.
    *   **Role**: Provides historical context for RL agents.
    *   **Usage**: Use `SessionID` from `request_log` to join this table. It reveals if a user is "bursty", "error-prone", or "long-running", allowing the MoE router to make context-aware decisions (e.g., session affinity).

## Getting Started: Reinforcement Learning

This dataset is ready-to-use for RL environments.

### 1. Define the Problem
*   **State ($S$)**: Task features (Loc, Type) + System State (Server Load) + Session Context (`session_stats`).
*   **Action ($A$)**: Select a `ModelInstanceID` (Expert) for the current workflow step.
*   **Reward ($R$)**: A composite function of:
    *   $L$: Latency (Network RTT + Compute Time).
    *   $C$: Cost (`CostPerToken` * Tokens).
    *   $Q$: Quality (`ArenaScore` penalty if below baseline).

### 2. Load Data (Python Example)

```python
import pandas as pd
import os

# 1. Load a specific cluster topology
CLUSTER_DIR = "GPTNT/data/Server1"
tasks = pd.read_csv(os.path.join(CLUSTER_DIR, "tasks.csv"))

# 2. Split Train/Test based on Temporal Logic
train_tasks = tasks[tasks['Split'] == 'train']
test_tasks = tasks[tasks['Split'] == 'test']

print(f"Training Tasks: {len(train_tasks)}")
print(f"Testing Tasks: {len(test_tasks)}")

# 3. Example: Accessing a task's workflow
task = train_tasks.iloc[0]
print(f"Task {task['TaskID']} requires: {task['RequiredModelTypes']}")
```

## License

This dataset combines public trace data and topology data. Please refer to the original licenses of **BurstGPT** and the topology sources.

## Citation

If you use GPTTopology in your research, please cite:

[Placeholder for your paper citation]

