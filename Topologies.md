## Core Topologies

| **Topology**             | **Communication Flow**                    | **Coordination Model**   | **Trust Requirements**         | **Fault Tolerance**         | **Primary Use Cases**                                |
| ------------------------ | ----------------------------------------- | ------------------------ | ------------------------------ | --------------------------- | ---------------------------------------------------- |
| **Centralized (Star)**   | Single coordinator ↔ all participants     | Global coordinator       | High trust in central entity   | Single point of failure     | Basic FL, medical consortiums, shared cloud services |
| **Hierarchical (Tree)**  | Child → Parent aggregation through levels | Distributed coordinators | Trust in parent nodes and root | Partial (isolated subtrees) | Large-scale FL, cross-institutional federations      |
| **Decentralized (Mesh)** | Direct peer-to-peer exchanges             | Distributed consensus    | Minimal trust between peers    | High redundancy             | Cross-institutional P2P, blockchain FL               |

## Centralized Variants

| **Variant**       | **Communication Flow**                          | **Coordination Model**  | **Fault Tolerance**     | **Primary Use Cases**              |
| ----------------- | ----------------------------------------------- | ----------------------- | ----------------------- | ---------------------------------- |
| **Server-Driven** | Server → Clients → Server in scheduled rounds   | Server-initiated        | Single point of failure | Traditional FL, scheduled training |
| **Client-Driven** | Clients → Server → Clients on client initiative | Client-initiated        | Single point of failure | Irregular participation schedules  |
| **Multi-Server**  | Load-balanced server cluster ↔ Clients          | Coordinated server pool | Graceful degradation    | Large client populations           |

## Hierarchical Variants

| **Variant**           | **Communication Flow**                        | **Network Structure**                 | **Fault Tolerance**                        | **Primary Use Cases**       |
| --------------------- | --------------------------------------------- | ------------------------------------- | ------------------------------------------ | --------------------------- |
| **Balanced Tree**     | Fixed-path aggregation through uniform levels | Equal branching factor at each level  | Predictable (one subtree lost per failure) | Homogeneous environments    |
| **Unbalanced Tree**   | Variable-path aggregation based on capacity   | Variable branching by node capability | Variable (branch-dependent)                | Heterogeneous environments  |
| **Dynamic Hierarchy** | Adaptive path selection during training       | Self-reorganizing structure           | Self-healing (automatic rerouting)         | Unstable network conditions |

## Decentralized Variants

| **Variant**         | **Communication Flow**                             | **Connectivity Pattern**           | **Primary Use Cases**               |
| ------------------- | -------------------------------------------------- | ---------------------------------- | ----------------------------------- |
| **Full Mesh**       | Every peer directly communicates with all others ↔ | Complete graph                     | Small-scale research, blockchain FL |
| **Partial Mesh**    | Each peer communicates with a fixed subset ↔       | Degree-k graph                     | Institutional federations           |
| **Gossip Protocol** | Peers exchange with randomly selected neighbors ↔  | Dynamic, probabilistic connections | Large-scale FL, high-churn networks |
