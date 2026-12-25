# mihi

मिही — system-info probe library. CPU, RAM, GPU, kernel, uptime,
distro, hostname. Substrate for [iam](https://github.com/MacCracken/iam)
(login MOTD / screenshot flex) and [chakshu](https://github.com/MacCracken/chakshu)
(AI-augmented system monitor); designed for any tool that needs to ask
"tell me about this box."

**Maori:** *the formal self-introduction ceremony in te reo* — stating
mountain, river, ancestors, name. A system performing mihi is exactly
what this library enables: the box telling whoever asks who it is.

Pairs linguistically with [hapi](https://github.com/MacCracken/hapi) —
both Polynesian-family. hapi (Hawaiian) for the experiential layer,
mihi (Maori) for the substrate.

## Status

**Stable — API frozen since 1.0.0.** 15 probes across five modules
(`cpu` / `mem` / `kernel` / `host` / `gpu`, plus a `types` placeholder):
CPU arch / count / model, total + free memory, kernel name + version,
hostname / uptime / distro, and accelerator count / name / memory /
family / type. Signatures, return shapes, and error semantics are
contract; changes to them wait for a major bump.

A probe reads a file (under `/proc` or `/sys`, or `/etc/os-release`),
makes a `uname`/`sysinfo` syscall, or (on x86) runs the `cpuid`
instruction. The first `gpu` probe runs ai-hwaccel's detection, which
also looks for device nodes in `/dev` and for the files that mark a
container. In a Kubernetes pod it reads the environment variable
`NVIDIA_VISIBLE_DEVICES` and the file that holds the pod's namespace,
though no mihi probe returns either. On AGNOS it asks the kernel with
`gpu_caps`. No process is ever spawned and no file is ever written.
[SECURITY.md](SECURITY.md) names the paths.

On AGNOS the first `gpu` probe does more than read: the kernel also
reserves and clears its two blit buffers, if nothing has blitted yet.
The screen does not change.

Probes fill buffers you supply, so you own the lifetime — the one
exception is the accelerator registry behind the `gpu` probes, a
process-lifetime singleton mihi owns and never frees (see
[ADR 0002](docs/adr/0002-gpu-singleton-cache.md)). Formatting is the
consumer's job; mihi returns raw values.

Both Linux and AGNOS are supported targets — on AGNOS the probes that
would need procfs or sysfs ask the kernel (`sysinfo`, `gpu_caps`) or
CPUID instead, which is a separate code path rather than a fallback
chain.

## Build

```sh
cyrius deps                                        # resolve stdlib + deps
cyrius build programs/smoke.cyr build/mihi-smoke   # smoke binary
./build/mihi-smoke                                 # prints the full fact set, exit 0
cyrius test tests/mihi.tcyr                        # the test suite
```

## Consume

```cyrius
include "lib/mihi.cyr"   // after `cyrius deps` resolves mihi
```

`lib/mihi.cyr` is the `cyrius distlib` bundle — `[lib].modules` from
`cyrius.cyml` concatenated in dependency order. In-tree development
goes through `src/main.cyr`, which re-exports the same module set.

## License

GPL-3.0-only
