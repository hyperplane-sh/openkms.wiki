The OpenKMS server is designed with a modular architecture that emphasizes reliability and maintainability. To
achieve this, we employ a supervisor pattern where each major component of the system is overseen by a dedicated
supervisor.

# My idea of Supervisors

My idea of a supervisor is a thing that oversees a thing/process/component to ensure it is running as expected. If the
thing/process/component fails or behaves unexpectedly, The supervisor takes corrective action, such as restarting the
thing/process/component or alerting an administrator.

In the context of OpenKMS, supervisors are implemented as goroutines that manage the lifecycle of various components
of the system. Each supervisor `MUST` be straightforward, lightweight and focused on a single functionality.

# Abstract Hierarchy

The following diagram illustrates the abstract hierarchy of supervisors and their components in OpenKMS:

```
+------------------+
|     Daemon       |  <-- Top-level supervisor, the main entry-point
+------------------+
          |
          |
+-------------------+
|     Supervisor    |  <-- Functionality-specific supervisor
+-------------------+
          |
          |-----------------------------------------------------
                 |                    |                        |
          +-------------+      +-------------+          +-------------+
          |  Component  |      |  Component  |          |  Component  |  <-- Components make up the functionality
          +-------------+      +-------------+          +-------------+
```

## Daemon

[Code](https://github.com/hyperplane-sh/openkms/blob/master/cmd/daemon/main.go)

The Daemon is the main entry-point of the OpenKMS daemon process. It initializes the necessary configurations,
sets up logging, and acts as the top-level supervisor for the entire OpenKMS server.

## Supervisor

[Code](https://github.com/hyperplane-sh/openkms/tree/master/cmd/daemon/supervisors)

Supervisors are responsible for managing specific functionalities of the OpenKMS server. Each Child Supervisor
oversees a set of components that implement the functionality it is responsible for.

Each supervisor implements
the [Supervisor](https://github.com/hyperplane-sh/openkms/blob/master/cmd/daemon/supervisors/supervisor.go) interface.

## Components

Implementation of the actual functionality of OpenKMS, such as key management, auditing, and API handling. Components
are
managed by their respective Child Supervisors.

# Inter-Supervisor Communication

The goal of inter-supervisor communication (ICS) is to facilitate coordination and information sharing between different
supervisors and their components. Effective communication is essential for maintaining the overall functionality and
reliability of the OpenKMS server.

### What does GO offer to help building ISC?

Go facilitates communication between goroutines primarily using channels, which are built-in typed conduits allowing
data to be safely sent and received between concurrent goroutines. This approach embodies Go's philosophy of "sharing
memory by communicating" rather than "communicating by sharing memory," reducing the need for explicit locks and
synchronization primitives commonly required in other languages.

Channels let one goroutine send a value and another receive it using the channel operator `<-`. Channels can be
unbuffered—requiring the sender and receiver to synchronize at the same instant—or buffered, allowing a fixed number of
values to be queued before blocking further sends. This mechanism is central to patterns like pipelines and worker
pools.

### How does OpenKMS implement ISC?




