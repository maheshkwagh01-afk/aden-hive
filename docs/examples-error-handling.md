# Error Handling and Recovery Examples

This guide demonstrates best practices for implementing error recovery and fallback mechanisms in Aden agents.

## Overview

Robust agents need to handle errors gracefully. This document provides practical examples of error recovery patterns.

## 1. Automatic Retry with Exponential Backoff

```python
from aden_framework import Agent, Task
import time

class RetryableTask(Task):
    max_retries = 3
    base_delay = 1
    
    def execute_with_retry(self):
        for attempt in range(self.max_retries):
            try:
                return self.execute()
            except Exception as e:
                if attempt < self.max_retries - 1:
                    delay = self.base_delay * (2 ** attempt)
                    print(f"Attempt {attempt + 1} failed. Retrying in {delay}s...")
                    time.sleep(delay)
                else:
                    raise
```

## 2. Fallback Strategies

```python
class FallbackTask(Task):
    def execute(self):
        try:
            return self.primary_strategy()
        except Exception as primary_error:
            print(f"Primary strategy failed: {primary_error}")
            try:
                return self.fallback_strategy()
            except Exception as fallback_error:
                print(f"Fallback also failed: {fallback_error}")
                return self.default_response()
    
    def primary_strategy(self):
        # Preferred approach
        pass
    
    def fallback_strategy(self):
        # Secondary approach
        pass
    
    def default_response(self):
        # Safe default
        return {"status": "error", "message": "Service unavailable"}
```

## 3. Circuit Breaker Pattern

```python
from enum import Enum
from datetime import datetime, timedelta

class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CircuitBreaker:
    def __init__(self, failure_threshold=5, timeout=60):
        self.failure_count = 0
        self.failure_threshold = failure_threshold
        self.timeout = timeout
        self.state = CircuitState.CLOSED
        self.last_failure_time = None
    
    def call(self, func, *args, **kwargs):
        if self.state == CircuitState.OPEN:
            if datetime.now() > self.last_failure_time + timedelta(seconds=self.timeout):
                self.state = CircuitState.HALF_OPEN
            else:
                raise Exception("Circuit breaker is OPEN")
        
        try:
            result = func(*args, **kwargs)
            self._on_success()
            return result
        except Exception as e:
            self._on_failure()
            raise
    
    def _on_success(self):
        self.failure_count = 0
        self.state = CircuitState.CLOSED
    
    def _on_failure(self):
        self.failure_count += 1
        self.last_failure_time = datetime.now()
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN
```

## 4. Timeout Handling

```python
import signal

class TimeoutError(Exception):
    pass

def timeout_handler(signum, frame):
    raise TimeoutError("Operation timed out")

class TimeoutTask(Task):
    def execute(self, timeout_seconds=30):
        signal.signal(signal.SIGALRM, timeout_handler)
        signal.alarm(timeout_seconds)
        
        try:
            return self.long_running_operation()
        except TimeoutError:
            print("Operation timed out. Executing fallback...")
            return self.handle_timeout()
        finally:
            signal.alarm(0)  # Cancel the alarm
```

## Best Practices

1. **Always have a fallback**: Never let an agent get stuck
2. **Log errors**: Track failures for debugging and monitoring
3. **Set timeouts**: Prevent infinite waiting
4. **Graceful degradation**: Return partial results if full success isn't possible
5. **Circuit breakers**: Prevent cascading failures
6. **Exponential backoff**: Avoid overwhelming services with rapid retries

## Further Reading

- [Resilience Patterns](https://en.wikipedia.org/wiki/Resilience_(network))
- [Circuit Breaker Pattern](https://en.wikipedia.org/wiki/Circuit_breaker_pattern)
