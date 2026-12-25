# mihi — Roadmap

> Open work only, grouped into releases. Shipped work lives in
> [`../../CHANGELOG.md`](../../CHANGELOG.md), live state in
> [`state.md`](state.md). An item leaves this file when it ships; one that
> slips moves to a later release rather than being marked done here.

Every 1.x release keeps the 1.0 contract. Probe signatures, return shapes
and error semantics stay frozen, and anything that would break them waits
in [v2.0](#v20--breaking-parked). The rules for probes (pure reads, one
source per fact, cited sources, caller-owned buffers) are in
[`CLAUDE.md`](../../CLAUDE.md).

## 1.4.x — Verification on real hardware

1.4.0 ran mihi on the AGNOS kernel in QEMU and as an aarch64 program under
`qemu-aarch64`; the results are in [`state.md`](state.md). Each item below
needs a machine that was not available.

- **An arm64 board.** Run the suite and the fuzz harness on agnosarm
  (Raspberry Pi 4). They last ran there at 1.2.4. CI has run both under
  `qemu-aarch64` since 1.4.0, but its hosts have no device tree, so the
  device-tree group is skipped there.
- **An AGNOS machine with a GPU the kernel drives.** Since 1.4.0 the gpu
  probes ask AGNOS for its GPU. Under QEMU, which has none, they answer 0
  devices, and a hand-made kernel record is parsed in the suite. Run
  `programs/smoke.cyr` on such a machine and compare name and memory with
  what the kernel prints.
- **Accelerator hosts.** ai-hwaccel's `/sys/class/accel` driver routing
  (the phantom-TPU fix), the Intel NPU path, the Vulkan sysfs scan, and the
  Groq, Samsung and MediaTek detectors have been read from source but never
  seen on hardware by mihi. Wanted: a Core Ultra or Ryzen AI host, and an
  NVIDIA or Intel GPU host.
- **An AMD hybrid laptop with the second GPU powered off (D3cold)**, for
  audit U-1. Read `power_state` and `power/runtime_status` before and after
  `mihi_gpu_count()`. The GPU must stay asleep, and must be counted.
- **Acceptance**: each run recorded in `state.md` with date, host and pins.

## 1.7.x — Coverage gaps (additive, inside the planned module set)

- **`mihi_cpu_model` on ACPI-booted arm64** still returns null, because
  there is no device tree; this is the residual from finding D-1.
  Candidates are the SMBIOS processor record
  (`/sys/firmware/dmi/entries/4-*/raw`) or a MIDR implementer / part
  table. Either must be argued as that boot path's own source, not a
  fallback chain, in an ADR before any code.
- **arm64: `cpu@0` is conventional, not guaranteed** (audit L-5). A cpu
  node's unit address is its MPIDR affinity. Settle it with the ACPI item
  above: the first cpu node, or the boot CPU's.
- **A NUL byte at the start of a value.** `mihi_parse_cpu_model`,
  `mihi_cpu_model_cpuid` and `mihi_parse_osrelease_value` return an empty
  string for it. Since 1.3.2 an empty value is null (audit B-4), and this one
  should be too, so that `mihi_distro` goes on to `ID`. It takes a damaged
  os-release file, or a hypervisor that sets such a brand.
- **os-release conformance.** All four are documented limits in
  `docs/sources.md`. Implement each one or keep the limit, and say which:
  - backslash escapes (the D-3 tail) are left intact;
  - with duplicate keys the first wins, where a shell takes the last
    (audit L-1);
  - a CRLF bare value keeps its `\r` (L-2);
  - `/usr/lib/os-release` is not consulted when `/etc/os-release` is
    absent, although os-release(5) defines that lookup (L-4). This one
    is a second path, so it needs an ADR.
- **The AGNOS-native source of truth.** CLAUDE.md says kernel facts come
  from the boot-info struct at handoff. The shipped AGNOS arms use AGNOS's
  own `uname` / `sysinfo` syscalls. Decide which is the target and record
  it in an ADR.

## 1.x.x — Gated, no release assigned

- **Locking for the gpu singleton** (finding A-6). This is ADR 0002's
  alternative 3. Since 1.4.0 mihi no longer touches the log level, so the
  registry pointer is all that two first calls can race on. *Gate: a
  multi-threaded consumer.*
- **The read path's last race** (audit U-2). A device node swapped in
  between `stat` and `open` is still opened. Closing that means an
  `O_PATH` open plus a re-open through `/proc/self/fd`, which breaks the
  distro probe where `/proc` is not mounted. *Gate: a consumer that needs
  it, weighed against chroot / minimal-container support.*
- **New consumers.** `hapi` (target-box info on link / sync) and
  `BannerManor` (hostname for banner auto-detect). mihi-side work only
  if they need a fact mihi lacks. *Gate: their integration.*

## v2.0 — breaking, parked

Not on the 1.x line. Each one changes a frozen signature.

- **`mihi_cpu_brand_fill(buf, cap)`** (finding A-7). The public helper
  stores 48 bytes with no capacity parameter. The comment on it is the
  contract until then.
- **A `MihiInfo` envelope / `mihi_collect(info)`**, deferred in ADR 0001.
  Only if a consumer needs one-call collection.

## Out of scope

Keeps the probe surface from growing by accident. Changing any of these
needs an ADR.

- **Windows / macOS probes** — Linux and AGNOS only.
- **GPU temperature, fan speed, power draw** — monitoring concerns that
  belong to `chakshu`, not a static probe library.
- **Network info** (interfaces, IPs, MACs) — a future `mihi-net` sibling
  if needed.
- **Process info** (per-process uptime, top consumers) — `chakshu` and
  `ps`-equivalents own it.
- **Configurable output format** — mihi returns raw values; formatting
  lives in consumers.
- **Caching layer** — every probe is a fresh read; the gpu singleton is
  the one documented exception ([ADR 0002](../adr/0002-gpu-singleton-cache.md)).
- **Daemon mode** — mihi is a library, not a service.

## Cross-references

- [`state.md`](state.md) — live status: version, pins, sizes, consumers
- [`../sources.md`](../sources.md) — per-probe citation index
- [`../audit/`](../audit/) — audit reports
- [`../../CHANGELOG.md`](../../CHANGELOG.md) — release history
