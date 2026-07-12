# BTrace

BTrace is a safe, dynamic tracing tool for understanding live Java applications. It instruments a running JVM temporarily, so you can answer a focused question without changing application code or restarting the process.

> **Latest stable release:** [BTrace 2.2.6](https://github.com/btraceio/btrace/releases/tag/v2.2.6).

## Quick start

For the latest stable release, attach a Java probe:

```bash
btrace <PID> MyTrace.java
```

Stable 2.2.x probes use the `org.openjdk.btrace` namespace.

## Choose a workflow

- [Getting Started](https://github.com/btraceio/btrace/wiki) — installation and attach workflow.
- [Documentation](https://github.com/btraceio/btrace/tree/v2.2.6/docs) — guides and reference for the stable release.
- [Troubleshooting](https://github.com/btraceio/btrace/tree/v2.2.6/docs) — attachment, verification, and performance troubleshooting.

## BTrace and JFR

JFR provides continuous, low-overhead history. BTrace can be used alongside JFR for targeted observations while diagnosing a live application.

## Project links

- [Source and releases](https://github.com/btraceio/btrace)
- [Issues](https://github.com/btraceio/btrace/issues)
- [Security policy](https://github.com/btraceio/btrace/security/policy)
