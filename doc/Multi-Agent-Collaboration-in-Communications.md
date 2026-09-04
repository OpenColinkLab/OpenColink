# Multi-Agent Collaboration in Communications

> **Community working definition - v0.1 - 2026-09-02**

## One-sentence definition

In communications, **multi-agent collaboration** means that multiple entities with local observations, local decisions, and local execution capabilities exchange state, intent, task information, or control results over communication links to achieve a shared objective that a single entity could not complete as effectively on its own.

An agent may be a robot, vehicle, UAV, communications terminal, base station, edge node, or software entity responsible for planning, scheduling, or safety monitoring. **Putting multiple devices on the same network does not automatically create a multi-agent system**; the nodes must have a task relationship, decision relationship, or state-coordination relationship.

## Core components

| Component | Question | Typical communications objects |
| --- | --- | --- |
| **Agent** | Who observes, decides, and executes? | Terminals, vehicles, UAVs, base stations, edge services |
| **Local observation** | What can each agent see? | Sensor data, channel state, position, teammate state |
| **Shared task** | What result requires collaboration? | Coverage maintenance, formation movement, joint sensing, resource scheduling |
| **Communication interaction** | What is exchanged, when, and with whom? | State summaries, task intent, resource requests, alarms, control results |
| **Collaborative decision** | How are local facts turned into joint action? | Task assignment, path planning, routing, power and spectrum allocation |
| **Execution and feedback** | How do actions affect the next decision? | Link changes, task progress, fault recovery, replanning |

## Communication is not an auxiliary interface

The communication link determines how much information a multi-agent system can share, how quickly it can share it, and how reliable that information is. Research has shown that agents can learn message content and communication policies instead of relying only on fixed message formats; CommNet jointly trains a learnable continuous communication channel with cooperative policies and demonstrates its value in partially observable tasks.[1]

In a real wireless system, communication constraints directly change collaborative behavior. Limited bandwidth requires message compression or selection; unstable links require handling loss and stale state; growing node counts require broadcast control; and faults or adversarial conditions require checking message origin, integrity, and availability. MARL communication research commonly analyzes message content, communication topology, timing, bandwidth cost, and training method together.[2]

## Common system structures

| Structure | Information flow | Strengths | Main risks |
| --- | --- | --- | --- |
| **Centralized** | Nodes upload observations to a center that makes joint decisions | More complete global information and easier global constraints | Central bottleneck, single point of failure, high uplink load |
| **Hierarchical** | Terminals, edge nodes, and controllers cooperate by layer | Suitable for large systems and regional management | Inter-layer latency, responsibility boundaries, state consistency |
| **Distributed / peer-to-peer** | Nodes exchange information through neighbors or local topology | No fixed center; suitable for self-organizing networks | Partial view, convergence, message storms |
| **Hybrid** | Critical tasks are centrally coordinated while local actions execute distributively | Balances control and autonomy | Complex mode switching and fault degradation |

## Training and execution boundaries

Multi-agent systems often use **centralized training and decentralized execution (CTDE)**: training can access a more complete global state, while deployment requires each node to rely only on local observations and available messages. CTDE can reduce non-stationarity in multi-agent learning, but it does not automatically solve real-link latency, loss, asynchronous updates, or security.[3]

Communication can also be classified as:

1. **Explicit communication**: nodes directly send messages, state, or control intent;
2. **Implicit communication**: nodes infer state from actions, position, or resource occupancy changes;
3. **Hybrid communication**: explicit messages and environmental feedback or actions jointly support collaboration.

For large-model multi-agent systems, recent work distinguishes system-level communication architecture from internal agent communication and places protocols, communication goals, message objects, interaction policies, and evaluation metrics in one framework.[4]

## Minimum interface for communications engineering

A deployable multi-agent communications interface should define at least:

| Interface field | Minimum requirement |
| --- | --- |
| **Identity and permissions** | Node identity, role, authentication, and permitted actions |
| **Time information** | Timestamp, validity period, clock source, and reordering rules |
| **Space and topology** | Position, neighbor relation, link direction, and topology version |
| **Task semantics** | Task ID, objective, constraints, priority, and completion condition |
| **State and observation** | Source, unit, confidence, sampling period, and quality flags |
| **Control and feedback** | Command, execution result, error code, retry, and safe-degradation state |

## Relationship to Physical AI

Multi-agent collaboration is one way to organize a Physical AI system, but the terms are not synonymous. Physical AI emphasizes a physical perception, decision, execution, and feedback loop; multi-agent collaboration emphasizes task allocation, information exchange, and joint action among multiple decision entities. A single-terminal system may be Physical AI without being multi-agent, while a multi-agent system may run only in software or simulation without a physical loop.

## OpenColink boundary

OpenColink currently provides **lower-layer communications infrastructure and interface carriage** for multi-node communications and Physical-AI data acquisition, including the physical layer, MAC, network layer, transport layer, device access, link scheduling, and multi-hop forwarding.

The project currently **does not claim completed multi-agent algorithms, collaboration policies, or a unified agent protocol**. Any future work will describe algorithms, communications interfaces, experimental scenarios, and validation results separately from the completed communications capabilities.

## References

1. Sukhbaatar, S., Szlam, A., Fergus, R. **Learning Multiagent Communication with Backpropagation**. NeurIPS 2016. [Paper PDF](https://papers.neurips.cc/paper_files/paper/2016/file/55b1927fdafef39c48e5b73b5d61ea60-Paper.pdf)
2. Zhu, C., Dastani, M., Wang, S. **A Survey of Multi-Agent Deep Reinforcement Learning with Communication**. arXiv:2203.08975, 2022. [Paper page](https://arxiv.org/abs/2203.08975)
3. Lowe, R. et al. **Multi-Agent Actor-Critic for Mixed Cooperative-Competitive Environments**. NeurIPS 2017. [Paper PDF](https://papers.neurips.cc/paper/7217-multi-agent-actor-critic-for-mixed-cooperative-competitive-environments.pdf)
4. Yan, B. et al. **Beyond Self-Talk: A Communication-Centric Survey of LLM-Based Multi-Agent Systems**. arXiv:2502.14321, 2025. [Paper page](https://arxiv.org/abs/2502.14321)
5. Fan, T. et al. **Coordinating Multi-Agent Navigation by Learning Distributed Attention**. ACM/IEEE International Conference on Cyber-Physical Systems, 2020. [DOI page](https://doi.org/10.1145/3340261)
