# BTrace 3.0

BTrace is a safe, dynamic tracing tool for understanding live Java applications. It instruments a running JVM temporarily, so you can answer a focused question without changing application code or restarting the process.

> BTrace 3.0 runs on Java 8–25+. Running against a JVM older than Java 17 is deprecated and will be unsupported in BTrace 4.0.

## Quick start

For a fast one-off probe, use JBang:

```bash
jbang btrace@btraceio -n 'com.example.OrderService::* @return if duration>200ms { print method, duration }' <PID>
```

Or attach a Java probe:

```bash
btrace <PID> MyTrace.java
```

The compiler auto-imports the flat DSL and annotation packages for ordinary probes. The current namespace is `io.btrace`; old compiled probes using `org.openjdk.btrace` are migrated transparently when loaded.

## Choose a workflow

- [Getting Started](https://github.com/btraceio/btrace/blob/develop/docs/GettingStarted.md) — install, attach, JBang, agent, launcher, and containers.
- [Oneliner Guide](https://github.com/btraceio/btrace/blob/develop/docs/OnelinerGuide.md) — filters, locations, actions, and practical examples.
- [BTrace Tutorial](https://github.com/btraceio/btrace/blob/develop/docs/BTraceTutorial.md) — scripts, flat DSL, extensions, JFR, and advanced workflows.
- [Quick Reference](https://github.com/btraceio/btrace/blob/develop/docs/QuickReference.md) — commands, annotations, utilities, and properties.
- [Troubleshooting](https://github.com/btraceio/btrace/blob/develop/docs/Troubleshooting.md) — attachment, verification, permissions, compatibility, and performance.
- [2.x → 3.0 Migration](https://github.com/btraceio/btrace/blob/develop/docs/Migration-2.x-to-3.0.md) — package, artifact, and runtime migration notes.

## BTrace and JFR

JFR provides continuous, low-overhead history. BTrace adds targeted, on-demand probes and can contribute custom events to a wider JFR recording. See [Advanced: JFR Integration](https://github.com/btraceio/btrace/blob/develop/docs/GettingStarted.md#advanced-jfr-integration).

## Project links

- [Source and releases](https://github.com/btraceio/btrace)
- [Issues](https://github.com/btraceio/btrace/issues)
- [Security policy](https://github.com/btraceio/btrace/blob/develop/SECURITY.md)
