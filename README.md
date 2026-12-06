# Case Study 14: Race Condition Demonstration in xv6

This project runs the demonstration inside xv6 RISC-V. Two xv6 processes enter a test-only kernel free list from two QEMU harts. It compares an unlocked race, a global spinlock, and per-CPU free lists. The production allocator also uses one locked free list per CPU and steals from another list only when its local list is empty.

## Run it

In Windows PowerShell, start the existing Ubuntu WSL distribution:

```powershell
wsl -d Ubuntu-24.04
```

From the repository root in the Ubuntu shell, build and boot the xv6 image with two harts:

```bash
cd xv6-riscv
make clean
make -j4 DETFLAGS= qemu CPUS=2
```

At the xv6 `$` prompt, run:

```text
racetest
```

Exit QEMU's nographic console with **Ctrl+A**, then **X**.

See `GUIDE_Run_and_Explain_Case_Study_14.md` for setup, code walkthrough, expected output, and troubleshooting. `evidence/xv6_qemu_run.txt` records the earlier two-case run; rerun `racetest` after rebuilding to capture the added per-CPU case.

## Code locations

- `xv6-riscv/kernel/racecheck.c` - controlled unlocked, spinlock, and per-CPU demonstrations plus the ownership audit
- `xv6-riscv/user/racetest.c` - xv6 user program that runs the three cases with two worker processes
- `xv6-riscv/kernel/kalloc.c` - production physical-page allocator with per-CPU locks, local lists, and one-page stealing
- `xv6-riscv/kernel/syscall.c`, `kernel/syscall.h`, `user/usys.pl`, and `user/user.h` - syscall wiring for the test

The demonstrations use separate test-only free lists in the xv6 kernel so the unsafe case cannot corrupt the live allocator. Both corrected cases use xv6 spinlocks. The per-CPU approach reduces competition on a single shared list; stealing still uses the donor CPU's lock.

The xv6 source is the implementation to rebuild. The saved run evidence predates the per-CPU change, so do not present it as a captured result for the added case.
