---
title: "How to find the address of a function from a Linux executable"
description: "This article organizes the differences between ELF addresses, file offsets, and runtime addresses, and explains the verification procedure using `nm`, `readelf`, and `/proc/<PID>/maps`, using Git's `cmd_clone` as an example."
pubDatetime: 2026-11-30T14:50:00+09:00
---
For a compiled Linux executable, the answer to where a function is located depends on what you're looking for. The **ELF address** is the value recorded in the executable file, the **file offset** is the byte position from the beginning of the file, and the **runtime address** is the position in the memory of the running process.

First, search for the function name with `nm`; if the symbol table has been stripped, obtain the address from debug information from the same build. From there, use `readelf` to find the position within the file, and `/proc/<PID>/maps` to find the position in the memory of the running process.

A concrete example is Git's `cmd_clone`. I examined the same function in a local Git and in the Rocky Linux 9 distribution version, following the procedure depending on whether the symbol table is present.

| Executable examined | Version | ELF address of `cmd_clone` | Offset within file | Example runtime address |
| --- | --- | --- | --- | --- |
| `/usr/local/bin/git` on test environment | 2.56.1, x86_64 | `0x50bb0` | `0x50bb0` | `0x55fc561c0bb0` |
| `/usr/bin/git` from Rocky Linux 9 AppStream | 2.52.0-1.el9, x86_64 | `0x523a0` | `0x523a0` | `0x555d3325f3a0` |

## 1. Examine the Git that runs locally

If there are multiple Git installations on the same machine, the order of `PATH` determines which one is selected. First, check the candidates with `type -a git` and identify the file actually used. Below is an example when `git` is found as an executable file.

```bash
type -a git
git_bin=$(readlink -f "$(command -v git)")
printf '%s\n' "$git_bin"
"$git_bin" --version
file "$git_bin"
nm --defined-only "$git_bin" | awk '$3 == "cmd_clone"'
```

On the test environment, `/usr/local/bin/git` was selected, and `nm` produced the following line.

```text
0000000000050bb0 T cmd_clone
```

The leftmost column is the address. `T` indicates a symbol in the executable code area. Filtering the function name with an exact match allows you to exclude `cmd_clone.cold` in the same binary.

```bash
objdump -d --start-address=0x50bb0 --stop-address=0x50bc8 "$git_bin"
addr2line -f -e "$git_bin" 0x50bb0
```

With `objdump`, the first instruction `push %r15` was displayed following `0000000000050bb0 <cmd_clone>:`. Since debug information was included, `addr2line` also confirmed the source location at build time, `builtin/clone.c:873`.

## 2. Expand and examine the official Rocky Linux 9 RPM

I examined the x86_64 version from Rocky Linux 9 AppStream. `/usr/bin/git` is in the `git-core` RPM, and the corresponding symbols are in the `git-core-debuginfo` RPM. For verification, I used the combination of version `2.52.0-1.el9.x86_64`. [List of Git distribution](https://download.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/Packages/g/) · [List of debug information distribution](https://downloads.rockylinux.org/pub/rocky/9.9/AppStream/x86_64/debug/tree/Packages/g/)

The following uses `curl`, `rpm2cpio`, `cpio`, and `binutils`. Since you are only expanding into a working directory, there is no need to install Git on the target machine.

```bash
mkdir -p rocky9-git-check
cd rocky9-git-check
ver=2.52.0-1.el9.x86_64
rpm_dir=https://download.rockylinux.org/pub/rocky/9/AppStream/x86_64/os/Packages/g
debug_dir=https://downloads.rockylinux.org/pub/rocky/9.9/AppStream/x86_64/debug/tree/Packages/g

curl -fLO "$rpm_dir/git-core-$ver.rpm"
curl -fLO "$debug_dir/git-core-debuginfo-$ver.rpm"
sha256sum "git-core-$ver.rpm" "git-core-debuginfo-$ver.rpm"

rpm2cpio "git-core-$ver.rpm" | cpio -idm --no-absolute-filenames
rpm2cpio "git-core-debuginfo-$ver.rpm" | cpio -idm --no-absolute-filenames

bin=usr/bin/git
debug="usr/lib/debug/usr/bin/git-$ver.debug"
file "$bin"
readelf -n "$bin" "$debug" | grep -E 'File:|Build ID:'
nm --defined-only "$debug" | awk '$3 == "cmd_clone"'
```

With `file`, the main binary is shown as `stripped`. Since the normal symbol table has been removed, pass the debug file from the same build to `nm`. The Build ID is a value that identifies the build, and both the main binary and debug file in this case had the ID `10feb5c753e407914d7a42404c1dc3af1affafad`.

```text
00000000000523a0 T cmd_clone
```

Next, disassemble `0x523a0` in the main binary and verify the instruction there. In the output from the main binary, function names may be omitted or shown as offsets from a nearby different symbol. Use the `nm` result from the debug file for name matching.

```bash
objdump -d --start-address=0x523a0 --stop-address=0x523ae "$bin"
```

```text
523a0:  f3 0f 1e fa  endbr64
523a4:  41 57        push %r15
```

### Calculate the offset within the file

Use `readelf -lW` to find the `LOAD` line that contains the target address. In the Rocky Linux 9 version, the line containing the executable code had both virtual address and file offset equal to `0x1e000`.

```bash
readelf -lW "$bin" | awk '$1 == "LOAD"'
```

The position within the file is found by `function's ELF address − LOAD's virtual address + LOAD's file offset`. In this example, `0x523a0 − 0x1e000 + 0x1e000 = 0x523a0`. When examining a different build, you can calculate it from the values on the relevant `LOAD` line.

## 3. Check the address at runtime

Both binaries are PIE (position-independent executable). On an environment with ASLR enabled, the load location in memory changes with each invocation. For both binaries in this case, the virtual address and file offset of the first `LOAD` are both zero, so the start address of the line with offset `00000000` in `/proc/<PID>/maps` can be used as the base.

The following script can run on a Linux environment where the extracted Git is executable. It waits for input from `git hash-object --stdin`, reads the memory layout, and confirms that the target address is within an executable region. No call to `cmd_clone` is required.

```bash
python3 - "$bin" 0x523a0 <<'PY'
from pathlib import Path
import subprocess
import sys
import time

binary = str(Path(sys.argv[1]).resolve(strict=True))
symbol = int(sys.argv[2], 16)

with subprocess.Popen([binary, "hash-object", "--stdin"],
                      stdin=subprocess.PIPE) as proc:
    try:
        maps_path = Path(f"/proc/{proc.pid}/maps")
        for _ in range(100):
            rows = [line.split(maxsplit=5)
                    for line in maps_path.read_text().splitlines()]
            mappings = [row for row in rows
                        if len(row) == 6 and row[5] == binary]
            base_row = next((row for row in mappings
                             if int(row[2], 16) == 0), None)
            if base_row and any("x" in row[1] for row in mappings):
                break
            time.sleep(0.01)
        else:
            raise RuntimeError("could not confirm git's memory layout")

        base = int(base_row[0].split("-")[0], 16)
        address = base + symbol
        executable_ranges = [tuple(int(value, 16) for value in row[0].split("-"))
                             for row in mappings if "x" in row[1]]
        if not any(start <= address < end for start, end in executable_ranges):
            raise RuntimeError("calculated address is outside an executable region")
        print(f"base={base:#x} cmd_clone={address:#x}")
    finally:
        if proc.poll() is None:
            proc.terminate()
PY
```

In one example when launching the Rocky Linux 9 version, the result was `0x555d3320d000 + 0x523a0 = 0x555d3325f3a0`. To try the same procedure with the local version, replace the first argument with `"$git_bin"` and the second with `0x50bb0`. In another launch of the local version, `0x55d92c82abb0` was also observed.

## 4. Install debuginfo on Rocky Linux 9

When using GDB to examine the `/usr/bin/git` already in use on a Rocky Linux 9 system, `dnf debuginfo-install` is convenient. After confirming which package provides the executable with `rpm -qf`, obtain the debug information for the same build as `git-core`. [DNF debuginfo-install manual](https://dnf-plugins-core.readthedocs.io/en/stable/debuginfo-install.html)

```bash
rpm -qf /usr/bin/git
sudo dnf install dnf-plugins-core
sudo dnf debuginfo-install git-core
rpm -q git-core git-core-debuginfo
```

With the final `rpm -q`, confirm that the version, release, and architecture match. GDB can display the ELF address of `cmd_clone`. If GDB is not installed, install it with `sudo dnf install gdb`. [Explanation of GDB and debuginfo on Red Hat Enterprise Linux 9](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/developing_c_and_cpp_applications_in_rhel_9/debugging-applications_developing-applications)

```bash
gdb -q -batch -ex 'info address cmd_clone' /usr/bin/git
```

If the Build ID matches that of `2.52.0-1.el9.x86_64` from this example, the displayed address will be `0x523a0`.

If no matching package is found, check the configuration of the AppStream debug repository with `dnf repolist --all | grep -Ei 'appstream|debug'`. For older builds, you can obtain the RPM of the same version and architecture from the official archive and install it with `sudo dnf install ./パッケージ名.rpm`. [Rocky Linux Vault](https://download.rockylinux.org/vault/rocky/)

## SHA-256 of the RPMs used for verification

```text
e5aa5fb7f8fa9229ea6e85a7bbf14452d44d01a317f85df329b6aa573063c67c  git-core-2.52.0-1.el9.x86_64.rpm
934622bcde23369dea5b53e4b68c22bf464198224ef9d0aa0881a28d114528fb  git-core-debuginfo-2.52.0-1.el9.x86_64.rpm
```
