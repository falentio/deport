# Local Application Routing

This context describes locally managed development applications and the resources that make them reachable through stable names and shared endpoints.

## Language

**Application**:
A durable, user-owned definition of a local development application, including how it should launch and which routes it desires. It is created with exactly one Instance.
_Avoid_: App process, service instance

**Instance**:
The single persistent runtime identity of an Application. It survives client disconnection and individual Executions until explicitly removed.
_Avoid_: Run, container

**Execution**:
One attempted lifetime of an Instance's foreground main process, from launch through exit, stop, or launch failure. An Instance retains a record of each Execution.
_Avoid_: Instance, run

**Instance State**:
The current lifecycle condition of an Instance: Created, Running, Degraded, Exited, Stopped, or Failed. Starting, Restarting, and Stopping describe transitions between those stable states.
_Avoid_: Process state, route state

**Owner**:
The local operating-system principal that owns an Application and all of its runtime resources. Ownership is inherited and cannot vary among those descendants.
_Avoid_: Account, tenant

**Route Specification**:
An Application's desired hostname binding. It expresses stable intent without claiming the hostname while the Application is stopped.
_Avoid_: Active route, route lease

**Route Lease**:
An exclusive, active claim on a hostname in the system-wide namespace, held by a Running, Degraded, or Restarting Instance. The desired set is acquired atomically for startup, but an individual lease may later be displaced by forced takeover; all remaining leases are released when the Instance becomes Exited, Stopped, or Failed.
_Avoid_: Route specification, reservation

**Static Route**:
A persistent, user-owned hostname mapping to an unmanaged local HTTP endpoint, with no Application, Instance, or Execution. Forced takeover displaces its active claim without deleting its configuration.
_Avoid_: Alias, container route

**Exposure**:
A reachable endpoint for an active target. Local routes, LAN publication, Tailscale Serve or Funnel, and ngrok are Exposure variants with shared ownership and cleanup rules.
_Avoid_: Route for every exposure type, tunnel for local routes

**Target**:
The local HTTP endpoint made reachable by an Exposure. A managed Target is the stable endpoint of an Instance; an unmanaged Target belongs to a Static Route.
_Avoid_: Exposure, route

**Client Session**:
An authenticated interaction with the Daemon that issues commands or carries streams without owning Application resource lifetime.
_Avoid_: Application session, run owner

**Daemon**:
The sole authority that records and changes Applications, Instances, Executions, Routes, Targets, and Exposures for the machine.
_Avoid_: CLI, route file
