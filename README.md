# sysinfo

Zero-dependency, 100% pure-Lin system information library for [Lin](https://github.com/linlang-dev/lin) (`>=0.20.0`).

Provides:

- **Pure Sans-IO Linux `/proc` parsers** (`ParseLinuxMemInfo`, `ParseLinuxLoadAvg`, `ParseLinuxCpuInfo`, `ParseLinuxProcStatus`, `ParseLinuxUptime`) usable and testable on every target including `wasm32` and `js`.
- **Bounded `/proc` reader** on Linux with strict byte-size caps, embedded-NUL rejection, CRLF/LF tolerance, and checked integer/unit arithmetic (no silent overflow).
- **Honest zero-subprocess fallbacks** on macOS and Windows using `std.os.HostOs()`, `std.os.HostArch()`, and `std.os.LookupEnv("HOSTNAME" | "COMPUTERNAME")`. Unavailable counters stay `0` — zero FFI, zero `unsafe`, zero external shell commands.
- **Provider abstraction** (`SysInfoProvider`, `NativeSysInfoProvider`, `MockSysInfoProvider`) for clean dependency injection and deterministic testing.

## Quick Start

Add to `lin.toml`:

```toml
[dependencies]
sysinfo = { pkg = "lin-community/sysinfo", version = ">=0.1.0" }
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
- **Parsers**: `ParseLinuxMemInfo`, `ParseLinuxLoadAvg`, `ParseLinuxCpuInfo`, `ParseLinuxProcStatus`, `ParseLinuxUptime`
- **Providers**: `SysInfoProvider`, `NativeSysInfoProvider`, `MockSysInfoProvider`, `CollectSnapshot()`
- **Budgets**: `MAX_MEMINFO_BYTES` (`262144`), `MAX_LOADAVG_BYTES` (`4096`), `MAX_CPUINFO_BYTES` (`1048576`), `MAX_PROC_STATUS_BYTES` (`262144`), `MAX_UPTIME_BYTES` (`4096`), `MAX_HOSTNAME_BYTES` (`1024`)

## Known Limitations

- **macOS / Windows**: `std.os` in Lin `0.20.2` does not expose native hostname, PID, memory, CPU, or uptime syscalls. To remain 100% pure-Lin with zero subprocesses, `CollectSnapshot()` populates `host.os`, `host.arch`, and `host.hostname` (from `HOSTNAME` / `COMPUTERNAME` environment variables when set) and leaves unavailable numeric counters honestly at `0` / `0.0`.
- **Linux `/proc` limits**: Files larger than the configured `MAX_*_BYTES` constants return `.LimitExceeded`; during `CollectSnapshot()`, individual failing `/proc` sections fall back to zeroed fields while retaining other readable sections.
- **No-FS / No-Process targets (`wasm32`, `js`, bare)**: `CollectSnapshot()` returns `SystemSnapshot.Empty()`, while all `ParseLinux*` Sans-IO functions remain fully available.

## Performance Baselines

Measured with `lin bench 0.20.2 | aarch64-macos | samples=5, warmup=50ms, time=200ms`:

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
