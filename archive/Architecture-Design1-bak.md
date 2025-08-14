**Core language:** Python only

**ML Backend Support:** PyTorch-only (for now)

**Deployment Scenario(s):**

- Focus on Cross-Silo scenario initially.
  - e.g.: national laboratories, hospitals, banks, universities, etc.
- Should seamlessly support Cross-Device (Cross-User) scenarios through configuration.

## Core Design Principles

**"What to do"** (user defines): 
- Algorithm logic, model architecture, loss computation, optimization strategy

**"When to do it"** (framework handles): 
- Training loops, communication timing, device management, sample counting, batch preprocessing

**Clear separation**: 
- End users shouldn't think about low-level orchestration details

**Focus on innovation**: 
- Users spend time on FL algorithm research, not framework plumbing

## Topology

**Design Goals:**

- **Flexible & Configurable** to support a wide range of topologies
- **Extensible** to custom specialized topologies enabling diverse use-cases
- **Intuitive** to define relationships and communication patterns
- **Scalable** to support large-scale federated learning scenarios

Why?

- Implementing complex topologies often remains complex in existing frameworks
- Potential to simplify and streamline this process

**Core Implementation:**

Support any topology pattern, including but not limited to:

- Centralized: server delegates tasks to clients, clients report results back
- Hierarchical: multi-level aggregation patterns
- Decentralized: P2P communication between clients
- Others: star, ring, etc.

**Future Extensions:**

- Client-driven **centralized** approaches (vs. traditional server-driven patterns)
  - clients may have different schedules, computational availability, or data update frequencies.
  - in cross-silo scenarios (hospitals, banks, etc.), participants may want more control over their participation.
  - clients can engage when it's most beneficial for them rather than being bound to server-imposed schedules.
- Dynamic topology reconfiguration during training?

## Communication

**Design Goals:**

- Configuration-driven protocol selection without requiring code changes
- Extensibility through abstract interfaces to support diverse implementations

**Core Implementation:**

- Built-in implementations for common protocols
  - gRPC
  - MPI
- Flexible support through extensible abstract interface and configuration file

**Future Extensions:**

Communication optimization strategies:

- Model/gradient compression techniques
- Quantization support (int8, float16)
- Federated dropout
- Pruning techniques for sparse updates
- Communication frequency adaptation
- Bandwidth optimization strategies

## Algorithm Support

**Design Goals:**

- Create modular, well-documented algorithm implementations
- Support customization and extension of algorithms

**Core Implementation:**

- Include several built-in implementations for major SOTA algorithms
  - E.g.: FedAvg, FedProx, SCAFFOLD, FedMom, DiLoCo, etc.
- Extensible plugin-based architecture for aggregation strategies to facilitate future asynchronous implementations.
- Initial straggler mitigation support through configurable tolerance mechanisms, including:
  - **Fixed timeouts:** Proceed after predetermined waiting periods.
  - **Threshold-based aggregation:** Proceed after receiving updates from a configurable percentage of clients.

**Future Extensions:**

- Provide more built-in implementations:
  - E.g.: FedOpt (FedAdagrad, FedAdam, FedYogi), FedDyn, FedNova, FedBN, etc.
- More straggler-mitigation techniques:
  - E.g.: OmniLearn and others
- Full support for asynchronous federated learning paradigms.

<!--
## Async-FL Support

**Design Goals:**

- Architecture design should inherently support future asynchronous FL paradigms without structural limitations
- Enable future integration of async-FL techniques through extensible interfaces

**Core Implementation:**

- Base implementation focused on synchronous FL with modular aggregation interfaces
- Initial straggler mitigation support through configurable tolerance mechanisms, including:
  - **Fixed timeouts:** Proceed after predetermined waiting periods.
  - **Threshold-based aggregation:** Proceed after receiving updates from a configurable percentage of clients.
- Extensible plugin-based architecture for aggregation strategies to facilitate future asynchronous implementations.

**Future Extensions:**

- More straggler-mitigation techniques:
  - E.g.: OmniLearn and others
- Full support for asynchronous federated learning paradigms.

-->

## Simulation

**Design Goals:**

- Support for varying scales of deployment

**Core Implementation:**

- Support for single-machine/single-node simulation
- Multi-process execution with GPU support
- Configurable client behavior and network conditions

**Future Extensions:**

- Distributed multi-node/cluster simulation (e.g., Ray, SLURM)
- Heterogeneous simulation with varying device capabilities
- Realistic network condition simulation

## Security & Privacy Capabilities

**Design Goals:**

- Provide modular privacy-enhancing technologies that can be combined as needed
- Support integration with established privacy libraries
- Enable configurable privacy levels based on deployment requirements

**Core Implementation:**

- Differential Privacy
  - Integration with established DP libraries
  - Support for gradient clipping, noising, etc.
- Homomorphic Encryption
  - Integration with established HE libraries

**Future Extensions:**

- Advanced privacy-preserving techniques
  - Masking techniques
  - Secret sharing
  - Secure multi-party computation
- Privacy budget management
- Adaptive privacy mechanisms

## Miscellaneous Considerations and Future Extensions

**Client Selection Strategies:**

- Importance-based participant selection
- Deadline-aware client participation
- Device capability-aware selection
- Reliability/availability-based selection
- Client grouping strategies
- Fairness mechanisms in client selection
