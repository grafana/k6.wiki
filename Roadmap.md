This is the roadmap that Load Impact k6 developers are focused on for 2018. Release dates for any specific milestone in this roadmap will be decided as we get closer to completing the milestone. Priorities might change depending on several factors, not the least being feedback from the k6 community.

# 2018
* v1.0.0
  * \>90% test coverage
  * Fix known bugs
  * Benchmarking & performance understanding ([issue #540](https://github.com/loadimpact/k6/issues/540))
  * Improve docs
    * Explain how tests are executed, the difference between a closed and open system model, and the relation between VUs, duration, iterations ([issue #551](https://github.com/loadimpact/k6/issues/551))
    * API docs for `k6/metrics` module ([issue #535](https://github.com/loadimpact/k6/issues/535))
    * Improve options docs ([issue #538](https://github.com/loadimpact/k6/issues/538))
    * Document all environment variable options ([issue #373](https://github.com/loadimpact/k6/issues/373))
    * Document archives functionality ([issue #546](https://github.com/loadimpact/k6/issues/546))
  * Features
    * ~~Binary files~~ ([#524](https://github.com/loadimpact/k6/pull/524))
    * ~~Multipart uploads~~ ([#524](https://github.com/loadimpact/k6/pull/524))
    * ~~Setup/Teardown~~ (with cloud support) ([#457](https://github.com/loadimpact/k6/pull/457), [issue #539](https://github.com/loadimpact/k6/issues/539))
    * IP tag for requests ([issue #509](https://github.com/loadimpact/k6/issues/509))
    * ~~Digest auth~~ ([#533](https://github.com/loadimpact/k6/pull/533))
    * NTLM auth ([issue #493](https://github.com/loadimpact/k6/issues/493))
    * Test wide tags ([issue #461](https://github.com/loadimpact/k6/issues/461))
    * ~~Configurable default tags~~ ([#525](https://github.com/loadimpact/k6/pull/525))
* Arrival-rate based execution ([issue #550](https://github.com/loadimpact/k6/issues/550))
* gRPC protocol support ([issue #441](https://github.com/loadimpact/k6/issues/441))
* Multiple NIC support ([issue #476](https://github.com/loadimpact/k6/issues/476))
* Clustered execution ([issue #140](https://github.com/loadimpact/k6/issues/140))