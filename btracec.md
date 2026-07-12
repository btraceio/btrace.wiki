# `btracec`

`btracec` compiles and verifies a Java BTrace probe into a class file for startup-agent or launcher use.

```bash
btracec [-cp <classpath>] [-d <directory>] <script.java> [...]
```

Examples:

```bash
btracec MyTrace.java
btracec -d build/probes MyTrace.java
```

For the current installation and agent workflow, see [Getting Started](https://github.com/btraceio/btrace/blob/develop/docs/GettingStarted.md#java-agent-mode-pre-compiled-scripts) and the [`btracec` Quick Reference](https://github.com/btraceio/btrace/blob/develop/docs/QuickReference.md#btracec).
