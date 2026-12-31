# Backup of my vda-linux/busybox_mirror pull requests

54 pull requests: text, discussion and patches (`git am prs/N.patch`).

| PR | Title | Patch | Copy |
| --- | --- | --- | --- |
| [72](prs/72.md) | update_passwd: treat only a missing /etc/shadow as no shadow file | [patch](prs/72.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/1) |
| [73](prs/73.md) | xz: fix XZ_DYNALLOC to avoid useless memory reallocations | [patch](prs/73.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/2) |
| [74](prs/74.md) | *: use bb_simple_*_msg() for messages without format arguments | [patch](prs/74.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/3) |
| [75](prs/75.md) | tc: Fix compilation with Linux v6.8-rc1 | [patch](prs/75.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/4) |
| [76](prs/76.md) | tls: check the RSA CRT result before using it | [patch](prs/76.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/5) |
| [77](prs/77.md) | tls: fix the borrow in s_pstm_sub() and an over-read in s_pstm_add() | [patch](prs/77.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/6) |
| [78](prs/78.md) | cpio: list hardlinks without data in -t and -v | [patch](prs/78.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/7) |
| [79](prs/79.md) | sed: check branch labels before reading input | [patch](prs/79.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/8) |
| [80](prs/80.md) | testsuite: fix eight tests which fail on master | [patch](prs/80.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/9) |
| [81](prs/81.md) | tls: blind the RSA private key operations | [patch](prs/81.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/10) |
| [82](prs/82.md) | tls: continue with a random premaster secret after a bad RSA padding | [patch](prs/82.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/11) |
| [83](prs/83.md) | tls: accept a ClientHello in a record with any version {03,XX} | [patch](prs/83.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/12) |
| [84](prs/84.md) | libarchive: set directory attributes after all files are extracted | [patch](prs/84.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/13) |
| [87](prs/87.md) | testsuite: fix the tar symlink, mount RO loop and dpkg-deb -e tests | [patch](prs/87.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/14) |
| [88](prs/88.md) | uhttpd: don't leave HTTPS requests in the TLS layer's buffers | [patch](prs/88.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/15) |
| [89](prs/89.md) | tls: fix the build of ssl_server without FEATURE_UHTTPD_HTTPS | [patch](prs/89.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/16) |
| [90](prs/90.md) | rpm: create the hard links and symlinks which data_extract_all() delays | [patch](prs/90.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/17) |
| [91](prs/91.md) | dpkg-deb: restore the mtimes of the extracted files | [patch](prs/91.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/18) |
| [92](prs/92.md) | tls: check the MAC of received records and the peer's Finished | [patch](prs/92.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/19) |
| [93](prs/93.md) | tls: set TCP_NODELAY during the blocking handshakes | [patch](prs/93.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/20) |
| [94](prs/94.md) | tls: send close_notify when tls_run_copy_loop() exits on local EOF | [patch](prs/94.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/21) |
| [95](prs/95.md) | ssl_client: exit on stdin EOF only with -e -s, as before 1.38.0 | [patch](prs/95.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/22) |
| [96](prs/96.md) | wget: do not switch off openssl's certificate check after ftps:// | [patch](prs/96.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/23) |
| [97](prs/97.md) | rpm: fix build on variable page size architectures | [patch](prs/97.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/24) |
| [98](prs/98.md) | uhttpd: don't crash on a NUL byte in the request line | [patch](prs/98.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/25) |
| [99](prs/99.md) | tls: don't use the handshake state after the handshake | [patch](prs/99.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/26) |
| [100](prs/100.md) | tls: contain errors of the crypto code, too | [patch](prs/100.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/27) |
| [101](prs/101.md) | tls: add missing length checks for handshake messages | [patch](prs/101.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/28) |
| [102](prs/102.md) | tls: P256: fix the word order on 64-bit big-endian powerpc | [patch](prs/102.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/29) |
| [103](prs/103.md) | tls: accept server certificates with a secp384r1 key | [patch](prs/103.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/30) |
| [104](prs/104.md) | ls,stat,httpd,awk: don't crash on dates out of range | [patch](prs/104.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/31) |
| [105](prs/105.md) | pgrep/pkill: don't ignore -P, -s, -u and -U | [patch](prs/105.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/32) |
| [106](prs/106.md) | tls: fix wrong AES-GCM tags in gcc -flto builds | [patch](prs/106.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/33) |
| [107](prs/107.md) | tls: client: fail if the server ends the connection in the handshake | [patch](prs/107.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/34) |
| [108](prs/108.md) | tls: server: reject a ClientKeyExchange shorter than the ECDHE key | [patch](prs/108.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/35) |
| [109](prs/109.md) | uhttpd: don't crash on files with out-of-range modification times | [patch](prs/109.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/36) |
| [110](prs/110.md) | ftpd: don't send uninitialized data as the time of a file | [patch](prs/110.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/37) |
| [111](prs/111.md) | nc: don't read past the end of an IPv4 address | [patch](prs/111.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/38) |
| [112](prs/112.md) | date, tar: don't show uninitialized dates | [patch](prs/112.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/47) |
| [113](prs/113.md) | telnet: fix two bugs when the buffer for stdin is full | [patch](prs/113.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/39) |
| [114](prs/114.md) | tls: do not take an empty record for the end of the connection | [patch](prs/114.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/40) |
| [115](prs/115.md) | libbb: hmac: don't use a buffer outside of its scope | [patch](prs/115.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/41) |
| [116](prs/116.md) | uhttpd: fix truncated CGI output over HTTPS and two smaller CGI bugs | [patch](prs/116.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/42) |
| [117](prs/117.md) | wget: don't leave the TLS child behind | [patch](prs/117.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/43) |
| [118](prs/118.md) | testsuite: uhttpd: fix tests which depend on installed programs or on timing | [patch](prs/118.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/44) |
| [119](prs/119.md) | wget: fix --post-data and --post-file | [patch](prs/119.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/45) |
| [120](prs/120.md) | tls: P256: do not break the aliasing rules in the 64-bit code | [patch](prs/120.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/46) |
| [121](prs/121.md) | testsuite/cpio.tests: replace echo with $ECHO | [patch](prs/121.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/48) |
| [122](prs/122.md) | testsuite: archive a file of the test in "cpio uses by default uid/gid" | [patch](prs/122.patch) | [copy](https://github.com/pylaterreur/busybox_mirror/pull/49) |
| [fork-50](prs/fork-50.md) | wget: fix stack overflow in progress bar on FTP resume with unknown size | [patch](prs/fork-50.patch) | [fork only](https://github.com/pylaterreur/busybox_mirror/pull/50) |
| [fork-51](prs/fork-51.md) | testsuite: test the SHA applets if /bin/sh is dash, too | [patch](prs/fork-51.patch) | [fork only](https://github.com/pylaterreur/busybox_mirror/pull/51) |
| [fork-52](prs/fork-52.md) | *: fix five cases of undefined behavior which UBSan reports | [patch](prs/fork-52.patch) | [fork only](https://github.com/pylaterreur/busybox_mirror/pull/52) |
| [fork-53](prs/fork-53.md) | libbb: fix wrong SHA-3 hashes of 32-bit builds with -O2 or -O3 | [patch](prs/fork-53.patch) | [fork only](https://github.com/pylaterreur/busybox_mirror/pull/53) |
| [fork-54](prs/fork-54.md) | *: don't cast pointers which may be unaligned | [patch](prs/fork-54.patch) | [fork only](https://github.com/pylaterreur/busybox_mirror/pull/54) |
