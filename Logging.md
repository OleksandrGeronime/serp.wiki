# Logging

SERP uses one logger across framework code, services, external adapters, HMIs, and native Swift/Kotlin layers. A product should not add a parallel logger, private rotation scheme, or direct `print`/`NSLog`/`android.util.Log` path.

## Calls

| Code | API |
|---|---|
| C++ | `serp::logInfo() << ...`, `logWarn`, `logError`, `serp::logMessage(level, tag, text)` |
| Swift target | `SerpLog.info("tag", "text")` and matching levels |
| Kotlin target | `SerpLog.info("tag") { "text" }` and matching levels |
| C / Objective-C | `serp_log(SERP_LOG_INFO, "tag", "text")` from `serp/logger/LogC.h` |

Use `serp::logEnabled`, `serp_log_enabled`, or the lazy Swift/Kotlin message forms before constructing expensive debug output.

## Levels

`fatal`, `error`, `warn`, `info`, `debug`, `verbose`; strategies also support `off`.

- failures and surprises: `error`/`warn`;
- lifecycle and user-visible decisions: `info`;
- diagnostic detail and framework call tracing: `debug`;
- per-packet/per-tick chatter: `verbose`.

The logger applies two limits:

1. `SERP_LOG_MAX_LEVEL`, fixed when the SDK is built. Dev SDKs default to `verbose`; release profiles default to `info`.
2. Each strategy's runtime minimum level. It may be changed but can never exceed the SDK ceiling.

`SERP_LOG_LEVEL` overrides a valid configured runtime level. Otherwise deployment/target configuration wins, then the build default (`debug`, or `info` with `NDEBUG`).

## Strategies

Use the public factories rather than internal strategy classes:

```cpp
serp::logger::addStrategy(serp::createConsoleLogStrategy());

serp::FileLogConfig file;
file.path = "/var/log/my-product";
file.fileNamePrefix = "app";
file.maxFileSize = 10 * 1024 * 1024;
file.maxRotatedFiles = 5;
serp::logger::addStrategy(serp::createFileLogStrategy(file));
```

Change all registered strategy levels with `serp::logger::setLevel`; query with `level()`/`maxLevel()`. C and native bridges expose the same controls.

File size/count can change at runtime through `serp::logger::setFileLimits` and the C/native equivalents. Lowering the count deletes excess oldest rotated files immediately.

## Generated processes and targets

Generated host processes register console and rotating file strategies. Native product targets lazily initialize the same C++ logger and route Swift/Kotlin calls into it. Platform target configuration supports level, maximum size, file count, and console enablement; environment overrides remain available for engineering builds.

The product-target log directory is platform appropriate (for example the iOS app container or Android files directory) and is exposed by generated bridge helpers/scripts.

## Framework trace

Method entry and inter-thread call/response/property/notification traces are `debug`, not `info`. Field `info` logs therefore retain product decisions without being displaced by high-volume framework traffic.

## Related pages

- [Product Targets](Product-Targets)
- [Runtime & Debug Tools](Runtime-and-Debug-Tools)
- [AI-Driven Development](AI-Driven-Development)
