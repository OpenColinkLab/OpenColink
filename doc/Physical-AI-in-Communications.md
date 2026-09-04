# Physical AI in Communications

> **Community working definition - v0.1 - 2026-09-02**

## One-sentence definition

In communications, **Physical AI** is an intelligent system that is coupled to the physical world or a wireless environment. It acquires environmental state through sensors and communication links, forms a state representation or world model, performs inference, planning, and decision-making, acts through network configuration, RF/waveform adjustment, device control, or other execution interfaces, and uses feedback to refine later behavior.[1][2][3]

The defining property is not whether an AI model is used, but whether the system forms a **perception-understanding-decision-execution-feedback** loop under real constraints such as latency, bandwidth, compute, energy, safety, and physical dynamics.

## Why communications needs this definition

Traditional AI mainly processes text, images, signals, or database data in a digital information space. Traditional IoT emphasizes device connectivity and telemetry. Traditional communication networks are usually optimized around throughput, latency, reliability, and coverage, with the network treated as data transport infrastructure.

Physical AI places the communication system back inside the physical loop. The network must carry **spatiotemporal context, state updates, task intent, and control results**, and adjust connectivity, resources, and services as the physical environment changes. Communication infrastructure can therefore evolve from a passive data pipe into a system component with sensing, inference, and orchestration capabilities. 3GPP's AI/ML for NR Air Interface work also treats AI/ML as part of wireless-interface and NG-RAN evolution.[1]

## Qualification criteria

The table below can be used to assess whether a communications-related system qualifies as a Physical AI system. The first four conditions form the minimum loop; the last two are important communications-specific enhancements.

| Condition | Question | Typical evidence |
| --- | --- | --- |
| **Physical coupling** | Does the system connect to real devices, an RF environment, robots, vehicles, UAVs, or another physical process? | Terminals, base stations, RF front ends, sensors, actuators, mobile platforms |
| **Environmental sensing** | Does the system obtain interpretable observations from a physical or wireless environment? | RF telemetry, channel state, vision, LiDAR, position, temperature, attitude, device state |
| **State representation** | Does the system maintain state, context, or a world model usable for prediction or decisions? | Spatiotemporal state, channel maps, device state, digital twins, causal relations, task context |
| **Inference and planning** | Does the system select a strategy from tasks, environment, and constraints rather than execute only a fixed mapping? | Task decomposition, policy selection, resource planning, fault prediction, conditional decisions |
| **Execution and control** | Does the system change behavior through network, RF, compute, or device interfaces? | Waveform/beam/power adjustment, routing and scheduling, compute offload, motion control, actuator commands |
| **Feedback loop** | Do execution results return to the system and affect the next decision? | State updates, error correction, replanning, link recovery, online adaptation, safety degradation |

### Learning is not the only threshold

Physical AI often uses deep learning, reinforcement learning, world models, or large language models, but **a particular model is not part of the definition**. A system based on rules, optimization, or hybrid control can still belong to the engineering scope of Physical AI if it senses physical state, makes constrained decisions, executes actions, and closes the loop with feedback. Conversely, running an AI model in isolation, showing a monitoring dashboard, or performing offline data analysis does not by itself constitute Physical AI.

## The role of communications in the Physical AI loop

Communication is not a pipe outside the loop. It is the mechanism for exchanging state, intent, and control information. A communications-oriented Physical AI system commonly includes these responsibilities:

| Communications responsibility | Role | Engineering concerns |
| --- | --- | --- |
| **Observation transport** | Carries sensor measurements, channel state, device state, and environmental changes | Freshness, timestamps, bandwidth, loss, compression, priority |
| **Context sharing** | Shares position, topology, channel, and task state across network nodes | Spatiotemporal consistency, state versions, semantic alignment, incremental updates |
| **Task and intent transport** | Carries objectives, constraints, policies, and task intent rather than raw bits alone | Task semantics, explainability, permissions, conflict handling |
| **Network control** | Adjusts spectrum, power, waveforms, beams, routes, and schedules based on environment and task | Reaction time, stability, resource contention, fallback behavior |
| **Edge division of labor** | Allocates sensing, inference, and control tasks across terminals, edge nodes, and cloud | Offload cost, inference latency, compute placement, link bottlenecks |
| **Security and reliability** | Keeps behavior controllable under uncertainty, interference, or attack | Identity, integrity, anti-interference, anomaly detection, safe degradation, recovery |

## Closed-loop model for communications systems

A deployable Physical AI communications loop can be abstracted as:

```text
Physical environment / wireless environment
        v
Sensors, RF telemetry, device state, and task inputs
        v
Physical AI data acquisition and communications system
        v
State fusion, world model, inference, and task planning
        v
Network configuration, resource allocation, waveform/RF adjustment, or device control
        v
New environmental state and execution results
        +---------------- feedback ----------------+
```

In this model, **sensing data is not intelligence**, and **a transport link is not a closed loop**. The communication system becomes Physical AI infrastructure only when data carries time, space, state, and task semantics and participates in later decisions and execution.

## Boundaries with related concepts

| Concept | Main focus | Relationship to Physical AI |
| --- | --- | --- |
| **Traditional AI** | Classification, prediction, generation, or optimization on digital data | Can be a model component of Physical AI, but does not guarantee a physical loop |
| **Embodied AI** | Learning and acting under body, environment, and action constraints | An important form of Physical AI, often centered on robots or other embodied platforms |
| **IoT** | Device connectivity, telemetry, and remote management | Can provide data and device foundations, but passive reporting is not Physical AI |
| **ISAC** | Integration of communication and sensing | Can provide wireless-environment observation and positioning for Physical AI |
| **Digital twin** | An updatable digital representation of a physical object or process | Can support state prediction, policy evaluation, and simulation validation |
| **Edge intelligence** | Inference or learning close to the data source | Can reduce loop latency, backhaul load, and support local autonomy |
| **Goal-oriented communications** | Optimizing task outcome or information value rather than bit accuracy alone | Suitable for carrying Physical AI state, intent, and decision-relevant information |

## OpenColink positioning

OpenColink does not equate Physical AI with a particular robot, model, or vendor platform. The project focuses on the **communications infrastructure and data interfaces** that support Physical AI, especially the lower layers and their transport toward higher layers:

1. Acquire waveforms, channel information, and device state from the physical layer;
2. Use MAC, IP, transport, and supporting interfaces for device access, link scheduling, self-organizing networking, multi-hop forwarding, and data transport;
3. Provide verifiable data flows and control entry points for higher-layer perception, inference, planning, and digital twins;
4. Provide observable, schedulable, and recoverable communications under bandwidth, latency, loss, interference, compute, and security constraints.

OpenColink is not intended to replace higher-layer decision and control modules. Its role is to deliver physical-world data to higher-layer processing in a timely, reliable, and semantically meaningful form, and to carry higher-layer policies back to devices and networks for execution.

## Community expression boundaries

- Do not equate "uses AI" with "implements Physical AI"; state the physical object, observation, decision, execution, and feedback.
- Do not present future ideas, simulation results, or conceptual architectures as completed engineering capabilities.
- Do not equate a single throughput, latency, or reliability metric with Physical AI capability; state the task, scenario, loop, and constraints.
- Do not treat a particular model, robot, or platform as the only implementation; rules, optimization, learning, and hybrid architectures may coexist.

## Minimum engineering checklist

Before claiming support for Physical AI, a communications project should be able to answer:

1. Which **physical entities or wireless environments** are connected?
2. Which **states and observations** are collected, and what are their timestamps, sources, and units?
3. Which module performs **state fusion, inference, or planning**?
4. Through which **network or device interface** is a decision executed?
5. How are execution results **fed back**, and how does the system degrade under loss, latency, interference, or faults?
6. Is the conclusion based on **measurement, simulation, prototype validation, or future planning**?

## References

1. 3GPP. **AI/ML for NR Air Interface**. [Official 3GPP page](https://www.3gpp.org/technologies/ai-ml-nr)
2. Liang, H. et al. **Synergetic Empowerment: Wireless Communications Meets Embodied Intelligence**. arXiv:2509.10481, 2025. [Paper page](https://arxiv.org/abs/2509.10481)
3. Wang, X. et al. **Bridging Physical and Digital Worlds: Embodied Large AI for Future Wireless Systems**. arXiv:2506.24009, 2025. [Paper page](https://arxiv.org/abs/2506.24009)
4. Lu, C. et al. **Generative AI for Physical Layer Communications: A Survey**. IEEE Communications Surveys & Tutorials, 2024. [IEEE Xplore page](https://ieeexplore.ieee.org/document/10490142)
