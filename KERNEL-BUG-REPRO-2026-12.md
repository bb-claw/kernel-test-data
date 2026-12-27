# Kernel bug reproduction and learnings, December 2026

Date: 2026-12-25. Follow-up to the top 10 of possible kernel bugs seen between
2026-10-24 and 2026-12-24. Every entry was rebuilt or rebooted from its archived
config, with a control build that differs only in the suspected option or fix.

## Result

- **9 of the 10 are kernel bugs, and all 9 reproduce.**
- **#6 (i386 hang in `160_signal`) is not a kernel bug.** It is a test bug, now explained.
- **#3 (riscv silent boot) now has a root cause:** a new Kconfig bug in 7.4.
- **#5 (driver-remove test) is not a boot hang.** The console disappears and the kernel keeps running.
- **One extra kernel bug was found on the way:** a riscv BPF JIT oops (#11).

| # | Bug | Reproduced on | Control | Fix |
|---|---|---|---|---|
| 1 | Super-I/O probe oops, arm64 + riscv | 7.3.11-rc1 | driver off: 52/52 | known since 2016; attempts in 2019 and 2021 not merged; 15 drivers affected on 7.4 |
| 2 | riscv KVM build, `RISCV_ISA_V=n` | 7.3.11-rc1 | 7.4-rc5 builds | upstream `2ddd9c19780f`, missing in 7.3.y, stable request drafted |
| 3 | riscv silent boot, `SV57=y` + `SV48=n` | 7.4-rc5 | other 3 combinations: 52/52 | `SV57` depends on `SV48`, verified 2026-12-26, not sent; see `~/git/linux-dev/.work/sv57/HANDOFF.md` |
| 4 | `QCOM_SCM` without `IRQ_DOMAIN` | 7.3.10 | - | `select IRQ_DOMAIN`, verified |
| 5 | `DEBUG_TEST_DRIVER_REMOVE` loses the 8250 console | 7.3.11-rc1, i386 + x86_64 | option off: 52/52 | none known |
| 6 | `160_signal` "hang" | any x86 kernel | corrected test: no hang | **test bug**, fix below |
| 7 | riscv vDSO dynamic relocation | 7.3.11-rc1, 7.4-rc5 | `-O2`, or option off: builds | `VDSO_UNALIGNED_PACKED`, patch drafted |
| 8 | `PHY_CADENCE_TORRENT` without regmap | 7.3.11-rc1, 7.4-rc5 | - | `select REGMAP` (not `REGMAP_MMIO`), also Sierra, patch drafted |
| 9 | syscon-reboot handler registered twice | 7.3.11-rc1, riscv | driver-remove off: clean | upstream `808914f0c014` (7.5), not tested here |
| 10 | `cgroup_init()` WARNING, `PROC_FS=n` | 7.3.11-rc1, i386 + arm64 | `PROC_FS=y`: clean | none known |
| 11 | riscv BPF JIT oops, `MODULES=n` (**new**) | 7.3.11-rc1, 7.4-rc5 | `MODULES=y`: 52/52 | fix by Karl Mehltretter (2026-10-16) not merged yet, reply drafted |

"Verified" means the failing config builds or boots with the change applied.

**Update 2026-12-26, second check of every bug.** The sections below still show the first state. Corrections:

- **#1** only happens without a PCI host driver, except for 4 GPIO drivers. 28 driver options are affected on 7.4.
- **#2** confirmed: the bug commit fails, its parent builds. Only 7.3.y lacks the fix.
- **#3** also hits a plain defconfig with only `SV48` turned off, because `SV57` is on by default.
- **#4** does not fail in 7.4, but by luck: `COMPILE_TEST` turns on `PIC32_EVIC`, which selects `IRQ_DOMAIN`. The missing
  dependency is still there.
- **#5** only without PNP. Cause and a tested fix idea are known.
- **#7** was reported three times by the kernel test robot. Fails with GCC 8.5 to 16 at `-Os`.
- **#8** needs `REGMAP`, not `REGMAP_MMIO`. Sierra has the same bug; six more PHY drivers have it in rare configs.
- **#9** is a use-after-free on 7.4 (KASAN), not only a warning. The upstream fix `808914f0c014` causes a new regression:
  `syscon-reboot` fails to probe on riscv, and a machine without firmware reboot hangs. Reported by others already.
- **#10** confirmed, introduced by `035f4f510583`.
- **#11** is not new, a fix is on the list but not merged. Still broken on mainline of 2026-12-24.

**Third pass 2026-12-26: all reports since July searched again** (splats, build errors, KUnit and test failures,
compiler warnings). One more kernel bug, the rest is explained:

| Finding | Result |
|---|---|
| `gpu_buddy` KUnit failure on i386 (July) | **still broken** on 7.4 and mainline; a fix by others exists, not merged; tested, see `.work/gpu-buddy-32bit` |
| iommu page table KUnit failures, x86_64 and riscv (August) | test bug on SMP, still fails on 7.4, check removed for SMP in mainline |
| `REED_SOLOMON` boot "hang" on i386 (July, December) | no hang, the self-test runs for minutes; already off in `rand500config` |
| `myri10ge` build error, arm64 (July) | builds on 7.4 |
| `kunitnsconfig` riscv hang (2026-12-25) | BFD linker with user CFI, known (KT-015) |
| lockdep "non-static key" in `region_alloc_benchmark`, riscv (2026-10-01) | seen once on 7.3-rc5, same config is clean on 7.4; cause unknown |
| Crash in `rest_init` on all archs (2026-10-23) | only 7.2.13-rc1, gone in rc2 |
| `490_bpf`, `350_ns-time`, `400_perf-events` failures | test limits (`NET=n`, `COMPAT_32BIT_TIME=n`, clock that only moves on ticks), fixed by KT-010 on 2026-12-25 |

Drafts and handoffs: `~/git/linux-dev/.work/<topic>/`.

## Setup

- Host: Ryzen laptop, GCC 16, LLD 23, QEMU 11.1. Trees: 7.4-rc5, 7.3.10, 7.3.11-rc1.
- The original failures came mostly from the EPYC host (GCC 12.2, LLD 18).
- Boots used the harness initramfs and `lib/vm.sh`.
- riscv boots needed `CONFIG_RISCV_USER_CFI=n`, see "Also reproduced".
- Each case was run once or twice, not in long loops. The failures looked deterministic.
- Artifacts are in `~/git/kernel-test/build/repro-2026-12/` (gitignored; `make tidyup` may
  delete them). The source trees were not modified; fixes were tested in an exported copy.

## Kernel bugs

### 1. Super-I/O drivers oops on arm64 and riscv

Smallest reproducer: `tinyconfig` profile plus `CONFIG_HWMON=y` and `CONFIG_SENSORS_F71805F=y`.

```
arm64: Unable to handle kernel paging request at virtual address ffffffffc080002e
riscv: Unable to handle kernel paging request at virtual address ff1bffffff00002e
       Kernel panic - not syncing: Attempted to kill init! exitcode=0x0000000b
```

- The driver probes port 0x2e from its init function. Nothing is mapped there on these machines.
- `depends on HAS_IOPORT` does not help, because arm64 and riscv both select it.
- Very likely explains the open FINDINGS.md item "arm64: init crashes with SIGSEGV".
- Next: report to linux-hwmon with the minimal config.

### 2. riscv KVM does not build without vector support

- `get_cpu_vector_context`, `put_cpu_vector_context` and `__kvm_riscv_vector_restore` are undeclared
  in `arch/riscv/kvm/vcpu.c`. Both archived configs reproduce it.
- Introduced by `b5060a4aa33d`. The 7.3.y tree has it, but not the fix.
- The fix was re-created by hand from the upstream commit and makes the config build.
- Next: ask stable to pick `2ddd9c19780f` for 7.3.y.

### 3. riscv: no output at all with `SV57=y` and `SV48=n`

| `RISCV_ISA_SV57` | `RISCV_ISA_SV48` | tinyconfig, 7.4-rc5 | Archived 7.4 runs |
|---|---|---|---|
| y | n | **silent** | **5 of 5 silent** |
| y | y | 52/52 | 45 of 45 boot |
| n | y | 52/52 | 1 of 1 boots |
| n | n | 52/52 | 30 of 32 boot |

- With `SV48=n`, `pgtable_l4_enabled()` is always false. `set_satp_mode()` can still select Sv57,
  which needs that level. The kernel dies before any console exists.
- `SV48=n` only limits the mode if the limit is already Sv48. Without a limit, Sv57 is still tried.
- Introduced by `36de74049ec8` (7.4 merge window). Master still has it.
- The original config boots 52/52 once `SV48=y` is set.
- Likely fix: make `RISCV_ISA_SV57` depend on or select `RISCV_ISA_SV48`. Not tested as a patch.
- Next: report to linux-riscv.

**The other silent boots are not this bug:**

- 32-bit kernels cannot boot in `qemu-system-riscv64`.
- `BUILTIN_DTB=y` with an empty `BUILTIN_DTB_NAME` leaves the kernel without a device tree.
  Reproduced; with `BUILTIN_DTB=n` the same config passes 52/52.
- The 7.4-rc6 `rand500nsconfig` log belongs to a build that failed, so it is probably stale.

### 4. `QCOM_SCM` needs `IRQ_DOMAIN`

- `irq_create_fwspec_mapping` is undeclared in `qcom_scm.c` (i386).
- `select IRQ_DOMAIN` fixes it. This is the patch Julian Braha posted in July; it is not in master.
- 7.4 hides the option on most configs (`50508d3e0abd`), so 7.3.y is the tree that matters.

### 5. `DEBUG_TEST_DRIVER_REMOVE` loses the 8250 console

- The log stops at `legacy bootconsole [uart8250] enabled`, which looks like a hang. It is not.
- With `keep_bootcon` the log continues: `ttyS0` is disabled again during the remove/probe cycle
  and never comes back. The kernel then reaches `/init`:

```
printk: console [ttyS0] disabled
Warning: unable to open an initial console.
Run /init as init process
Kernel panic - not syncing: System is deadlocked on memory
```

- The final out-of-memory panic is probably userspace misbehaving without a console. Not proven.
- Next: exclude the option from random configs, or boot those with `keep_bootcon`.

### 7. riscv vDSO: "dynamic relocations are not supported"

- Needs **both** `CC_OPTIMIZE_FOR_SIZE=y` and `RISCV_EFFICIENT_UNALIGNED_ACCESS=y`.
- At `-Os`, GCC turns `__builtin_memcpy()` in `memcpy_and_zero_src()`
  (`lib/vdso/getrandom.c`) into a real `memcpy` call. The vDSO has no `memcpy`.
- Not a toolchain quirk: same failure with GCC 16 + LLD 23, GCC 16 + BFD, and GCC 12.4 + LLD 18.
- `VDSO_UNALIGNED_PACKED` exists for this problem, but defaults to off when unaligned access is
  efficient. Tested fix in `arch/riscv/Kconfig`:

```diff
+	select VDSO_UNALIGNED_PACKED if CC_IS_GCC
```

- No existing report found. Next: report to linux-riscv.

### 8. `PHY_CADENCE_TORRENT` needs `REGMAP_MMIO`

Fails with `struct regmap_config` and `REG_FIELD` errors. Tested fix in `drivers/phy/cadence/Kconfig`:

```diff
 config PHY_CADENCE_TORRENT
 	select GENERIC_PHY
+	select REGMAP_MMIO
```

### 9. syscon-reboot registers its restart handler twice

- `notifier callback syscon_restart_handle already registered`, WARNING at `kernel/notifier.c:23`.
- The driver never unregisters the handler, so the second probe in the driver-remove test hits it.
- Tests still pass 52/52, so the report shows PASS.

### 10. `cgroup_init()` warns when `PROC_FS=n`

- WARNING at `kernel/cgroup/cgroup.c:6666`: `proc_create_single()` always returns NULL without procfs.
- Harmless. Invisible on the serial console with `quiet`.

### 11. New: riscv BPF JIT oops with `MODULES=n`

Smallest reproducer: `tinyconfig` plus `NET`, `BPF_SYSCALL`, `BPF_JIT`, `BPF_JIT_ALWAYS_ON`, and
`MODULES=n`. Then run `490_bpf`.

```
Unable to handle kernel paging request at virtual address ffffffff78000000
epc : __memset+0x60/0xfe        (called from bpf_prog_pack_alloc)
```

- `pgtable_cache_init()` only preallocates the "bpf/modules" region when `CONFIG_MODULES` is set.
  The JIT uses the same region without modules, so a process can lack that page-table entry.
- Only seen with 39-bit paging. On 7.3.11-rc1 it needs `no4lvl`; the default mode passes 52/52.
  On 7.4 it also happens when `SV48` and `SV57` are both off.
- Tested fix in `arch/riscv/mm/init.c`:

```diff
-	if (IS_ENABLED(CONFIG_MODULES))
+	if (IS_ENABLED(CONFIG_MODULES) || IS_ENABLED(CONFIG_BPF_JIT))
```

- No existing report found, from one web search. Next: report to linux-riscv.

### Also reproduced: riscv vDSO CFI build

`ld.lld: error: unknown argument '-fcf-protection=full'`, then
`'__vdso_alternatives_start_cfi_offset' undeclared`. With GCC 16 this breaks every riscv build here
that leaves `RISCV_USER_CFI` on, on 7.3.11-rc1 and 7.4-rc5, including tinyconfig.

## Not a kernel bug: `160_signal`

**Toybox 0.8.14 `sh` never sets `$!`.** It is empty after every background job.

1. `160_signal` starts a busy loop and stores `bg_pid=$!`, which is empty.
2. Every `/bin/kill` fails with `bad pid ''`, so **no signal is ever sent**.
3. `kill -0 ''` fails too, and the test reads that as "process is dead" and prints `ok`.
4. `wait ''` blocks while the loop leaks memory, until the OOM killer ends it. This happens three
   times per run.

The "hang" is this wait taking longer than the timeout. Archived times for a complete VM run:

| Host | i386 average | i386 maximum | x86_64 average |
|---|---|---|---|
| EPYC | 372 s | 1064 s (timeout: 1080 s) | 195 s |
| Ryzen | 28 s | 38 s | 22 s |

It reproduces on Ryzen as soon as the CPU is busy.

A version that gets the PID from the child ran 20 iterations in seconds, without a stall:

```sh
/bin/sh -c 'echo $$ > /tmp/bgpid; while :; do :; done' &
for w in 1 2 3 4 5 6 7 8 9 10; do [ -s /tmp/bgpid ] || sleep 0.1; done
bg_pid=$(cat /tmp/bgpid)
```

The `kill -0` check needs work as well: it still sees the unreaped zombie, so most results were `skip`.

Two more tests use `$!`:

- `360_ns-setns`: checks `/proc//ns/uts`, so the cross-namespace test always skips.
- `130_fork-exec`: runs `wait ''`, so it does not check that child's exit status.

## Learnings

**Reading failures**

1. **A silent console is not a hang.** Boot again without `quiet` and with `keep_bootcon`.
2. **`ok` is not proof.** `160_signal` passed for months without sending a signal. A test should
   fail when its own setup fails.
3. **An intermittent hang can be a slow test.** Compare run times with the timeout first.
4. **PASS can hide a WARNING.** #9 and #10 both pass 52/52. The report should count kernel WARNINGs.
5. **Classify logs by what they contain.** Oopses without timestamps were counted as silent boots,
   which overstated that bug. The corrected count is 10 in the window and 13 overall.

**Finding the cause**

6. **Compare configs within one kernel series.** Across series, version differences hide the signal.
   Within 7.4, the SV48/SV57 pattern was obvious.
7. **Always build a control.** It corrected the reading of #5 and proved #3, #7 and #11.
8. **Reduce to tinyconfig plus the suspect.** It builds fast, and it is what maintainers need.
9. **A minimal config that passes is information.** #11 needed `BPF_JIT_ALWAYS_ON`; without it the
   JIT is never used.
10. **Try a second toolchain.** It ruled out the compiler for #7 and exposed the CFI build break.

**Harness changes worth making**

11. Fix `$!` in the three tests. This should also cut minutes from every x86 run on EPYC.
12. Exclude from random configs: riscv `32BIT`, `BUILTIN_DTB`, and `DEBUG_TEST_DRIVER_REMOVE` on x86.
13. Do not copy a `dmesg` into the report when the build failed.
14. Print guest OOM kills on the console. `dmesg -n 1` hid the cause of #6.

## Suggested order of work

1. Fix `160_signal`, `360_ns-setns` and `130_fork-exec`.
2. Ask stable to backport the KVM fix (#2).
3. Report #3, #7 and #11 to linux-riscv, and #1 to linux-hwmon.
4. Send the Kconfig patch for #8.

## Links

- #2: [fix](https://github.com/torvalds/linux/commit/2ddd9c19780f), [regression](https://github.com/torvalds/linux/commit/b5060a4aa33d)
- #3: [introducing commit](https://github.com/torvalds/linux/commit/36de74049ec8)
- #4: [IRQ_DOMAIN patch](https://lkml.iu.edu/2607.0/00928.html), [7.4 change](https://github.com/torvalds/linux/commit/50508d3e0abd)
- #7: [`VDSO_UNALIGNED_PACKED`](https://github.com/torvalds/linux/commit/2727aca4439e)
- #9: [fix](https://github.com/torvalds/linux/commit/808914f0c014)
