# kstuff-ng 14.23 — fixed build (SDK crt)

Build of **[ElKerninoStuff 0.1.0](https://github.com/Fenix46/kstuff-ng-14.23/releases/tag/v0.1.0)** (kstuff-ng 14.23 no-TF) whose **only change** is that it is linked against a `crt1.o` compiled from [ps5-payload-dev/sdk](https://github.com/ps5-payload-dev/sdk) **master** (`dfcd88c`, includes `case 0x14230000`) instead of the prebuilt `crt1.o` from SDK release **v0.50**.

## Why

The official v0.1.0 asset is built with SDK v0.50, whose `crt/kernel.c` has no `case 0x14230000`.

On a PS5 with firmware 14.23 the CRT runs `__kernel_init()`, hits the `default:` branch and returns `-ENOSYS` (`-78`). The payload then dies in `payload_terminate()` (`ud2`) **before `main()`**, so `kstuff.elf` exits after ~3 ms with:

```
# signal: 4 (SIGILL)
# proc name: kstuff.elf
# reason: privileged instruction fault
[NPTXO] proc_name: kstuff.elf, exit_time: 3369 usec
```

No notification, no klog lines.

With the master CRT the payload initializes and kstuff runs (`Successfully patched SceShellUI (pid 59)`), verified on retail PS5 14.23 with the elnino (BreadJS) loader on port 9021.

## Notes

- Source: `Fenix46/kstuff-ng-14.23` commit `9727cea`, default Makefile options (`FPKG_FW_14_PLUS=1`, `KSTUFF_KELF_NO_TF=1`, `KSTUFF_FPKG_P2=1`, `KSTUFF_FSELF_P3=1`).
- After kstuff starts, the FPKG patch can still fail at the `alias-1423 gate readback mismatch` on some consoles (issue Fenix46/kstuff-ng-14.23#1). That is unrelated to this CRT fix.
- This is a stop-gap build until a new official release includes the fix.

## Download

See the Releases section: `kstuff.elf`

- Size: 2,062,848 bytes
- SHA-256: `33f0a608f59b7f5f5e5122b42f32752ab87f1a51d579fed653db66eb747011b7`

## Uso / Usage

Send the ELF to your jailbroken PS5's ELF loader on port 9021 (same way as the official kstuff.elf):

```sh
nc -N 192.168.1.96 9021 < kstuff.elf
```
