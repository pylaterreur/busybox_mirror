# *: fix five cases of undefined behavior which UBSan reports

- Only on the fork: https://github.com/pylaterreur/busybox_mirror/pull/52
- State: open
- Opened: 2026-12-31T14:05:20Z
- Branch: `ubsan-reports`
- Commit: `7277660a66153db279769566c68e1c6a802ebb35`

In a gcc build with `CONFIG_DEBUG_SANITIZE`, 27 tests fail on master only because UBSan prints a report to stderr: 12 tests of printf, 9 of mkfs.vfat and 6 of time. With this change they pass.

**Impact:** none that I know of, gcc and clang make working code from all five. The point is that real errors are easier to see in a build with sanitizers.

Five small commits:

1. **libbb:** `MAXINT`, `MININT` and `OFF_T_MAX` shift a 1 into the sign bit of a signed type. They shift an unsigned number now. This fixes the tests of mkfs.vfat and time (which run `sleep`).
2. **printf:** if the format has no `*`, `have_width - 1` is NULL - 1.
3. **sed:** after the last line of a command, `eol + 1` is NULL + 1. Only clang's UBSan reports it: with clang, the test "sed understands duplicate file name" fails on master, too.
4. **tls:** the AES key expansion shifts a byte by 24 bits as an `int`.
5. **telnet:** the same happens with the first byte, 255, when it sends the terminal type or the user name.

**Tests:** the existing ones, with gcc 15.2 (with `ASAN_OPTIONS=detect_leaks=0`) and clang 21. I also compared the macros with the values of `limits.h` for 12 integer types, on 64 and 32 bits. No test covers the change of telnet: there I used a server which asks for the terminal type and the user name. The answers are the same as before, and UBSan no longer reports the two shifts.

This does not make UBSan silent: awk.c and volume_id/fat.c, for example, still have reports of other kinds.

**Size** (gcc): 1, 4 and 5 do not change the code, on x86_64 and i386. In total it is 0 bytes on x86_64 (printf -4, sed +4) and +8 on i386 (printf).

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01GwUvhmzgfkiZ6vo4uGyesN

