# `btracer`

`btracer` launches an application with a pre-compiled BTrace probe. Use it when the probe must be active from application startup.

```bash
btracer [options] <script.class> <java-app-and-args>
```

Examples:

```bash
btracec MyTrace.java
btracer MyTrace.class java -jar myapp.jar
btracer MyTrace.class java -cp app.jar com.example.Main arg1
```

Run `btracer -h` for the options supported by the installed distribution. See the [BTrace Wiki](https://github.com/btraceio/btrace/wiki) and [BTrace 2.2.6 release](https://github.com/btraceio/btrace/releases/tag/v2.2.6) for stable distribution details.
