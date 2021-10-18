# Out of date

**As of k6 v0.27.0, this document is quite out of date and misleading. We will remove this warning when we update it, or replace it with a link to the new version.**
<hr/>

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
  * A **Collector** *(optional)*.
  * An **Executor**, which wraps:
    * A **Runner**, which spawns:
	  * Any number of **VU**s.
    * Any **VUs** spawned by the **Runner**.
* The **API Server** sits on the side, but has a reference to:
  * The **Engine**.

The Statistics Pipeline
=======================

You could say that the k6's job is to take a script as input, and produce measurements as output. Because this is just as crucial a part of our functionality as the load generation and script execution itself, it deserves its own section.

The pieces of this puzzle are:

* **Sample**

  A Sample belongs to a **metric** (see below), it has a **timestamp**, a **value** (a `float64`) and any number of **tags** (key-value pairs, optional).

  What the **value** (a `float64`) means is defined by the Metric it belongs to, while **tags** can be used for querying the output (eg. looking only at HTTP requests to a certain URL).

* **Metrics**

  Metrics describe a series of samples in terms of:

  **How should it be processed?**

  * **Counter** - Counts something, the value is the sum of all samples.

    Example: `http_reqs` - the number of requests that have been executed.
	
  * **Gauge** - Stores the last sample as the current value of itself.

    Example: `vus` - current number of active VUs.
	
  * **Trend** - Exposes a histogram (min/max/avg/med/percentiles) of its samples.

    Example: `http_req_duration` - durations of completed HTTP requests.
	
  * **Rate** - Tracks how many % of sample values are non-zero.

    Example: `checks` - passed checks emit a 1, failed checks emit a 0.

  **What do sample values represent?**

  * **Default** - Sample values are simply opaque numbers.
  * **Time** - Sample values are times in ms, output is displayed as a timestamp.
  * **Data** - Sample values are a number of bytes, output is in B/KB/MB/GB/etc.

* **Sinks**

  Sinks are k6' way of internally processing samples. They're instantiated for a certain metric the first time a sample tagged with it is received, and there's one type for each value type (Counter, Gauge, Trend, Rate).

  They extract bits of data from their samples (defined by their type), and have two main uses: processing thresholds, and generating the end-of-test summary.

  Do note that Sinks are not storage containers; if they don't need to retain some data, they shouldn't - the Counter only stores the total sum, the Gauge only the last value, etc.

  They also are not concerned with tags at all; if "submetrics" must be created because the user requested a threshold on a subset of values (eg. `http_req_duration{url:http://example.com/}`), the Engine creates separate sinks for these virtual submetrics.

* **Collectors**
  
  While k6 does some limited amount of processing internally, it can't implement the full range of functionality provided by a dedicated time series database, such as InfluxDB.

  Collectors exist to funnel data from k6 into these dedicated data stores.

Samples flow from virtually every part of the codebase until they eventually make their way back to the Engine, which is responsible for routing samples to sinks and the collector, as well as running any thresholds the user may have defined.

(Do not be afraid to add new metrics! When our entire job is to generate data, we can never generate too much.)