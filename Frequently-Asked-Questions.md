### Does Failsafe create threads internally?

Failsafe requires the use of separate threads for async executions and performing `Timeout` checks. You can supply your own `Scheduler`, `ExecutorService`, or `ScheduledExecutorService` to use via `FailsafeExecutor.with`. Configured executors must have a core pool size or parallelism of at least 2 in order for `Timeout`s to work. By default, if none is supplied, Failsafe will use the `ForkJoinPool.commonPool` for performing async executions.

If no executor is configured and the `ForkJoinPool.commonPool` has a parallelism of 1 (which occurs when the number of processors is <= 2), Failsafe will create and use an internal `ForkJoinPool` with a parallelism of 2 instead. This is necessary since Failsafe needs to support concurrent execution and `Timeout` checks. This `ForkJoinPool` will only be created if needed, and is shared across all Failsafe instances that don't configure an executor.

For scheduled tasks, such as retries or timeouts that occur after a delay, a `ScheduledExecutorService` must be configured, else Failsafe with create and use a single threaded `ScheduledExecutorService` internally. This executor will only be created if needed, and is shared across all Failsafe instances that don't configure a scheduler.

### Why is `TimeoutExceededException` not being handled?

It's common to use a `RetryPolicy` or `Fallback` together with a `Timeout`:

```java
Failsafe.with(fallback, retryPolicy, timeout).get(this::connect);
```

When you do, you may want to make sure that the `RetryPolicy` or `Fallback` are configured to handle `TimeoutExceededException`.

By default, a policy will handle all `Exception` types. But if you configure specific [result or failure handlers][FailurePolicy], then it may not recognize a `TimeoutExceededException` as a failure and may not handle it. Ex:

```java
// Only handles ConnectException, not CircuitBreakerOpenException
retryPolicy.handle(ConnectException.class);
```

If you have specific failure handling configuration and also want to handle `TimeoutExceededException`, be sure to configure it.

### Why is `CircuitBreakerOpenException` not being handled?

As with `TimeoutExceededException` described above, if you configure specific [result or failure handlers][FailurePolicy] you may need to ensure that `CircuitBreakerOpenException` is configured to be handled.

[FailurePolicy]: https://jodah.net/failsafe/javadoc/net/jodah/failsafe/FailurePolicy.html