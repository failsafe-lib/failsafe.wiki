## Failsafe vs Hystrix

Failsafe is intended to be lightweight and to blend as seamlessly into your code as possible while Hystrix appears a bit more imposing but offers many more features as a result, such as response caching, request collapsing and threadpool management. Generally, Hystrix is more oriented around the execution of remote requests and offers features around that, while Failsafe is more general purpose for handling any type of execution failure. To highlight a few differences:

* Executable logic can be passed through Failsafe as simple lambda expressions or method references. In Hystrix, your executable logic needs to be placed in a HystrixCommand implementation.
* Failsafe supports [retries](https://github.com/jhalterman/failsafe#retries) in addition to circuit breakers.
* Asynchronous executions in failsafe are performed on a user supplied ThreadPool / Scheduler. In Hystrix, asynchronous commands are executed on internally managed thread pools for particular dependencies.
* In Failsafe, asynchronous Failsafe executions can be observed via the listeners API and return [FailsafeFuture](http://jodah.net/failsafe/javadoc/net/jodah/failsafe/FailsafeFuture.html). In Hystrix, asynchronous executions can be [observed](http://netflix.github.io/Hystrix/javadoc/com/netflix/hystrix/HystrixCommand.html#observe--) using RxJava [Observables](http://reactivex.io/RxJava/javadoc/rx/Observable.html).
* Failsafe circuit breakers support execution timeouts and configurable success thresholds (Hystrix only performs a single execution when in half-open state to determine whether to close a circuit).
* Failsafe circuit breakers can be shared across different executions against the same component (such as a web service), so that if a failure occurs, all executions against that component will be halted by the circuit breaker.
* Failsafe circuit breakers can be used and operated as [standalone](https://github.com/jhalterman/failsafe#standalone-usage) constructs.
* Both Failsafe and Hystrix support execution fallbacks

Reference: https://github.com/Netflix/Hystrix/wiki/How-it-Works