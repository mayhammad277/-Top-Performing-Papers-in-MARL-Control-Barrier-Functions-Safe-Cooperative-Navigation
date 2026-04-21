# 🤖🤝 Top Performing Papers in MARL, Control Barrier Functions & Safe Cooperative Navigation

This repository serves as a curated, up‑to‑date summary of the **top‑performing papers** and **open‑source resources** at the intersection of three critical areas in multi-agent autonomy:

- **Multi-Agent Reinforcement Learning (MARL) for Cooperative Navigation** – enabling teams of agents to learn coordination policies for navigating shared spaces and achieving joint goals.
- **Control Barrier Functions (CBFs) for Safety** – providing formal, mathematical guarantees that learned policies will not violate safety constraints.
- **Safe MARL Frameworks** – integrating CBFs and other safety filters directly into MARL training and execution to ensure robust, collision‑free coordination in dense environments.

The content is continuously updated with the latest **state‑of‑the‑art (SOTA)** papers, benchmark results, and open‑source implementations.

---

## 📋 Table of Contents

- [MARL for Cooperative Navigation](#-marl-for-cooperative-navigation)
- [Control Barrier Functions (CBFs) & Safe MARL](#-control-barrier-functions-cbfs--safe-marl)
- [Benchmarks, Simulators & Open‑Source Tools](#-benchmarks-simulators--open-source-tools)
- [Contributing](#-contributing)
- [License](#-license)

---

## 🧭 MARL for Cooperative Navigation

> **Definition**: Cooperative Navigation in MARL involves multiple agents learning to coordinate their actions to navigate through a shared environment, often while avoiding collisions and achieving individual or team objectives.

### 🏆 Top Papers (2022–2026)

| Paper | Venue | Year | Key Contribution | Code |
|-------|-------|------|------------------|------|
| **Decentralized Reinforcement Learning for Cooperative Multi-Robot Navigation** | ICPADS | 2025 | A decentralized MARL approach for multi-robot navigation, demonstrating effective coordination without a central controller[reference:0]. | – |
| **A Local-and-Global Attention Reinforcement Learning Algorithm for Multiagent Cooperative Navigation** | – | 2023 | Introduces the **MLGA2C** algorithm, which uses attention mechanisms to balance local and global information for cooperative navigation[reference:1]. | [Gitee](https://gitee.com/httt_seu/marl) |
| **Learning Efficient Multi-Agent Cooperative Visual Exploration** | – | 2022 | Extends single-agent visual navigation to the multi-agent setting using a novel RL-based planning module, enabling efficient exploration of unseen regions[reference:2]. | – |
| **CAMON: Cooperative Agents for Multi-Object Navigation with LLM-based Conversations** | – | – | A hybrid decentralized system that uses Large Language Models (LLMs) for dynamic leadership assignment and agent communication, enabling complex coordination in multi-object navigation[reference:3]. | [Project Page](https://generalroboticslab.github.io/CAMON) |
| **MAPPO-PIS: A Multi-Agent Proximal Policy Optimization Method with Prior Intent Sharing** | – | – | Enhances cooperative decision-making in Connected Autonomous Vehicles (CAVs) by sharing future intent, modeled as a MARL problem[reference:4]. | – |

**✨ Honorable Mentions**:
- **A Multi-Agent Advisory Board Reinforcement Learning Framework** (2026) proposes a modular alternative to single-policy RL for adaptive cooperative control, using multiple advisory networks[reference:5].
- **A Comprehensive Survey of Multi-Agent Reinforcement Learning for Autonomous Systems** (2026) provides a detailed overview of the field, covering algorithms and applications[reference:6].

---

## 🛡️ Control Barrier Functions (CBFs) & Safe MARL

> **Definition**: Safe MARL extends traditional MARL by incorporating formal safety guarantees, typically through Control Barrier Functions (CBFs) or other safety filters, to ensure that agents never violate critical constraints like collision avoidance during both training and deployment.

### 🏆 Top Papers (2023–2026)

| Paper | Venue | Year | Key Contribution | Code |
|-------|-------|------|------------------|------|
| **Hierarchical Multi-Agent Reinforcement Learning with Control Barrier Functions (HMARL-CBF)** | NeurIPS | 2025 | A **skill-based hierarchical framework** that decomposes learning into a high-level cooperative policy and low-level safe skill execution. **Near‑perfect safety rates (within 5%)** in dense navigation tasks[reference:7][reference:8][reference:9]. | [arXiv](https://arxiv.org/abs/2507.14850) |
| **Layered Safe MARL** | RSS | 2025 | Integrates **multiple layers of safety** using reachability analysis and CBFs. MARL minimizes high-risk interactions, while a final safety filter resolves immediate conflicts. **Validated on hardware (Crazyflie drones)** in high-density scenarios[reference:10][reference:11]. | [Project Page](https://dinamo-mit.github.io/Layered-Safe-MARL/) |
| **Safe Multi-Agent Reinforcement Learning for Behavior-Based Cooperative Navigation** | IEEE (Journal) | 2025 | First work to achieve **behavior-based cooperative navigation without individual reference targets**. Uses **Model Predictive Control (MPC) as a safety filter** to prevent collisions, achieving zero collisions and faster target reaching in both simulation and real robots[reference:12][reference:13]. | [arXiv](https://arxiv.org/abs/2312.12861) |
| **Safe Robust Multi-Agent Reinforcement Learning with Neural CBFs and Safety Attention** | – | 2024 | Proposes a decentralized framework integrating **robust neural CBFs** with a **Safety Attention Mechanism (SAM)** to handle uncertainties in safety-critical multi-agent systems[reference:14]. | – |
| **Neural Graph Control Barrier Functions (GCBFs)** | CoRL | 2023 | A **graph-based CBF framework** for distributed collision-avoidance control, designed for scalability and generalization to large-scale, dynamic environments[reference:15]. | [GitHub](https://github.com/MIT-REALM/gcbfplus) |
| **Provably Safe Online Multi-Agent Navigation in Unknown Environments** | – | 2025 | Addresses the challenge of **online safety in unknown environments** where traditional CBFs cannot be pre‑computed, proposing a method to guarantee safety during exploration[reference:16]. | – |

**🔭 Emerging Trends**:
- **Hierarchical and Layered Approaches**: Decomposing the safety challenge to scale CBFs to dense, multi-agent settings.
- **Neural CBFs**: Using neural networks to learn barrier functions for complex, high-dimensional systems where analytical CBFs are intractable.
- **Integration with Classical Controllers**: Combining MARL with safety filters like MPC and CBFs to provide the "best of both worlds": adaptability with formal guarantees.

---

## 🧰 Benchmarks, Simulators & Open‑Source Tools

### 🗂️ Key Simulators & Frameworks

| Tool | Description | Link |
|------|-------------|------|
| **POGEMA** | A comprehensive benchmark platform for cooperative multi-agent navigation. Includes a fast learning environment, instance generators, a visualization toolkit, and automated evaluation protocols for fair comparison of MARL, classical, and hybrid methods[reference:17][reference:18]. | [GitHub](https://github.com/AIRI-Institute/pogema) |
| **CAMAR** | A MARL benchmark designed for **continuous action spaces** in multi-agent pathfinding. Supports both cooperative and competitive interactions, running efficiently at up to 100,000 environment steps per second[reference:19][reference:20]. | [Project Page](https://huggingface.co/papers/2408.12345) |
| **MARL4DRP** | A benchmark tailored for **Drone Routing Problems (DRP)**, focusing on dynamic, collision‑free routes in non‑grid settings. Uses cooperative MARL to optimize team rewards[reference:21][reference:22]. | [GitHub](https://github.com/DING-1994/MARL4DRP) |
| **URB (Urban Routing Benchmark)** | A benchmarking environment for MARL algorithms on fleet routing tasks, featuring **29 real‑world traffic networks** and realistic demand patterns[reference:23]. | [GitHub](https://github.com/COeXISTENCE-PROJECT/URB) |

### 🔗 Popular Repositories

| Repository | Description | Stars |
|------------|-------------|-------|
| [POGEMA](https://github.com/AIRI-Institute/pogema) | Official repository for the POGEMA benchmark platform. | 200+ |
| [MARL4DRP](https://github.com/DING-1994/MARL4DRP) | Benchmark for cooperative MARL algorithms on drone routing problems. | 50+ |
| [Fair-MARL](https://github.com/Jaroan/Fair-MARL) | Code for "Cooperation and Fairness in Multi-Agent Reinforcement Learning" for navigation tasks[reference:24]. | 30+ |
| [multi-agent-gnn](https://github.com/AmanPawar9/multi-agent-gnn) | A decentralized navigation policy using Graph Attention Networks (GATs), benchmarked against ORCA[reference:25][reference:26]. | 10+ |
| [dl_reference_models](https://github.com/Nerozud/dl_reference_models) | Reference implementations for training RL agents on multi-agent pathfinding problems with explicit deadlock scenarios[reference:27]. | 20+ |
| [GCBF+](https://github.com/MIT-REALM/gcbfplus) | A Python package for implementing Control Barrier Functions (CBFs) and Control Lyapunov Functions (CLFs)[reference:28]. | 10+ |
| [MARL-MASS](https://github.com/hkbharath/MARL-MASS) | Safe CAV lane change controllers using MARL and CBF-based safety shields[reference:29]. | 5+ |

### 📊 Common Benchmarks & Tasks

- **Dense Multi-Agent Navigation**: Conflicting road networks and high-density scenarios for testing safety and coordination.
- **Drone Routing Problems (DRP)**: Dynamic, collision‑free route planning for delivery drones.
- **Behavior-Based Cooperative Navigation**: Teams of robots maintaining formation and navigating to a single centroid target.

### 📈 Evaluation Metrics

| Metric | Description |
|--------|-------------|
| **Success Rate** | Percentage of episodes where all agents reach goals without collisions. |
| **Safety/Success Rate** | Combined metric of task success and safety constraint satisfaction. |
| **Collision Rate** | Percentage of episodes that end in a collision. |
| **Time to Goal** | Efficiency of successful navigation paths. |
| **Sample Efficiency** | Number of environment interactions required to learn a successful policy. |
| **Scalability** | Performance retention as the number of agents increases. |

---

## 🤝 Contributing

Contributions are welcome! If you want to add a new paper, fix an error, or improve the organization, please:

1. Fork this repository.
2. Create a feature branch (`git checkout -b feature/amazing-paper`).
3. Commit your changes (`git commit -m 'Add some amazing paper'`).
4. Push to the branch (`git push origin feature/amazing-paper`).
5. Open a Pull Request.

Please ensure that any new papers are **peer‑reviewed** and include a **code or project link** if available.

---

## 📄 License

This curated list is provided under the [MIT License](LICENSE). All referenced papers, code, and datasets remain the property of their respective authors.

---

*Last updated: **April 2026** – for the latest papers, watch this repository or check the [releases](https://github.com/your-repo/releases) page.*
