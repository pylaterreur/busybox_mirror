# wget: fix stack overflow in progress bar on FTP resume with unknown size

- Only on the fork: https://github.com/pylaterreur/busybox_mirror/pull/50
- State: open
- Opened: 2026-12-31T13:28:27Z
- Branch: `progress-bar-overflow`
- Commit: `d9593bca8fdd827680e94354476290edd877ad9d`

`wget -c` from an FTP server which doesn't have the `SIZE` command overflows a stack buffer in the progress bar if less data comes than was there before. wget aborts if it was built with `_FORTIFY_SOURCE`, and crashes without:

```
f                   10100% *** buffer overflow detected ***: terminated
```

**Cause:** if the server doesn't tell the length, `G.content_len` isn't valid: after `REST`, it is `-G.beg_range`. For the last update of the progress bar, `retrieve_file_data()` sets `G.got_clen = 1` all the same. The total size is then too small, and `bb_progress_update()` writes more `*` than fit into `buf[barlength + 1]`.

**Affected:** on master, this happens every time since c558c9e8a. 1.36.1, 1.37.0 and 1.38.0 have the same wrong size and can overflow, too, but rarely. I only read the code of 1.31.1, it is the same. According to the history, the wrong size is there since 2384a357f (1.19.0). 3f868e889 fixed the case that the server reports a smaller size than the local file has, here it reports none.

**The wrong length has a second effect:** wget takes a complete file for an incomplete one. This happens over HTTP, too: after a redirect which has a `Content-Length` before the `Location` (nginx sends them in this order), if the file itself comes without a length. master then downloads the file 21 times, 1.38.0 exits with "connection closed prematurely".

**Fix:** clear `G.content_len` if it wasn't valid. Also limit the bar in `bb_progress_update()`, so that a wrong size can't overflow the buffer there, whoever calls it.

There is one case where wget can't know better: the local file is longer than the file on a server without `SIZE`. `wget -c` now leaves the file as it is and exits with 0, like GNU wget 1.25.0. master did this after 21 tries, 1.38.0 exited with 1.

### Tests

| | master | 1.38.0 | fixed |
|---|---|---|---|
| `wget-ftp-resume-no-size` | aborts | exit code 1 | passes |
| `wget-redirect-no-length` | downloads the file 21 times | exit code 1 | passes |
| unit test for `bb_progress_update()` with a wrong size | aborts | aborts | passes |

The first two are new in `testsuite/wget/`. They need `CONFIG_FEATURE_UNIX_LOCAL=y`, which isn't in the default config, because they use a UNIX socket instead of a TCP port. The code of the unit test needs `CONFIG_UNIT_TEST=y`.

The patch for the two C files applies to 1.36.1, 1.37.0 and 1.38.0 without changes, and the tests pass there. There are no conflicts with https://redirect.github.com/vda-linux/busybox_mirror/pull/117 and https://redirect.github.com/vda-linux/busybox_mirror/pull/119, which change `wget.c`, too.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01GwUvhmzgfkiZ6vo4uGyesN

