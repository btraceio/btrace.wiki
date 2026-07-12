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

For the stable installation and agent workflow, see the [BTrace Wiki](https://github.com/btraceio/btrace/wiki) and [BTrace 2.2.6 release](https://github.com/btraceio/btrace/releases/tag/v2.2.6).
