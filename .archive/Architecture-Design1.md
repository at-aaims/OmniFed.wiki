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

## Communication

**Design Goals:**

- Configuration-driven protocol selection without requiring code changes
- Extensibility through abstract interfaces to support diverse implementations

**Core Implementation:**

- Built-in implementations for common protocols
  - MPI
  - gRPC
- Flexible support through extensible abstract interface and configuration file

## Algorithm Support

**Design Goals:**

- Create modular, well-documented algorithm implementations
- Support customization and extension of algorithms

**Core Implementation:**

- Include several built-in implementations for major SOTA algorithms
  - E.g.: FedAvg, FedProx, SCAFFOLD, FedMom, DiLoCo, etc.
- Extensible plugin-based architecture for aggregation strategies to facilitate future asynchronous implementations.

---

**Design Goals:**

- Support for varying scales of deployment

**Core Implementation:**

- Support for single-machine/single-node simulation
- Multi-process execution with GPU support

- Distributed multi-node/cluster simulation leveraging Ray
- Heterogeneous simulation with varying device capabilities
- Realistic network condition simulation
