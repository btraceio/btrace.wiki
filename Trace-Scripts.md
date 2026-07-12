# Trace scripts

A trace script defines where BTrace instruments a target JVM and what it should report. Scripts are ordinary Java source with BTrace annotations, or short [flat-DSL oneliners](https://github.com/btraceio/btrace/blob/develop/docs/OnelinerGuide.md).

## Classic Java probe

```java
@BTrace
public class SlowMethods {
  @OnMethod(clazz = "com.example.OrderService", method = "*")
  public static void onEntry(@ProbeMethodName String method) {
    println(method);
  }
}
```

BTrace 3.0 uses `io.btrace` packages. In most scripts, imports are injected automatically; explicit imports are useful when using APIs outside the flat DSL.

## Probe locations

Common locations include method entry, return, error, calls, field access, timers, and lifecycle events. The [Quick Reference](https://github.com/btraceio/btrace/blob/develop/docs/QuickReference.md) lists the supported annotations and arguments.

## Safety and overhead

BTrace verifies probes before submission and restricts what injected code can do. Keep probes narrow, prefer thresholds and sampling on hot paths, and detach when the question is answered. See [Performance](https://github.com/btraceio/btrace/blob/develop/docs/FAQ.md#whats-the-performance-impact-of-btrace) and [Troubleshooting](https://github.com/btraceio/btrace/blob/develop/docs/Troubleshooting.md).

For syntax, examples, and migration guidance, use the maintained [BTrace Tutorial](https://github.com/btraceio/btrace/blob/develop/docs/BTraceTutorial.md).
