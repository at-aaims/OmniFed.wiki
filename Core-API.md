# Core API

The central, modular components that form the backbone of the FLORA framework.

## Engine

Drives the main federated learning loop, orchestrating rounds of training and aggregation.

## Topology

Defines the network structure and communication pathways between nodes.

## Node

An abstraction for a participant in the federated network, such as a _client_ or _server_.

## Communicator

Handles all network interactions, abstracting low-level details behind a clean API. Its **modular design** allows swapping communication backends without changing algorithm code.

**Broadcasting**: A _one-to-all_ operation; distributes information from a single source.

- In **centralized** or **hierarchical** topologies, the server `broadcasts` the global model to all clients, ensuring a consistent start to a training round.
- Can also be used to send _global instructions_, such as starting a new training phase, across any topology.

**Aggregation**: A _many-to-one_ operation; combines updates from multiple clients.

- In a **centralized** topology, `aggregate` combines client updates at the end of each round into a new global model.
- Fundamental for **secure aggregation** protocols, where the server sees _only the combined result_, protecting individual contributions.

**Point-to-Point Messaging**: Direct _one-to-one_ communication via `send` and `receive`.

- The primary communication pattern in **decentralized** topologies for direct, **asynchronous** model exchange between peers.
- Can be used to implement **asynchronous centralized** learning, where clients send updates independently and avoid the need for global synchronization.
- Less critical in **synchronous centralized** systems, where `broadcast` and `aggregate` suffice for the main communication cycle.

**Lifecycle Management**: `setup` and `close` methods for managing a node's connection lifecycle.

## Algorithm

The implementation of the federated learning strategy itself, dictating how clients train and how updates are managed.