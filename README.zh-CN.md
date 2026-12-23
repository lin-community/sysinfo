# sysinfo

面向 [Lin](https://github.com/linlang-dev/lin)（`>=0.20.0`）的零依赖、100% 纯 Lin 跨平台系统信息采集库。

核心特性：

- **纯 Sans-IO Linux `/proc` 解析核**：提供 `ParseLinuxMemInfo`、`ParseLinuxLoadAvg`、`ParseLinuxCpuInfo`、`ParseLinuxProcStatus`、`ParseLinuxUptime`，在所有构建目标（含 `wasm32` / `js`）上均可直接调用与单测。
- **有界读取与严格校验**：Linux `/proc` 读取强制执行字节上限，拒绝嵌入 `\0`、负值与整数/单位换算溢出，兼容 `\r\n` 与 `\n` 行尾。
- **零子进程诚实降级**：macOS / Windows 上仅使用 `std.os.HostOs()`、`std.os.HostArch()` 与 `std.os.LookupEnv("HOSTNAME" | "COMPUTERNAME")` 构造快照，不可用指标诚实置 `0`；零 FFI、零 `unsafe`、绝不调用外部 shell 命令。
- **可测试 Provider 抽象**：内置 `SysInfoProvider` trait、`NativeSysInfoProvider` 与确定性 `MockSysInfoProvider`，便于业务层与监控组件注入 mock 快照。

## 快速开始

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
sysinfo = { pkg = "lin-community/sysinfo", version = ">=0.1.0" }
```

采集主机快照或注入测试 Provider：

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

跨平台直接解析 Linux `/proc` 文本：

```lin
import sysinfo

let mem = try sysinfo.ParseLinuxMemInfo("MemTotal: 16384256 kB\nMemAvailable: 10485760 kB\n")
let loads = try sysinfo.ParseLinuxLoadAvg("0.42 0.37 0.28 2/412 12345\n")
let cpu = try sysinfo.ParseLinuxCpuInfo("processor\t: 0\nmodel name\t: Example CPU\n")
let proc = try sysinfo.ParseLinuxProcStatus("Name:\tapp\nPid:\t42\nVmRSS:\t32768 kB\nThreads:\t4\n")
let uptimeSec = try sysinfo.ParseLinuxUptime("12345.67 98765.43\n")
```

## 公开 API 概览

- **错误类型**：`SysInfoErrorKind`（`Unsupported`、`Parse`、`LimitExceeded`、`Io`）、`SysInfoError`
- **快照结构体**：`HostInfo`、`MemoryInfo`、`CpuInfo`、`ProcessInfo`、`SystemSnapshot`
- **解析函数**：`ParseLinuxMemInfo`、`ParseLinuxLoadAvg`、`ParseLinuxCpuInfo`、`ParseLinuxProcStatus`、`ParseLinuxUptime`
- **Provider 与入口**：`SysInfoProvider`、`NativeSysInfoProvider`、`MockSysInfoProvider`、`CollectSnapshot()`
- **输入上限常量**：`MAX_MEMINFO_BYTES`（`262144`）、`MAX_LOADAVG_BYTES`（`4096`）、`MAX_CPUINFO_BYTES`（`1048576`）、`MAX_PROC_STATUS_BYTES`（`262144`）、`MAX_UPTIME_BYTES`（`4096`）、`MAX_HOSTNAME_BYTES`（`1024`）

## 已知限制（Known Limitations）

- **macOS / Windows 降级行为**：Lin `0.20.2` 的 `std.os` 未提供主机名、PID、内存、CPU 与运行时长系统调用。为保持 100% 纯 Lin 且零外部子进程，`CollectSnapshot()` 仅填充 `host.os`、`host.arch` 与 `host.hostname`（来自环境变量 `HOSTNAME` / `COMPUTERNAME`），其余不可用数值字段诚实保持 `0` / `0.0`。
- **Linux `/proc` 上限与部分降级**：超过 `MAX_*_BYTES` 预算的输入将返回 `.LimitExceeded`；在 `CollectSnapshot()` 中若某单项 `/proc` 文件读取失败，该字段保持零值，不影响其余可读项。
- **无文件系统/进程目标（`wasm32`、`js`、bare）**：`CollectSnapshot()` 返回 `SystemSnapshot.Empty()`，全部 `ParseLinux*` 纯解析函数仍可正常使用。

## 性能基线（Performance Baselines）

测试环境：`lin bench 0.20.2 | aarch64-macos | samples=5, warmup=50ms, time=200ms`：

| 基准项 | 中位数 (Median) | 均值 (Mean) | 吞吐 (Throughput) | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchParseLinuxMemInfo` | `13.4 us` | `14.4 us` | `21.9 MB/s` | `0 B` | `0` |
| `BenchParseLinuxCpuInfo` | `27.9 us` | `27.2 us` | `25.3 MB/s` | `0 B` | `0` |
| `BenchParseLinuxProcStatus` | `5.9 us` | `6.2 us` | `26.1 MB/s` | `0 B` | `0` |
| `BenchCollectSnapshot` | `798.6 ns` | `830.0 ns` | `-` | `0 B` | `0` |

## 本地验证

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

[Apache-2.0](LICENSE)
