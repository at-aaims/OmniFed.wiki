## Design Principles

**Composability over monolithic design**  
    Every major component is encapsulated in its own class. Interfaces are small and well defined, making it easy to extend or replace components.

**Config‑driven execution**  
    Experiments are defined via Hydra YAML configs. Default values provide sensible behavior out of the box, but any parameter can be overridden via command‑line flags. This promotes reproducibility and clarity.

**Research‑friendliness**  
    Hooks let you inject custom logic at many points in the federated learning lifecycle. This makes it easy to implement new algorithms or privacy mechanisms without editing the core engine.

**Backend‑agnostic communication**  
    Communicators abstract away the underlying transport (PyTorch distributed, gRPC, ...). Algorithms and nodes don’t care how data is moved—as long as a communicator supports broadcast and aggregation, it can be plugged in.

**Separation of concerns**  
    Models are separate from algorithms; algorithms are separate from topologies. Data handling lives in DataModules. Each class does one job well, which reduces coupling and bugs.

## Core components

| Component        | Responsibilities                                                                                |
| ---------------- | ----------------------------------------------------------------------------------------------- |
| **Engine**       | Orchestrates experiments: creates topology, spawns Ray nodes, manages rounds, collects metrics. |
| **Topology**     | Defines node arrangement and communication patterns.                                             |
| **Node**         | Represents a single federated participant.                                                       |
| **Communicator** | Abstracts communication primitives between nodes.                                               |
| **Algorithm**    | Implements federated logic (e.g., FedAvg, FedProx, ...); provides lifecycle hooks.              |

### Interactions at a Glance

1. **Initialization:** `main.py` uses Hydra to parse the config and instantiate an `Engine`.
2. **Topology creation:** The Engine asks the topology to `configure_nodes`, which returns a list of node configs (IDs, algorithms, models, data, communicators).
3. **Node startup:** The Engine spawns Ray actors for each node with its config, then calls their `setup` methods.
4. **Training rounds:** For each global round:
    - The Engine triggers each node’s `round_exec`, which performs local training via the algorithm’s logic.
    - Communicators handle broadcast of global model parameters and aggregation of local updates.
    - The Engine gathers metrics from nodes and can perform evaluation or early stopping.
5. **Termination:** After all rounds complete, communicators are closed and Ray actors shut down. Metrics can be stored or returned to the caller.

### Extending the Architecture

- **New algorithm?** Create a subclass of `BaseAlgorithm` and implement the `_train_step` and `_aggregate` hooks.

- **New topology?** Subclass `BaseTopology` and implement `configure_nodes` to return node configurations and communicators.
