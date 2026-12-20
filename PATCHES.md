# Local patches on top of brain-hackers/u-boot-brain (branch brain)

## CDC ACM console (cdc-acm-console)

Goal: drive the U-Boot console of a SHARP Brain (PW-SH6/PW-AJ2, i.MX283)
over its microUSB port (USB0 OTG, device mode) from a PC, while keeping
the existing jzsd SD test runner behaviour. eMMC is never exposed or
written; only RAM and the SD card (mmc 1) are touched.

Changes:

- `drivers/usb/gadget/f_acm.c`: backport of the upstream U-Boot CDC ACM
  function driver (added 2022-01, commit fc2b399ac03b, GPL-2.0+),
  adapted to this 2021.07-based tree: legacy ci_udc interrupt handling
  via `usb_gadget_handle_interrupts(0)`, no DM UDC lookup, and
  non-blocking stdio start so the SD runner still runs with no USB
  host connected.
- `drivers/usb/gadget/Kconfig`, `drivers/usb/gadget/Makefile`:
  new `CONFIG_USB_FUNCTION_ACM`.
- `common/stdio.c`, `include/stdio_dev.h`: register `drv_usbacm_init()`.
- `configs/pwsh6_defconfig`: enable CMD_USB/USB/USB_EHCI_HCD (links the
  ehci-mxs low-level init), USB_GADGET/CI_UDC/USB_GADGET_DOWNLOAD,
  USB_FUNCTION_ACM, CONSOLE_MUX, FAT_WRITE, and USB IDs
  (VID 0x0525, PID 0xa4a6, manufacturer "brain-jzsd").
- `include/configs/brain_mx28_common.h`: EHCI_MXS_PORT1 -> PORT0
  (microUSB is USB0), console mux env
  `stdin=serial,usbacm`, `stdout=serial,vga,usbacm`,
  `stderr=serial,vga,usbacm`, and the jzsd SD runner environment
  (preboot/jzmarker/jzone/jzrun/bootcmd) reproduced from the
  previously distributed edsh6exe.bin so this build is a drop-in
  replacement.
- `board/sharp/pwsh6/pwsh6.c`: drop the USB1 overcurrent pad setup and
  GPIO 3_8 output in gadget mode (host supplies VBUS; GPIO 3_8
  function unconfirmed, must not be driven).
- `.github/workflows/build.yml`: CI build of this branch and of the
  unmodified `brain` branch, B000FF packaging (edsh6exe.bin form),
  artifacts with sha256 sums.

Unverified until hardware test: USB0 PHY/VBUS enumeration under
U-Boot, GPIO 3_8 function, ID pin handling, EBOOT size limit.

## Console-only bisect (jz-console)

Hardware result with the ACM+runner build: reboot loop, no COM
enumeration, every test .started/.hang/.done with no .txt.
Direction change: no SD test runner at all. bootdelay=-1 drops
straight to the U-Boot prompt; the PC drives the console over
CDC ACM. SD card only carries edsh6exe.bin.

- brain_mx28_common.h: minimal env (stdin/stdout/stderr mux,
  bootdelay=-1, preboot echo). Runner env (jzrun/jzone/bootcmd)
  and the duplicate linux preboot/bootcmd entries removed;
  the old bootcmd entry also lacked a terminating \\0, which
  silently ate the intended jzsd preboot.
- f_acm.c: poll gadget interrupts in putc/puts before the
  connected check (enumeration could not progress otherwise:
  connected only becomes true after SET_CONFIGURATION, which
  needs interrupt handling), NULL guards, bounded __acm_tx wait.
- pwsh6.c + board Kconfig: CONFIG_JZ_GPIO38 bisect variant
  restores GPIO 3_8=1 in case it is a VBUS/PHY switch.
- defconfigs pwsh6_console{,_gpio}_defconfig; CI builds both.
