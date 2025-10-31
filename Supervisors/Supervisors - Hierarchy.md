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


Supervisors, or their components, may need to communicate with each other to coordinate actions or share information.
The
following sections outline the communication patterns between different levels of the supervisor hierarchy. The
communication
is achieved through channels.



## Daemon to Supervisor Communication

## Supervisor to Daemon Communication

## Supervisor to Supervisor Communication

## Supervisor to Component Communication

## Component to Supervisor Communication

## Component to Component Communication



