k6 is a massive codebase that can be quite intimidating to a newcomer. But fret not! This helpful guide should tell you everything you need to know to go from zero to hacking away at engine internals.

Moving Parts
============

k6 consists of a couple of big, moving parts that interact with each other in different ways.

* **VUs**

  VU stands for Virtual User, and k6 is designed around the metaphor of "virtual users" performing certain actions. In more concrete terms, a VU is the lowest grain of concurrency in the system, and is what actually (synchronously) runs scripts. 1 VU = 1 JS VM, etc.

* **Runner**

  A Runner's job is to spawn VUs. That's it.

  It takes a script, precomputes as much as possible (pre-parsing an AST, loading static files into memory, etc.), and then exposes a function called `NewVU()` to create usable VUs out of it.

* **Executor**

  An Executor's job is to wrap a Runner and schedule VUs.

  The reason Executors exist is to decouple *where* VUs are scheduled from *how* - the default executor runs VUs locally, but the same interface can be used to command a cluster or a test running in the cloud.

* **Collector**

  A Collector collects samples and funnels them elsewhere (eg. to an InfluxDB instance).

* **Engine**

  The Engine is the central coordinating point for most of k6. It doesn't (and shouldn't) do much heavy lifting itself, but rather act as a coordinating entity for other subsystems.

  The most important duty the Engine performs itself is to process samples and funnel them from Runners to Collectors.
  
  (The name is a remnant from when the Engine and Executor were one and the same, and the engine was more directly in charge of powering the system.)

* **API Server**

  The API server exposes a REST API, that can be used for remote control of a running test.

When put together, it forms a hierarchy as follows:

* The **Engine** wraps:
  * A **Collector** *(optional)*
  * An **Executor**, which wraps:
    * A **Runner**, which spawns:
	  * Any number of **VU**s
* The **API Server** sits on the side, but has a reference to:
  * The **Engine**
