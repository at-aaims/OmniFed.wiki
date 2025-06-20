### Core Topologies

| **Topology**           | **Communication Flow**                | **Coordination Model**  | **Synchronization**                                  | **Trust Requirements**                                       | **Fault Tolerance**                 | **Primary Use Cases**                                                     |
| ---------------------- | ------------------------------------- | ----------------------- | ---------------------------------------------------- | ------------------------------------------------------------ | ----------------------------------- | ------------------------------------------------------------------------- |
| *Centralized (Star)*   | Server ↔ Clients                      | Global coordinator      | Default **sync** (async variants possible)           | High trust in central server                                 | Single point of failure             | Healthcare federations, shared cloud services, **cross-device mobile FL** |
| *Hierarchical (Tree)*  | Clients ↔ Aggregator(s) ↔ Root server | Multi-level aggregators | **Typical sync** (pipelined or hybrid async options) | Trust in intermediate and root nodes                         | Partial failure (isolated subtrees) | Institutional federations, large-scale FL deployments                     |
| *Decentralized (Mesh)* | Peer ↔ Peer                           | Distributed consensus   | **Async**                                            | Peer-level assurances (e.g., consensus / secure aggregation) | High redundancy                     | Blockchain FL, P2P collaboration, ad-hoc sensor networks                  |

---

### Centralized Variants

| **Variant**     | **Communication Flow**              | **Coordination Model**                             | **Synchronization**      | **Trust Requirements**             | **Fault Tolerance**                                                            | **Primary Use Cases**                                      |
| --------------- | ----------------------------------- | -------------------------------------------------- | ------------------------ | ---------------------------------- | ------------------------------------------------------------------------------ | ---------------------------------------------------------- |
| *Server-Driven* | Server ↔ Clients in fixed rounds    | Server-initiated orchestration                     | **Sync** (round-based)   | High trust in central server       | Single point of failure                                                        | Cloud-hosted cross-silo FL, **cross-device smartphone FL** |
| *Client-Driven* | Clients ↔ Server on client triggers | Client-initiated orchestration                     | **Async** (event-driven) | High trust in central server       | Single point of failure, though brief outages can be masked by local buffering | Mobile/edge FL with irregular participation                |
| *Multi-Server*  | Clients ↔ Coordinated server pool   | Coordinated aggregator pool (sharded / replicated) | **Sync** or **Hybrid**   | Trust split across aggregator pool | Graceful degradation (fail-over ready)                                         | Massive cross-device or federated IoT environments         |

---

### Hierarchical Variants

| **Variant**         | **Communication Flow**                             | **Coordination Model**     | **Network Structure**            | **Synchronization** | **Fault Tolerance**                         | **Primary Use Cases**                                 |
| ------------------- | -------------------------------------------------- | -------------------------- | -------------------------------- | ------------------- | ------------------------------------------- | ----------------------------------------------------- |
| *Balanced Tree*     | Clients ↔ Fixed parent ↔ Server                    | Uniform-level aggregation  | Uniform branching factor         | **Sync**            | Predictable scope (one subtree per failure) | Homogeneous datacenter clusters                       |
| *Unbalanced Tree*   | Clients ↔ Adaptive parent ↔ Server                 | Capacity-aware aggregation | Variable branching by capability | **Sync**            | Variable (branch-dependent)                 | Heterogeneous institutions (e.g., academic alliances) |
| *Dynamic Hierarchy* | Clients dynamically **re-assign** to new parent(s) | Self-organizing hierarchy  | Auto-reconfiguring topology      | **Hybrid**          | Self-healing (automatic rerouting)          | Volatile edge networks, decentralized mesh overlays   |

---

### Decentralized Variants

| **Variant**       | **Communication Flow**                    | **Coordination Model**            | **Synchronization** | **Fault Tolerance**                           | **Primary Use Cases**                           |
| ----------------- | ----------------------------------------- | --------------------------------- | ------------------- | --------------------------------------------- | ----------------------------------------------- |
| *Full Mesh*       | Each peer ↔ every other peer (all-to-all) | Fully decentralized consensus     | **Async**           | Resilient but scalability-limited<sup>1</sup> | Academic research, secure blockchain FL         |
| *Partial Mesh*    | Each peer ↔ *k* neighbors (fixed subset)  | Local consensus protocols         | **Async**           | Redundant; tolerates partial loss<sup>2</sup> | Institutional P2P learning (e.g., consortia FL) |
| *Gossip Protocol* | Peers randomly ↔ other peers per round    | Probabilistic distributed control | **Async**           | High resilience via stochastic redundancy     | Large-scale FL (mobile, sensor networks)        |

**Footnotes:**

- <sup>1</sup>Full Mesh: Requires **O(n²)** links; practical scale tops out at **a few hundred** peers.
- <sup>2</sup>Partial Mesh: Resilience increases with chosen neighbor count *k* and overall network diameter.
