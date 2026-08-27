<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/zibudi/.github/master/banner-dark.png">
    <img src="https://raw.githubusercontent.com/zibudi/.github/master/banner-light.png" width="440" alt="zibudi — Zig Build Distro">
  </picture>
</p>

A Linux distro described in Zig.

Your OS is a `build.zig`. The installer boots as PID 1, picks a disk, joins wifi,
and takes the rest as a git URL.

### Why

Nix made you learn a language that only configures Nix. zibudi uses the one you'd
already reach for to build the software — same compiler, same build system, same
package manager.

### Rules

**From source, pinned, verified.** No system binaries. If it needs cpio, we build
cpio. If that needs make, we build make.

**Borrow correctness, hand-write glue.** Archive formats, wire protocols,
compression — use the implementation already known to be right. Zig is the
connective tissue.

**Look like the original.** The kernel build is the commands the kernel
documents, in that order. Every deviation is a proof we pay for twice: once to
write, once each time either side moves.

---

An experiment to find out whether this is possible, not a promise that it is.
The kernel builds and boots. Nothing here is finished.
