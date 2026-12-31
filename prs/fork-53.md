# libbb: fix wrong SHA-3 hashes of 32-bit builds with -O2 or -O3

- Only on the fork: https://github.com/pylaterreur/busybox_mirror/pull/53
- State: open
- Opened: 2026-12-31T14:11:32Z
- Branch: `hash-wbuffer-aliasing`
- Commit: `c64f232245f2c73fc9378136230fca613e9f84a6`

`sha3sum` prints only wrong hashes if BusyBox is built for a 32-bit CPU with one of these compilers and `CONFIG_EXTRA_CFLAGS`:

| Compiler | Flags | Configuration |
|---|---|---|
| gcc 11 to 16 | `-O3` | `CONFIG_SHA3_SMALL=0` |
| clang 11 to 22 | `-O2` | `CONFIG_SHA3_SMALL=0` |
| clang 11 to 15 | `-O3` | default |

I saw it on i386, and with gcc 15 on 32-bit ARM and powerpc, too (with `qemu`). The default flags, which optimize for size, and x86_64 aren't affected. I know of no distribution which builds it like this.

**Cause:** the 32-bit code of sha3 accesses its state, an array of `uint64_t`s, as `uint32_t`s and as `long`s. The aliasing rules of C don't allow this: the compiler may use old contents, and then the hash is wrong.

md5, sha1, sha256 and sha512 have the same error: they fill `wbuffer[]`, an array of `uint8_t`s, then read it as `uint32_t`s or `uint64_t`s. For these, only the new unit tests fail, and only with limits for inlining which nobody uses (see below).

**Fix:**

1. `platform.h`: `FIX_ALIASING` is only set for gcc 4.4 and later. Clang says that it is gcc 4.2, so there, `bb__aliased_uint32_t` and the other `bb__aliased_*` types are ordinary types. But clang uses the aliasing rules, too, and it has `__may_alias__`. I know of nothing which this commit alone repairs. It is here because the second one has no effect with clang without it.
2. The hash functions use the `bb__aliased_*` types for these accesses.

### Size

With gcc 15 and the default configuration, the machine code stays the same: on x86_64 (default flags, `-O2`, `-O3`), i386, ARM, AArch64, s390x, sparc64, powerpc and riscv64. With clang 21, all changes come from the first commit, because all types with `FIX_ALIASING` now have an effect:

| Flags | Size |
|---|---|
| default | +39 bytes |
| `-O2` | -119 bytes |
| `-O3` | +17 bytes |
| `-O2 -flto` | -144 bytes |
| `-m32 -O2` | +99 bytes |

### Tests

New unit tests with the examples of RFC 1321, FIPS 180-2 and NIST (SHA-3). The one for sha3 fails before the fix in the builds of the first table. The others fail here:

| Hash | Compiler | Flags |
|---|---|---|
| sha512 | gcc 15 and 16, x86_64 | `-O2 -finline-limit=600` |
| md5, sha1, sha256, sha512, without `CONFIG_SHA1_HWACCEL` and `CONFIG_SHA256_HWACCEL` | gcc 15 and 16, x86_64 | `-O2 -finline-limit=20000 --param early-inlining-insns=5000 --param max-early-inliner-iterations=10` |

With both commits, all of them pass, and `sha3sum` is right with gcc 11 to 16 and clang 11 to 22. I checked it with Python's `hashlib`: if `/bin/sh` is dash, `make check` doesn't notice wrong SHA-3 hashes (https://github.com/pylaterreur/busybox_mirror/pull/51).

One exception: on i386 with clang 21, `-O2` or `-O3` and `CONFIG_SHA1_SMALL=0`, the new test of sha1 crashes because of another old error. The assembler code takes its argument from `%eax` without telling the compiler, and this goes wrong when clang inlines the function. BusyBox itself only calls it through a pointer, so there it works. The fix will be a separate PR.

With clang 21 and the flags of the size table, `make check` gives the same results as before. Two tests aren't counted, they fail sometimes with every build: "mount RO loop" (https://redirect.github.com/vda-linux/busybox_mirror/pull/87) and, if the machine is busy, `uhttpd-tls-keepalive-openssl` (https://redirect.github.com/vda-linux/busybox_mirror/pull/88).

https://redirect.github.com/vda-linux/busybox_mirror/pull/106 and https://redirect.github.com/vda-linux/busybox_mirror/pull/120 fix the same kind of error in the TLS code. This one merges with both of them without conflicts, and doesn't need them.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01GwUvhmzgfkiZ6vo4uGyesN

