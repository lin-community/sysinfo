English | [简体中文](README.zh-CN.md)

# sysinfo

Zero-dependency, 100% pure-Lin cross-platform system information library for [Lin](https://github.com/linlang-dev/lin) (`>=0.22.0-rc.2`).

Provides:

- **Pure Sans-IO OS parsers** (`ParseLinuxMemInfo`, `ParseLinuxLoadAvg`, `ParseLinuxCpuInfo`, `ParseLinuxProcStatus`, `ParseLinuxUptime`, `ParseMacosSysctlBatch`, `ParseMacosVmStat`, `ParseMacosPsTable`, `ParseMacosLoadAvg`, `ParseMacosBootTimeSec`, `ParseMacosSwapUsage`, `ParseWindowsCimKeyValues`) usable and testable on every target including `wasm32` and `js`.
- **Real cross-platform native collection** with zero `unsafe`, zero FFI, and zero shell invocation:
  - **Linux**: bounded `/proc` reads (`/proc/meminfo`, `/proc/loadavg`, `/proc/cpuinfo`, `/proc/uptime`, `/proc/self/status`, numeric `/proc/<pid>` process count).
  - **macOS**: direct argv-only queries to `/usr/sbin/sysctl`, `/usr/bin/vm_stat`, and `/bin/ps` for real hostname, CPU cores/model, load averages, uptime, RAM/swap usage, process count, and current process PID/RSS/threads.
  - **Windows**: direct argv-only PowerShell CIM (`Get-CimInstance`) query with clean partial fallback when unavailable.
- **Bounded parsing & strict validation**: strict byte-size caps, embedded-NUL rejection, CRLF/LF tolerance, and checked integer/unit arithmetic (no silent overflow).
- **Host virtualization, Vulkan ICD, and cgroup v2 probes (new in `0.2.0`)**: pure deterministic parsers (`ParseCpuInfoFlags`, `ParseProcMounts`, `FsTypeForPath`, `ParseVulkanIcdJson`, `EvaluateHostTuning`, `ParseCgroupV2Controllers`) plus safe live host probes (`ProbeHostVirtCaps()`, `ProbeCgroupV2()`) that read Linux `/dev/kvm`, `/proc/cpuinfo`, `/dev/udmabuf`, `/sys/kernel/mm/...`, `/proc/mounts`, `/usr/share/vulkan/icd.d`, and `/sys/fs/cgroup` and return non-failing defaults on macOS, Windows, and WASI.
- **Provider abstraction** (`SysInfoProvider`, `NativeSysInfoProvider`, `MockSysInfoProvider`) for clean dependency injection and deterministic testing.

## Requirements

- Lin `>= 0.22.0-rc.2`
- Zero external dependencies

## Quick Start

Add to `lin.toml`:

```toml
[dependencies]
"lin-community/sysinfo" = "^0.2.0"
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
- **Host Virtualization & Tuning (`0.2.0`)**: `CpuVirtFlags`, `VulkanIcdInfo`, `HostVirtCaps`, `HostTuningCheck`, `HostTuningReport`, `ParseCpuInfoFlags`, `ParseProcMounts`, `FsTypeForPath`, `ParseVulkanIcdJson`, `EvaluateHostTuning`, `ProbeHostVirtCaps()`
- **Cgroup v2 (`0.2.0`)**: `CgroupV2Info`, `ParseCgroupV2Controllers`, `ProbeCgroupV2()`
- **Budgets**: `MAX_MEMINFO_BYTES` (`262144`), `MAX_LOADAVG_BYTES` (`4096`), `MAX_CPUINFO_BYTES` (`1048576`), `MAX_PROC_STATUS_BYTES` (`262144`), `MAX_UPTIME_BYTES` (`4096`), `MAX_HOSTNAME_BYTES` (`1024`), `MAX_MACOS_CMD_BYTES` (`2097152`), `MAX_MOUNTS_BYTES` (`524288`), `MAX_VULKAN_ICD_BYTES` (`65536`), `MAX_SYSFS_BYTES` (`4096`), `MAX_CGROUP_BYTES` (`4096`)

## Known Limitations

- **Partial fallback semantics**: On Linux (`/proc`), macOS (`/usr/sbin/sysctl`, `/usr/bin/vm_stat`, `/bin/ps`), and Windows (`powershell.exe` CIM), individual failing collectors leave only their fields at `0` / `0.0` while preserving other collected metrics. All subprocess invocations use fixed argv arrays with no shell interpolation.
- **Input size limits**: Payloads larger than the configured `MAX_*_BYTES` constants return `.LimitExceeded`.
- **No-FS / No-Process / No-Threads targets (`wasm32`, `js`, bare)**: `CollectSnapshot()` returns `SystemSnapshot.Empty()`, `ProbeHostVirtCaps()` returns `HostVirtCaps.Empty()`, and `ProbeCgroupV2()` returns `CgroupV2Info.Empty()`, while all pure parsers and `EvaluateHostTuning` remain fully available.
- **Host virtualization / cgroup v2 live probes**: `/dev/kvm`, `/dev/udmabuf`, `/sys/kernel/mm/*`, `/proc/mounts`, `/usr/share/vulkan/icd.d`, and `/sys/fs/cgroup` are probed on Linux only; macOS and Windows return non-failing default structs (no KVM / no cgroup v2).

## Performance Baselines

Measured with `lin bench --opt speed --samples 5 --time 200ms .` (`Lin 0.22.0-rc.1`, `aarch64-macos`):

| Benchmark | Before (`0.1.3`) | After (`0.1.4`) | Speedup | Throughput | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchParseLinuxMemInfo` | `2.0 us` | `1.4 us` | `1.43x` | `204.3 MB/s` | `0 B` | `0` |
| `BenchParseLinuxCpuInfo` | `2.9 us` | `2.0 us` | `1.45x` | `360.0 MB/s` | `0 B` | `0` |
| `BenchParseLinuxProcStatus` | `865.6 ns` | `849.4 ns` | `1.02x` | `181.9 MB/s` | `0 B` | `0` |
| `BenchCollectSnapshot` | `31.6 ms` | `35.7 ms` | - (live OS syscalls) | `-` | `1.0 MB` | `11313` |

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
