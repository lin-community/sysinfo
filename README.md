English | [简体中文](README.zh-CN.md)

# sysinfo

Zero-dependency, 100% pure-Lin cross-platform system information library for [Lin](https://github.com/linlang-dev/lin) (`>=0.22.0`).

Provides:

- **Pure Sans-IO OS parsers** (`ParseLinuxMemInfo`, `ParseLinuxLoadAvg`, `ParseLinuxCpuInfo`, `ParseLinuxProcStatus`, `ParseLinuxUptime`, `ParseMacosSysctlBatch`, `ParseMacosVmStat`, `ParseMacosPsTable`, `ParseMacosLoadAvg`, `ParseMacosBootTimeSec`, `ParseMacosSwapUsage`, `ParseWindowsCimKeyValues`) usable and testable on every target including `wasm32` and `js`.
- **Real cross-platform native collection** with zero `unsafe`, zero FFI, and zero shell invocation:
  - **Linux**: bounded `/proc` reads (`/proc/meminfo`, `/proc/loadavg`, `/proc/cpuinfo`, `/proc/uptime`, `/proc/self/status`, numeric `/proc/<pid>` process count).
  - **macOS**: direct argv-only queries to `/usr/sbin/sysctl`, `/usr/bin/vm_stat`, and `/bin/ps` for real hostname, CPU cores/model, load averages, uptime, RAM/swap usage, process count, and current process PID/RSS/threads.
  - **Windows**: direct argv-only PowerShell CIM (`Get-CimInstance`) query with clean partial fallback when unavailable.
- **Bounded parsing & strict validation**: strict byte-size caps, embedded-NUL rejection, CRLF/LF tolerance, and checked integer/unit arithmetic (no silent overflow).
- **Provider abstraction** (`SysInfoProvider`, `NativeSysInfoProvider`, `MockSysInfoProvider`) for clean dependency injection and deterministic testing.

## Requirements

- Lin `>= 0.22.0`
- Zero external dependencies

## Quick Start

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/sysinfo" = "0.1.2"
```

Collect a host snapshot or inject a mock provider:

```lin
import sysinfo

let snap = sysinfo.CollectSnapshot()
println(snap.host.os + "/" + snap.host.arch + " host=" + snap.host.hostname)
println("cores=" + snap.cpu.logicalCores.ToString() + " used=" + snap.memory.usedBytes.ToString())

let provider: dyn sysinfo.SysInfoProvider = sysinfo.NativeSysInfoProvider.New()
let viaTrait = provider.Collect()
println("pid=" + viaTrait.process.pid.ToString())

let mock: dyn sysinfo.SysInfoProvider = sysinfo.MockSysInfoProvider.New(snap)
let deterministic = mock.Collect()
println("uptime=" + deterministic.host.uptimeSec.ToString())
```

Parse Linux `/proc` payloads directly on any platform:

```lin
import sysinfo

let mem = try sysinfo.ParseLinuxMemInfo("MemTotal: 16384256 kB\nMemAvailable: 10485760 kB\n")
let loads = try sysinfo.ParseLinuxLoadAvg("0.42 0.37 0.28 2/412 12345\n")
let cpu = try sysinfo.ParseLinuxCpuInfo("processor\t: 0\nmodel name\t: Example CPU\n")
let proc = try sysinfo.ParseLinuxProcStatus("Name:\tapp\nPid:\t42\nVmRSS:\t32768 kB\nThreads:\t4\n")
let uptimeSec = try sysinfo.ParseLinuxUptime("12345.67 98765.43\n")
```

## Public API

- **Errors**: `SysInfoErrorKind` (`Unsupported`, `Parse`, `LimitExceeded`, `Io`), `SysInfoError`
- **Snapshots**: `HostInfo`, `MemoryInfo`, `CpuInfo`, `ProcessInfo`, `SystemSnapshot`
- **Parsers**: `ParseLinuxMemInfo`, `ParseLinuxLoadAvg`, `ParseLinuxCpuInfo`, `ParseLinuxProcStatus`, `ParseLinuxUptime`, `ParseMacosSysctlBatch`, `ParseMacosVmStat`, `ParseMacosPsTable`, `ParseMacosLoadAvg`, `ParseMacosBootTimeSec`, `ParseMacosSwapUsage`, `ParseWindowsCimKeyValues`
- **Providers**: `SysInfoProvider`, `NativeSysInfoProvider`, `MockSysInfoProvider`, `CollectSnapshot()`
- **Budgets**: `MAX_MEMINFO_BYTES` (`262144`), `MAX_LOADAVG_BYTES` (`4096`), `MAX_CPUINFO_BYTES` (`1048576`), `MAX_PROC_STATUS_BYTES` (`262144`), `MAX_UPTIME_BYTES` (`4096`), `MAX_HOSTNAME_BYTES` (`1024`), `MAX_MACOS_CMD_BYTES` (`2097152`)

## Known Limitations

- **Partial fallback semantics**: On Linux (`/proc`), macOS (`/usr/sbin/sysctl`, `/usr/bin/vm_stat`, `/bin/ps`), and Windows (`powershell.exe` CIM), individual failing collectors leave only their fields at `0` / `0.0` while preserving other collected metrics. All subprocess invocations use fixed argv arrays with no shell interpolation.
- **Input size limits**: Payloads larger than the configured `MAX_*_BYTES` constants return `.LimitExceeded`.
- **No-FS / No-Process / No-Threads targets (`wasm32`, `js`, bare)**: `CollectSnapshot()` returns `SystemSnapshot.Empty()`, while all `ParseLinux*`, `ParseMacos*`, and `ParseWindows*` Sans-IO functions remain fully available.

## Performance Baselines (Historical)

Historical baseline measured with `lin bench` on `0.20.2` (`aarch64-macos | samples=5, warmup=50ms, time=200ms`):

| Benchmark | Median | Mean | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseLinuxMemInfo` | `13.4 us` | `14.4 us` | `21.9 MB/s` | `0 B` | `0` |
| `BenchParseLinuxCpuInfo` | `27.9 us` | `27.2 us` | `25.3 MB/s` | `0 B` | `0` |
| `BenchParseLinuxProcStatus` | `5.9 us` | `6.2 us` | `26.1 MB/s` | `0 B` | `0` |
| `BenchCollectSnapshot` | `798.6 ns` | `830.0 ns` | `-` | `0 B` | `0` |

## Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
