# *: don't cast pointers which may be unaligned

- Only on the fork: https://github.com/pylaterreur/busybox_mirror/pull/54
- State: open
- Opened: 2026-12-31T14:18:25Z
- Branch: `unaligned-moves`
- Commit: `6481c480ee58e537b4b5523a83cf85e5d9e64937`

On CPUs which need alignment, `move_to_unaligned32(p, v)` and the other macros of this family are `memcpy()`. Four functions cast `p` to a pointer to a wider type first (`uint16_t *`, `uint32_t *` or `long *`). Clang then takes it for an aligned pointer and makes one 16-bit, 32-bit or 64-bit access. gcc 4.3.4 did the same, see the comment at `struct type_and_class` in `dnsd.c`.

**Fix:** remove the casts. In the AES code, the cast was harmless, because all keys which it gets are aligned.

### Tests

I found this with clang 21 for sparc64, and ran the programs with `qemu-sparc64`, not on real hardware:

| | before | after |
|---|---|---|
| `dnsd`, answer for a name with an odd length | bus error | right answer |
| `udhcpd`, `opt staticroutes 10.0.0.0/8 10.127.0.1` | bus error | starts |
| `sha3sum`, input in odd pieces from a pipe, `CONFIG_SHA3_SMALL=0` | bus error | right sum |

Nothing changes with gcc, and with clang on x86: the four object files are the same, byte by byte. I compared them with gcc 15 for x86_64, i386, ARM, aarch64, powerpc, ppc64, riscv64, s390x and sparc64, and with clang 21 for x86_64, i386 and ARMv7.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01GwUvhmzgfkiZ6vo4uGyesN

