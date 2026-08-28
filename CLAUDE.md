# zibudi

A Linux distro described in zig. The installer is the product: one zig program
running as PID 1 that picks a disk, joins wifi, and takes an OS as a git URL.
It is the only fixed artifact zibudi ships; everything else is generated from a
user's build.zig. Multi-repo, all public (zig cannot fetch over git+ssh).

## Principles

### 1. The smallest correct thing

Fewer lines beats more abstraction. Delete what is not needed rather than keep
it in case. No READMEs, no generated documentation, no comments in code. The code
should be elegant and self describing.

What does not belong gets its own repo instead of an apology in a comment. The
installer stays small because the Alpine download lives in `zibudi/linux`,
which is free to be ugly behind a clean surface.

### 2. From source, pinned, verified

No system binaries. If cpio is needed, build cpio; if that needs make, build
make. External inputs are pinned to an exact version and checked by digest.
Forks are real forks, so the diff against upstream *is* the contribution, and
upstream-worthy fixes stay separate commits that could be sent back.

### 3. Borrow correctness, hand-write glue

Anything with a spec -- archive formats, wire protocols, compression -- uses
the implementation already known to be right; being subtly wrong there fails
silently. Zig is for the connective tissue. Prefer a function call to a
process boundary.

### 4. Look like the original

Code that resembles what it replaces is checked by reading the two side by
side. Code that does not owes a proof, and we pay for that proof when we
write it and again every time either side moves.

The kernel build is the commands the kernel documents, in that order, so it
can be read against them. Replacing merge_config.sh with an append cost a
build and a byte-for-byte comparison to justify -- that comparison was the
price of the deviation, not evidence of quality. A hand-written downloader
has no original to be read beside at all, which is how it carried a
quadratic buffer into CI.

Prefer whatever already does the whole job. Its shape comes free.


