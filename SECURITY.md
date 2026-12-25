# Security Policy

## Threat surface

mihi is a read-only probe library. Its probes take their facts from:

- files under `/proc` and `/sys`, and `/etc/os-release`
- the `uname` and `sysinfo` syscalls and, on x86, the `cpuid`
  instruction
- for the `gpu` probes also, all at the first such call:
  - the names in `/dev`, and a few accelerator nodes there, opened
    read-only and closed at once to see whether they exist
  - the files that mark a container: `/.dockerenv`,
    `/run/.containerenv` and `/var/run/secrets/kubernetes.io`
  - if that last directory exists, as in a Kubernetes pod: the file
    `serviceaccount/namespace` in it, and the environment variable
    `NVIDIA_VISIBLE_DEVICES`
  - on AGNOS, the kernel's `gpu_caps` syscall

The pod's namespace and the variable are read by ai-hwaccel's detection.
They stay in the process's memory, and no mihi probe returns them. The
service account's token, in the same directory as the namespace file, is
not opened.

mihi does not:

- Spawn processes
- Open network sockets
- Write to the filesystem
- Hold privileged credentials

On AGNOS the first `gpu` probe has an effect outside the calling
process: the kernel also reserves and clears its two blit buffers, if
nothing has blitted yet. The screen does not change.

The realistic threat is **malformed input** from those sources (e.g.,
on a system where `/proc` or `/sys` is simulated, mounted from
untrusted sources, or subject to TOCTOU during the read). Every
probe must validate bounds and integer ranges before consumers see
the result.

## Reporting Vulnerabilities

Report vulnerabilities privately to **security@agnos.dev**. Do not
open public issues for security bugs.

We will acknowledge receipt within 48 hours and provide a timeline
for a fix.
