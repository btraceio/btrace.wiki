# Adaptive instrumentation

BTrace can gate probe handlers by instrumentation level. This lets a probe stay lightweight by default and enable more detailed handlers only when needed.

## Define levels

Use `enableAt = @Level(...)` on `@OnMethod`:

```java
@OnMethod(clazz = "com.example.Service", enableAt = @Level("=0"))
public static void lightHandler() {
  count();
}

@OnMethod(clazz = "com.example.Service", enableAt = @Level(">=1"))
public static void detailedHandler() {
  println(method);
}
```

## Change the active level

Handlers can call:

```java
BTraceUtils.setInstrumentationLevel(1);
int current = BTraceUtils.getInstrumentationLevel();
```

The [Quick Reference](https://github.com/btraceio/btrace/blob/develop/docs/QuickReference.md#level) documents level expressions. The [BTrace Tutorial](https://github.com/btraceio/btrace/blob/develop/docs/BTraceTutorial.md#lesson-9---instrumentation-levels) shows how to combine levels with events and sampling.
