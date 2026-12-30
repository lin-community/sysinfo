[English](README.md) | 简体中文

# sysinfo

面向 [Lin](https://github.com/linlang-dev/lin)（`>=0.22.0-rc.2`）的零依赖、100% 纯 Lin 跨平台系统信息采集库。

核心特性：

- **纯 Sans-IO 跨平台解析核**：提供 `ParseLinux*`、`ParseMacos*`（`sysctl`/`vm_stat`/`ps`）与 `ParseWindowsCimKeyValues`，在所有构建目标（含 `wasm32` / `js`）上均可直接调用与单测。
- **真实跨平台主机采集（零 `unsafe`、零 FFI、零 shell 拼接）**：
  - **Linux**：有界读取 `/proc`（`meminfo`、`loadavg`、`cpuinfo`、`uptime`、`self/status` 与 `/proc/<pid>` 进程数）。
  - **macOS**：直接以固定 argv 调用 `/usr/sbin/sysctl`、`/usr/bin/vm_stat` 与 `/bin/ps`，真实采集主机名、CPU 核心/型号、负载均值、运行时长、内存/交换分区、进程总数及当前进程 PID/RSS/线程数。
  - **Windows**：以固定 argv 调用 `powershell.exe` CIM 查询，并支持不可用时的安全降级。
- **有界读取与严格校验**：强制执行字节上限，拒绝嵌入 `\0`、负值与整数/单位换算溢出，兼容 `\r\n` 与 `\n` 行尾。
- **宿主机虚拟化、Vulkan ICD 与 cgroup v2 探测（`0.2.0` 新增）**：提供纯确定性解析与评估函数（`ParseCpuInfoFlags`、`ParseProcMounts`、`FsTypeForPath`、`ParseVulkanIcdJson`、`EvaluateHostTuning`、`ParseCgroupV2Controllers`）及安全实机探测（`ProbeHostVirtCaps()`、`ProbeCgroupV2()`）。Linux 上读取 `/dev/kvm`、`/proc/cpuinfo`、`/dev/udmabuf`、`/sys/kernel/mm/...`、`/proc/mounts`、`/usr/share/vulkan/icd.d` 与 `/sys/fs/cgroup`；macOS、Windows 与 WASI 返回安全的非失败默认值。
- **可测试 Provider 抽象**：内置 `SysInfoProvider` trait、`NativeSysInfoProvider` 与确定性 `MockSysInfoProvider`，便于业务层与监控组件注入 mock 快照。

## 环境要求

- Lin `>= 0.22.0-rc.2`
- 零外部依赖

## 快速开始

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/sysinfo" = "^0.2.0"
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
- **解析函数**：`ParseLinuxMemInfo`、`ParseLinuxLoadAvg`、`ParseLinuxCpuInfo`、`ParseLinuxProcStatus`、`ParseLinuxUptime`、`ParseMacosSysctlBatch`、`ParseMacosVmStat`、`ParseMacosPsTable`、`ParseMacosLoadAvg`、`ParseMacosBootTimeSec`、`ParseMacosSwapUsage`、`ParseWindowsCimKeyValues`
- **Provider 与入口**：`SysInfoProvider`、`NativeSysInfoProvider`、`MockSysInfoProvider`、`CollectSnapshot()`
- **宿主机虚拟化与调优（`0.2.0`）**：`CpuVirtFlags`、`VulkanIcdInfo`、`HostVirtCaps`、`HostTuningCheck`、`HostTuningReport`、`ParseCpuInfoFlags`、`ParseProcMounts`、`FsTypeForPath`、`ParseVulkanIcdJson`、`EvaluateHostTuning`、`ProbeHostVirtCaps()`
- **Cgroup v2（`0.2.0`）**：`CgroupV2Info`、`ParseCgroupV2Controllers`、`ProbeCgroupV2()`
- **输入上限常量**：`MAX_MEMINFO_BYTES`（`262144`）、`MAX_LOADAVG_BYTES`（`4096`）、`MAX_CPUINFO_BYTES`（`1048576`）、`MAX_PROC_STATUS_BYTES`（`262144`）、`MAX_UPTIME_BYTES`（`4096`）、`MAX_HOSTNAME_BYTES`（`1024`）、`MAX_MACOS_CMD_BYTES`（`2097152`）、`MAX_MOUNTS_BYTES`（`524288`）、`MAX_VULKAN_ICD_BYTES`（`65536`）、`MAX_SYSFS_BYTES`（`4096`）、`MAX_CGROUP_BYTES`（`4096`）

## 已知限制（Known Limitations）

- **单项采集失败降级**：在 Linux（`/proc`）、macOS（`sysctl`/`vm_stat`/`ps`）与 Windows（`powershell.exe` CIM）上，若某单项采集失败仅对应字段保持零值，不影响其余已采集指标；所有子进程调用均采用固定 argv，不经过 shell 解释器。
- **输入上限校验**：超过 `MAX_*_BYTES` 预算的输入返回 `.LimitExceeded`。
- **无文件系统/进程/线程目标（`wasm32`、`js`、bare）**：`CollectSnapshot()` 返回 `SystemSnapshot.Empty()`，`ProbeHostVirtCaps()` 返回 `HostVirtCaps.Empty()`，`ProbeCgroupV2()` 返回 `CgroupV2Info.Empty()`；全部纯解析函数与 `EvaluateHostTuning` 均可正常使用。
- **虚拟化与 cgroup v2 实机探测范围**：`/dev/kvm`、`/dev/udmabuf`、`/sys/kernel/mm/*`、`/proc/mounts`、`/usr/share/vulkan/icd.d` 与 `/sys/fs/cgroup` 仅在 Linux 上探测；macOS 与 Windows 返回安全的默认结构体（无 KVM / 无 cgroup v2）。

## 性能基准

在 `Lin 0.22.0-rc.1`（`aarch64-macos`）下执行 `lin bench --opt speed --samples 5 --time 200ms .` 实测：

| 基准项 | 优化前（`0.1.3`） | 优化后（`0.1.4`） | 加速比 | 吞吐 (Throughput) | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BenchParseLinuxMemInfo` | `2.0 us` | `1.4 us` | `1.43x` | `204.3 MB/s` | `0 B` | `0` |
| `BenchParseLinuxCpuInfo` | `2.9 us` | `2.0 us` | `1.45x` | `360.0 MB/s` | `0 B` | `0` |
| `BenchParseLinuxProcStatus` | `865.6 ns` | `849.4 ns` | `1.02x` | `181.9 MB/s` | `0 B` | `0` |
| `BenchCollectSnapshot` | `31.6 ms` | `35.7 ms` | -（实时系统调用） | `-` | `1.0 MB` | `11313` |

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
