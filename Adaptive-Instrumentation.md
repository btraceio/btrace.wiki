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

See the [stable-release documentation](https://github.com/btraceio/btrace/tree/v2.2.6/docs) for more information on level expressions, events, and sampling.
