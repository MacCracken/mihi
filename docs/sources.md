# mihi — probe source citations

> Required-by-v1.0 index. Every probe gets a row before API freeze.
> Authority is **Linux**: man pages, kernel docs, kernel source. On AGNOS
> the same facts come from its own syscalls and CPUID. The declaring
> function's comment names which, and Slice E does for the gpu probes.

## Convention

- **Path / syscall**: the canonical Linux source. Single source per fact.
- **Authority**: man-page section + kernel-doc / kernel-source pointer.
- **Notes**: caveats, layout pins, error-path behaviour.

## Slice A — uname-backed probes (M1, v0.2.0)

All three share one `uname(2)` call into a caller-supplied 390-byte
buffer; see [ADR 0001](adr/0001-shared-uts-buffer.md) for the shared
buffer convention.

| Probe                  | Source                              | Authority                                                                          | Notes |
| ---------------------- | ----------------------------------- | ---------------------------------------------------------------------------------- | ----- |
| `mihi_kernel_name`     | `uname(2)` → `utsname.sysname`      | man 2 uname; `<asm-generic/utsname.h>`; kernel `arch/*/kernel/sys.c::sys_newuname` | Always "Linux" on Linux. Field is a 65-byte null-terminated buffer at offset 0. |
| `mihi_kernel_version`  | `uname(2)` → `utsname.release`      | man 2 uname; kernel `include/generated/utsrelease.h`                               | The `uname -r` string; baked at kernel build time. 65-byte buffer at offset 130. |
| `mihi_cpu_arch`        | `uname(2)` → `utsname.machine`      | man 2 uname                                                                        | Arch identifier (`x86_64`, `aarch64`, …). 65-byte buffer at offset 260. |

## Slice B — /proc + /sys parsers (M1, v0.2.0)

Each probe opens, reads, and closes its source per call — no caching,
no module-private state. `mihi_cpu_model` mutates the caller-supplied
read buffer (writes one NUL byte to terminate the value).

| Probe             | Source                                      | Authority                                                                                                                                 | Notes |
| ----------------- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----- |
| `mihi_cpu_count`  | `/sys/devices/system/cpu/online`            | `Documentation/admin-guide/cputopology.rst`; kernel `kernel/cpu.c::cpu_online_mask` printed via `%*pbl` format                            | Parses comma-separated ranges (`"0-15"`, `"0-3,5-7"`, `"0"`). Bare `N` treated as `N-N`. Scratch grew 64 → 1024 bytes at 1.2.3 (audit A-1): `%*pbl` emits a *range list*, so a box with many offline CPUs produces a long value that 64 bytes cut mid-range — silently undercounting. Total is capped at `MIHI_CPU_MAX` (2^20). Since 1.3.2 any byte outside the kernel's `%*pbl` alphabet (decimal, `-`, `,`, `\n`; `drivers/base/cpu.c` `sysfs_emit("%*pbl\n")`, `lib/vsprintf.c` `bitmap_list_string`) makes the whole value malformed, and the probe returns 0. Through 1.3.1 it returned the count so far (audit B-3). AGNOS: sysinfo#35 `cpus`; 0 or past `MIHI_CPU_MAX` is -1 (B-9). |
| `mihi_cpu_model`  | `/proc/cpuinfo` first `model name` value    | man 5 proc; kernel `fs/proc/cpuinfo.c` → arch `show_cpuinfo()` (e.g. `arch/x86/kernel/cpu/proc.c`)                                        | Line-anchored search for `"\nmodel name"` pins us to CPU 0's block — first-block-only honours "one source per fact" on big.LITTLE. Caller supplies 8 kB scratch, which is *CPU 0's block fits*, not *the file fits*: /proc/cpuinfo is one block per logical CPU and measures 26 kB on a 16-thread host. The only read in mihi that does not ask for the whole file: `MIHI_IO_BLOCK` since 1.3.2, which stops at the blank line ending CPU 0's record (44 µs against 92 µs reading the full 8 kB on the dev host). An empty value is null (B-4). The AGNOS CPUID path checks `CPUID.80000000H:EAX` ≥ 0x80000004 before reading the brand leaves, as Linux's `get_model_name` does (B-8). **Three targets, three sources, no fallback between them** — AGNOS → CPUID brand; **aarch64 Linux → `/sys/firmware/devicetree/base/cpus/cpu@0/compatible`** (arm64's `c_show()` emits no `model name` line at all, audit D-1, closed at 1.2.4 and verified on a Raspberry Pi 4: `arm,cortex-a72`); x86 Linux → this row. ⚠ ACPI-booted arm64 has no device tree → still null. The two Linux arms return different flavours of string (marketing brand vs DT compatible tuple), both raw. |

## Slice C — /proc/meminfo (M1, v0.2.0)

Both probes share the field-finder + kB-parser helpers
(`mihi_find_meminfo_field`, `mihi_parse_meminfo_kb`,
`mihi_extract_meminfo_bytes`); each is exposed for unit testing.
Field anchor accepts file-start (MemTotal is the first line) and
`'\n'`-prefixed mid-buffer matches. Values returned as bytes
(kB × 1024).

| Probe             | Source                                | Authority                                                                                  | Notes |
| ----------------- | ------------------------------------- | ------------------------------------------------------------------------------------------ | ----- |
| `mihi_mem_total`  | `/proc/meminfo` `MemTotal:`           | man 5 proc; kernel `fs/proc/meminfo.c::meminfo_proc_show()`                                 | Always present on Linux; file-start anchored. Caller supplies 4 kB scratch (meminfo ≈ 1.5 kB). |
| `mihi_mem_free`   | `/proc/meminfo` `MemAvailable:`       | kernel commit 34e431b0ae39 (3.14+); `fs/proc/meminfo.c`                                     | Picked over `MemFree:` because MemAvailable counts reclaimable cache/slab — the kernel's own "actually usable" estimate that monitoring tools surface as "free". Linux 3.14+; absent on older kernels → `0 - 1`. **AGNOS reports a different question**: §4.4 `freeram` via `sysinfo_free_memory()` is plain free, not free+reclaimable (arm added at 1.2.3, audit A-5). |

## Slice D — host-identity probes (M2, v0.3.0)

`mihi_hostname` rides the shared 390-byte uts buffer (ADR 0001) — same
`uname(2)` call as `mihi_kernel_name` / `_version` / `mihi_cpu_arch`,
one syscall for four facts. `mihi_uptime_secs` and `mihi_distro` follow
the caller-supplied scratch-buffer convention. `mihi_distro` is the
only probe with a fallback chain (PRETTY_NAME → ID). os-release(5) makes
both keys optional, so the fallback stays inside one file rather than
crossing sources; see the row's notes.

| Probe              | Source                                              | Authority                                                                                | Notes |
| ------------------ | --------------------------------------------------- | ---------------------------------------------------------------------------------------- | ----- |
| `mihi_hostname`    | `uname(2)` → `utsname.nodename`                     | man 2 uname; `<asm-generic/utsname.h>`; kernel UTS namespace set by `sethostname(2)`     | 65-byte buffer at offset 65. Reports `"(none)"` on boxes without a configured hostname. |
| `mihi_uptime_secs` | `/proc/uptime` first whitespace-separated field     | man 5 proc; kernel `fs/proc/uptime.c::uptime_proc_show()`                                | Format `"%lu.%02lu %lu.%02lu\n"` — wall-clock uptime then summed idle. mihi drops the fractional part. 64-byte scratch (file is ~32 bytes). |
| `mihi_distro`      | `/etc/os-release` `PRETTY_NAME` (fallback `ID`)     | man 5 os-release; freedesktop.org/software/systemd/man/os-release.html                   | Shell-style key=value; values may be single- OR double-quoted (both handled since 1.2.3, audit D-3). Caller supplies 1 KiB scratch; probe null-terminates the value in place. Only probe with a fallback — and the spec makes **both** keys optional (`ID=linux` / `PRETTY_NAME="Linux"` are documented defaults), so the fallback rests on "these are the only two keys that name the OS", not on ID being mandatory (audit D-2). **Known limit**: the spec's backslash escaping is not un-escaped; no observed distro escapes inside PRETTY_NAME or ID. |

## Slice B2 — aarch64 Linux CPU model (1.2.4)

| Probe | Source | Authority | Notes |
| --- | --- | --- | --- |
| `mihi_cpu_model` (aarch64 Linux) | `/sys/firmware/devicetree/base/cpus/cpu@0/compatible` | Devicetree Specification, `compatible` property; Linux `drivers/of/base.c` exposing the DT via `/sys/firmware/devicetree/base` (with `/proc/device-tree` as the kernel's compatibility symlink) | A DT property blob **is** the value and carries its own NUL — 15 bytes for `"arm,cortex-a72\0"`, no trailing newline — so it is read `MIHI_IO_WHOLE` and parsed by `mihi_parse_dt_string`, not by the `/proc` line parsers. `compatible` may be a NUL-separated list, most specific first; the first entry is the answer per DT convention. Anchored at `cpu@0` for the same reason the x86 path anchors at the first `/proc/cpuinfo` block. Measured on agnosarm (RPi 4, kernel 6.8.0-1053-raspi). |

## The shared read path (1.2.3)

Every `/proc` and `/sys` citation above is reached through one
function, `_mihi_read_probe_file` in `src/io.cyr`
([ADR 0003](adr/0003-shared-probe-read.md)), rather than through a
per-probe `open / read / close`. What that means for a reader of this
table:

- A file larger than the caller's buffer is an **error**, not a short
  parse — except for `/proc/cpuinfo`, where a prefix is what the probe
  wants. It is read `MIHI_IO_BLOCK` since 1.3.2: stop at the blank line
  that ends CPU 0's record (`MIHI_IO_PREFIX`, the full buffer, through
  1.3.1). Before 1.2.3 an undersized buffer produced a plausible wrong
  value with no error (audit A-1). Since 1.3.2 the one-byte "is there
  more?" read's own errors are failures too (audit B-1).
- Reads are looped, so a short `read(2)` is not mistaken for EOF, and
  `-EINTR` is retried (bounded at 8) rather than reported as "fact
  unavailable".
- The open carries `O_CLOEXEC` and `O_NONBLOCK`. `O_NONBLOCK` is there
  for `/etc/os-release` specifically: os-release(5) says it *should* be
  a symlink, so `O_NOFOLLOW` is not available, and a symlink repointed
  at a FIFO would otherwise hang the caller — which for `iam` means the
  login path.
- **Regular files only** (1.3.2, audit B-11). The path is `stat(2)`'d
  and opened only if it is S_IFREG, the open adds `O_NOCTTY`, and the
  descriptor is `fstat(2)`'d again before any read. Every source in this
  file is a regular file (procfs and sysfs attributes; `/etc/os-release`
  is a symlink to one), so the rule refuses only what a repointed
  symlink could land on: a tty (which would otherwise become a session
  leader's controlling terminal), a device node, a FIFO, a directory.
  The residual is a device node swapped in between the stat and the
  open (audit U-2).
- **Numbers**: one digit reader (`_mihi_parse_uint`) for every parser,
  capped at 18 digits. A 19th digit is malformed input and an error;
  through 1.3.1 the first 18 digits were returned as the value (audit
  B-2).
- Not used on AGNOS: every probe takes a `sysinfo(2)` / CPUID /
  constant path there.

## Limits a consumer should know (1.3.2 audit)

These are recorded rather than fixed. The audit's L-numbers are in
brackets.

- **Raw bytes.** mihi does not filter control characters from
  `PRETTY_NAME`, the hostname or the CPU model [L-3]. os-release(5)
  says non-printables "should not" be used, which is not a must. A
  UTS-namespace root (an unprivileged user, through a user namespace)
  can put any byte in a hostname, and a hypervisor can set any CPUID
  brand. Per CLAUDE.md mihi returns raw values and consumers sanitize
  before rendering, as iam's F-001 renderer does.
- **A NUL byte at the start of a value**: when the brand in
  `/proc/cpuinfo` or CPUID, or a value in os-release, starts with a NUL,
  `mihi_cpu_model` and `mihi_distro` return an empty string, not null
  (seen while checking 1.4.0; roadmap 1.7.x).
- **os-release details**: with duplicate keys the first wins, where a
  shell takes the last [L-1]. A CRLF file's bare value keeps its `\r`
  [L-2]. Backslash escapes are not unescaped [L-7].
  `/usr/lib/os-release` is not consulted when `/etc/os-release` is
  absent, although os-release(5) defines that lookup; roadmap 1.7.x
  [L-4].
- **CPU model**: an x86 CPU with an empty brand string makes the kernel
  print `model name : unknown`, and mihi returns that word [L-6]. On
  arm64 the device-tree read uses `cpu@0`, which is conventional but not
  guaranteed: a cpu node's unit address is its MPIDR affinity [L-5]. On
  ACPI-booted arm64 there is no device tree at all (D-1 residual).
- **Uptime** is the caller's time-namespace view [L-9].
- **Containers**: under LXCFS these `/proc` and `/sys` files are served by
  a FUSE daemon, and a hung daemon hangs the read (audit U-2).

## Slice E — accelerator-identity probes (M3, v0.4.0)

All five probes share a module-level singleton registry built by
`ai-hwaccel`'s `registry_detect_no_exec()` on first call (see
[ADR 0002](adr/0002-gpu-singleton-cache.md) for the cache-shape
choice). Proximate source is ai-hwaccel; the deeper sysfs/syscall
citations live in `ai-hwaccel/src/detect/*.cyr` (this file is the
agnosticos-level index, not the kernel-doc index). `idx` keys the
accelerator-only view — the synthetic CPU profile ai-hwaccel always
emits is hidden from mihi's count.

On AGNOS (since 1.4.0) the source is the kernel's `gpu_caps` syscall (#89),
one 96-byte record for the one GPU the kernel drives: PCI vendor and device,
VRAM in MiB, and a tag such as `gfx90c/DCN2.1` (AGNOS 1.56.36 and later; the
layout is in ai-hwaccel's `src/detect/agnos.cyr`). The first such call also
has the kernel reserve and clear its two blit buffers, if nothing has blitted
yet; the screen does not change. No AGNOS machine with a GPU has run this
through mihi yet (roadmap 1.4.x).

| Probe                    | Source                                                  | Authority                                                                                                                 | Notes |
| ------------------------ | ------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ----- |
| `mihi_gpu_count`         | `ai-hwaccel::registry_detect_no_exec()` profile vec     | ai-hwaccel 2.6.0 `src/registry.cyr` (no-exec orchestrator) + per-backend sysfs / device-node paths                          | Excludes the synthetic CPU profile. Lazy: first call across any `mihi_gpu_*` runs detection. Counts a device ai-hwaccel marks unavailable too: a Groq card with no driver, an AGNOS GPU whose memory the kernel does not report. |
| `mihi_gpu_name(idx)`     | `ai-hwaccel::profile_device_name(p)`                    | ai-hwaccel 2.6.0 `src/detect/{rocm,vulkan,apple,tpu,intel,amd_xdna,gaudi,neuron,edge,cloud_asic,agnos}.cyr` (each backend's name setter) | ROCm prefers `/sys/class/drm/cardN/device/product_name`, falls back to a synthesized `AMD Radeon (PCI vendor:device)` string. The no-exec Vulkan scan names a card by vendor only: `NVIDIA GPU (Vulkan)` / `Intel GPU (Vulkan)`. AGNOS: `AMD Radeon (<tag>)`, or `AGNOS GPU (<tag>)` for any vendor but AMD. Other safe backends hardcode vendor strings. Returns 0 on out-of-range idx. |
| `mihi_gpu_memory_bytes(idx)` | `ai-hwaccel::profile_memory_bytes(p)`               | ROCm: `/sys/class/drm/cardN/device/mem_info_vram_total`; NPU/TPU backends: vendor-documented fixed sizes; Gaudi / Neuron (no-exec): sized by generation, not read from the board; Cerebras 44 GiB, Graphcore 900 MiB and Groq 230 MiB fixed; AGNOS: the VRAM in the kernel's record; Vulkan (no-exec): **no source** — a fixed 4 GiB (NVIDIA) / 2 GiB (Intel) estimate | Bytes (not MiB). The Vulkan, Cerebras and Graphcore figures are placeholders, not readings. 0 on AGNOS when the kernel reports no VRAM. Returns 0 - 1 on bad idx. |
| `mihi_gpu_family(idx)`   | `ai-hwaccel::profile_family(p)`                         | `ai-hwaccel::accel_family(profile_accel_type(p))` mapping — pure function over the 20-variant `AcceleratorType` enum         | `FAMILY_GPU` / `FAMILY_NPU` / `FAMILY_TPU` / `FAMILY_AI_ASIC`. Returns 0 - 1 on bad idx. |
| `mihi_gpu_type(idx)`     | `ai-hwaccel::profile_accel_type(p)`                     | per-backend `profile_new(ACCEL_*, ...)` at detection time                                                                  | One of the fifteen `ACCEL_*` values a no-exec detector can produce on Linux: ROCM, VULKAN (`/sys/class/drm/card*/device/{vendor,device}`, NVIDIA and Intel only), METAL and APPLE_NPU (Asahi, `/proc/device-tree/compatible`), INTEL_NPU, AMD_XDNA, TPU, GAUDI, QUALCOMM (the last four also from `/sys/class/accel` nodes, by their `device/driver` link: `intel_vpu`, `amdxdna`, `habanalabs`, `qaic`; any other driver is a TPU only on Google's PCI vendor 0x1ae0), NEURON (`/dev/neuron*`), CEREBRAS (`/dev/cerebras*`), GRAPHCORE (`/dev/ipu*`), GROQ (PCI ID 1de0:0000 in `/proc/bus/pci/devices`, else `/dev/groq*`), SAMSUNG_NPU (`vertex10` in `/dev` or the `vision4linux` class), MEDIATEK_APU (`/dev/apusys`, `/dev/mdlactl`). On AGNOS: `ACCEL_AGNOS_GPU`. (`ACCEL_WIN_GPU` is Windows-only.) Through ai-hwaccel 2.5.7 (mihi ≤ 1.3.2) the Samsung and MediaTek NPUs were looked for under names no driver source uses, any number of Groq cards counted as one, and AGNOS had no detector. Through ai-hwaccel 2.5.4 (mihi ≤ 1.3.0) every `/sys/class/accel` node but amdxdna's was typed `ACCEL_TPU`, a phantom 32 GiB "Google TPU v4"; fixed at mihi 1.3.1. Returns 0 - 1 on bad idx. |

The no-exec contract — that *none* of these probes spawn a
subprocess, even transitively — is enforced inside ai-hwaccel.
**Re-measured against ai-hwaccel 2.6.0** at the 1.4.0 pin rather than
re-stamped. `registry_detect_no_exec()` is
`registry_detect_with_opts(builder_native(), 0)` (`src/registry.cyr`):

- `builder_native()` drops the backends for which `backend_needs_exec`
  (`src/types.cyr`) is 1, CUDA and Intel oneAPI, which find nothing
  without a tool. That leaves 16 of `AIHW_BACKEND_COUNT` 18 running.
- `allow_exec` 0 reaches every detector and the interconnect pass. Each
  vendor-tool run (`hl-smi`, `neuron-ls`, `cerebras_cli`, `gc-info`,
  `vulkaninfo`, `system_profiler`, the NVLink `nvidia-smi`) sits behind
  `allow_exec == 1`. Gaudi, Neuron, Cerebras and Graphcore read their
  device nodes instead, which they did not do through 2.5.4.
- Through 2.5.4 the same entry point used `builder_no_exec()`, which
  masked the six `backend_uses_exec` backends. At 2.4.2 that set was
  CUDA, Gaudi, Neuron, Intel oneAPI, Cerebras and Graphcore. Windows
  (2.3.25), Apple (2.3.27) and Vulkan (2.3.29) had already left it.

Checked at runtime as well: logging stand-ins for all nine tools
ai-hwaccel 2.6.0 can run, placed first on `PATH`, record no call during
smoke or the test suite. A control program calling `registry_detect()`
runs seven of them.

**A sleeping GPU stays asleep** (audit U-1). Reading the PCIe link width of
a GPU that is powered off makes the kernel power it up, and through 1.3.2
the first `mihi_gpu_*` call did that. ai-hwaccel 2.5.7 and later check
first and leave the link alone; the GPU is still counted, with its name and
memory. That comes from ai-hwaccel's tests on a made-up device tree. No
laptop with a powered-off GPU has confirmed it (roadmap 1.4.x).

**Reads that no probe returns.** The first `mihi_gpu_*` call also fills
parts of ai-hwaccel's registry that mihi does not show. On Linux it reads,
for them:

- the cards: driver, load, temperature, power, firmware version and memory
  clock in `/sys/class/drm`, `/sys/class/kfd` nodes, and the PCIe link and
  NUMA node in `/sys/bus/pci/devices`;
- the CPU profile: `/proc/meminfo` and the memory limit under
  `/sys/fs/cgroup`;
- interconnects: `/sys/class/infiniband`, the two NVSwitch directories
  under `/sys/devices/virtual` and `/sys/bus`, and `xgmi_hive_info` of the
  cards in `/sys/class/drm`;
- storage: `/sys/block`;
- the runtime environment: `/.dockerenv`, `/run/.containerenv`,
  `/proc/1/cgroup`, `/var/run/secrets/kubernetes.io` and five strings in
  `/sys/class/dmi/id`. If the Kubernetes directory exists, also the file
  `serviceaccount/namespace` in it and the environment variable
  `NVIDIA_VISIBLE_DEVICES`. The service account's token is not opened.

Checked with a syscall trace of smoke on one host with an AMD GPU, and again
there with a made-up Kubernetes directory. 1.3.2 reads the namespace file and
the environment too.

One non-citation note, because it is easy to mistake for a probe
behavior: ai-hwaccel logs its detect pass through `sakshi`, and only when
both `sakshi`'s level and its own threshold (`hwlog_set_level`, `SK_WARN`
by default) allow it. mihi changes neither. From 1.2.2 to 1.3.2 it lowered
`sakshi`'s level to `SK_WARN` around the one detect call, because
ai-hwaccel 2.3.x through 2.5.4 had no threshold of its own and wrote to
the consumer's stderr. No probe *value* is affected.
