### Why is my `CircuitBreakerOpenException` not being retried?

It's common to use a `RetryPolicy` and a `CircuitBreaker` together. When you do, you may want to make sure that the `RetryPolicy` is configured to retry when `CircuitBreakerOpenException` is thrown.

By default, a `RetryPolicy` will retry on all `Exception` types. But if you configure it to retry on more specific exception types or conditions, then it may not recognize a `CircuitBreakerOpenException` as a failure and may not retry. Ex:

```java
// Only handles ConnectException, not CircuitBreakerOpenException
retryPolicy.handle(ConnectException.class);
```

If you have specific failure handling configuration and also want to handle `CircuitBreakerOpenException`, be sure to configure it.