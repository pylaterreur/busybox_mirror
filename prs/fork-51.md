# testsuite: test the SHA applets if /bin/sh is dash, too

- Only on the fork: https://github.com/pylaterreur/busybox_mirror/pull/51
- State: open
- Opened: 2026-12-31T14:05:00Z
- Branch: `testsuite-sha-sums`
- Commit: `0f7f41c42443ace6c45c86b8a6258f61b3ea8488`

On Debian and Ubuntu, `make check` does not notice if `sha256sum`, `sha384sum`, `sha512sum` or `sha3sum` is broken. Their tests, and most of those of `sha1sum`, test `md5sum` instead:

```
$ ./runtest sha256sum
PASS: md5sum
PASS: md5sum -c EMPTY
```

**Cause:** they run `. ./md5sum.tests sha256sum HASH`. `/bin/sh` is dash there, which ignores the arguments of `.`, and `md5sum.tests` without arguments tests `md5sum`.

**Fix:** set the arguments with `set --` before. Also, `md5sum.tests` counts its failures with `$((FAILCOUNT++))`. dash doesn't support `++`, and stopped at the first failure.

### Tests

With a binary whose `sha3sum` prints wrong hashes (gcc 15, `-m32 -O3`, `CONFIG_SHA3_SMALL=0`):

| `/bin/sh` | master | this PR |
|---|---|---|
| dash | all tests pass, `md5sum` is tested ten times | `FAIL: sha3sum` |
| bash | `FAIL: sha3sum` | `FAIL: sha3sum` |
| busybox ash | `FAIL: sha3sum` | `FAIL: sha3sum` |

With a correct binary, all tests pass with all three shells, and each applet is tested. The expected hashes in these files are right: Python's `hashlib` computes the same ones.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01GwUvhmzgfkiZ6vo4uGyesN

