### Does Failsafe create threads internally?

Failsafe requires the use of separate threads for async executions and performing `Timeout` checks. You can supply your own `Scheduler`, `ExecutorService`, or `ScheduledExecutorService` to use via `FailsafeExecutor.with`. Configured executors must have a core pool size or parallelism of at least 2 in order for `Timeout`s to work. By default, if none is supplied, Failsafe will use the `ForkJoinPool.commonPool` for performing async executions.

If no executor is configured and the `ForkJoinPool.commonPool` has a parallelism of 1 (which occurs when the number of processors is <= 2), Failsafe will create and use an internal `ForkJoinPool` with a parallelism of 2 instead. This is necessary since Failsafe needs to support concurrent execution and `Timeout` checks. This `ForkJoinPool` will only be created if needed, and is shared across all Failsafe instances that don't configure an executor.

For scheduled tasks, such as retries or timeouts that occur after a delay, a `ScheduledExecutorService` must be configured, else Failsafe with create and use a single threaded `ScheduledExecutorService` internally. This executor will only be created if needed, and is shared across all Failsafe instances that don't configure a scheduler.

### Why is `CircuitBreakerOpenException` not being retried?

It's common to use a `RetryPolicy` and a `CircuitBreaker` together. When you do, you may want to make sure that the `RetryPolicy` is configured to retry when `CircuitBreakerOpenException` is thrown.

By default, a `RetryPolicy` will retry on all `Exception` types. But if you configure it to retry on more specific exception types or conditions, then it may not recognize a `CircuitBreakerOpenException` as a failure and may not retry. Ex:

```java
// Only handles ConnectException, not CircuitBreakerOpenException
retryPolicy.handle(ConnectException.class);
```

If you have specific failure handling configuration and also want to handle `CircuitBreakerOpenException`, be sure to configure it.