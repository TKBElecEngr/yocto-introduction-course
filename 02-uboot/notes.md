💻 Homework Solutions for Rpi: U-Boot Build from Source

> I ran every step on my own hardware. I used Claude to explain concepts, help debug problems and draft parts of my notes.

## Task 1.1

- Question: what is the trade-off between a full clone and a shallow, single-branch clone? When would each matter?
  - Answer: a full clone has the entire history of all commits on all branches. A shallow, single-branch clone
    only has the most recent commit for a single branch. Therefore, the full clone occupies much more file storage
    than the shallow, single-branch clone. You might need the full clone during development to switch branches
    or revert history, usually when dealing with undesired behavior or bugs. In a production environment with
    automation it might be better to use the shallow, single-branch clone since it is faster to clone and doesn't
    require as much disk space.
  - I used the command `git clone --branch v2026.10 --depth 1 https://github.com/u-boot/u-boot.git` to download
    only that tag's commit instead of the full history, which is much faster for big repos like U-Boot or the kernel.
  
## Task 1.2 — Identify your board. Read doc/board/broadcom/raspberrypi.rst in the source tree.

- Write down your board's architecture (32-bit vs 64-bit).
  - Answer: 64-bit
- Write down the defconfig name for your model.
  - Answer: `rpi_4_defconfig`

## Task 1.3 — Install the toolchain. Read doc/build/gcc.rst and follow the instructions for your Linux distribution and the cross-compiler for your architecture.

- Decision: a 32-bit Rpi needs the ARM32 cross toolchain; a 64-bit Rpi needs the ARM64 one. Which does your board need (from Task 1.2)?
- Answer: my Raspberry Pi 4 build is 64-bit, so it needs the ARM64 cross toolchain.
- I installed Ubuntu's cross-compiler: `sudo apt-get install gcc gcc-aarch64-linux-gnu`
- Version: `aarch64-linux-gnu-gcc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`

## Task 1.4 — Configure the build.

- I ran `make O=./build rpi_4_defconfig`.

## Task 1.5 — Point the build at your cross-compiler.

- `ARCH` names the target architecture. The answer key uses `ARCH=arm64`, but with
  v2026.10 that fails with `asm/arch/timer.h: No such file or directory`, because U-Boot
  keeps 64-bit ARM code under `arch/arm`. `ARCH=arm` works, and so does leaving it unset.
  The defconfig selects 64-bit with `CONFIG_ARM64=y`.
- `CROSS_COMPILE` names the toolchain. I used `CROSS_COMPILE=aarch64-linux-gnu-`.
- Complete build command: `make O=build CROSS_COMPILE=aarch64-linux-gnu- ARCH=arm -j$(nproc)`

## Task 1.6 — Build, then collect the outputs.

- Outputs are ./build/u-boot.bin and ./build/arch/arm/dts/bcm2711-rpi-4-b.dtb.
- DTB pattern is `<chip-make><chip-model>-rpi-<rpi-model>-<rpi-revision>.dtb`. The file for a Raspberry Pi 2 Model B is `bcm2836-rpi-2-b.dtb`.

## Task 2.1

- I cloned the firmware repo: `git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git`

## Task 2.2

- `cp firmware/boot/start4.elf firmware/boot/fixup4.dat rpi4-boot/`
- `cp firmware/boot/overlays/disable-bt.dtbo rpi4-boot/overlays/`
- Question: which of these does the Rpi 4 need, and which does it skip? Why is the start*.elf filename different across models?
- Answer: Rpi 4 skips `bootcode.bin`. The firmware is built for a specific chip, and the Pi 4's chip (BCM2711) can't run the
  build for the Pi 1/2/3. Each model's bootloader looks for a fixed filename: `start.elf` on the
  Pi 1/2/3 and `start4.elf` on the Pi 4. Separate names let both builds sit on the same SD card,
  so one card can boot any of these models.

## Task 2.3

- My `config.txt` was

  ```ini
  enable_uart=1
  kernel=u-boot.bin
  arm_64bit=1
  dtoverlay=disable-bt
  ```

## Task 2.4 — Find and format the SD card.

- I found the card with `lsblk`. It appeared as `/dev/sda`: a 29.7 GiB removable USB disk with one
  partition, `/dev/sda1`. My system drive is `/dev/nvme0n1`, so the two were easy to tell apart.
- Ubuntu had mounted the card automatically, so I unmounted it first: `sudo umount /dev/sda1`
- I created the MS-DOS label and a single partition filling the card, starting at 1 MiB for alignment:
  `sudo parted /dev/sda --script mklabel msdos mkpart primary fat32 1MiB 100%`
  - `fat32` here only sets the partition type. It does not create a filesystem.
- I formatted the partition as FAT32: `sudo mkfs.vfat -F 32 -n BOOT /dev/sda1`
- I checked the result with `sudo parted /dev/sda print` and `lsblk -f /dev/sda`:

  ```text
  Partition Table: msdos
  Number  Start   End     Size    Type     File system  Flags
   1      1049kB  31.9GB  31.9GB  primary  fat32        lba

  NAME   FSTYPE FSVER LABEL UUID
  sda
  └─sda1 vfat   FAT32 BOOT  CA3A-8573
  ```

- Problem: I first ran `parted` on `/dev/sda1` and got `Partition(s) 1, 2, 3, ... have been written, but
  we have been unable to inform the kernel of the change`.
  - Cause: a partition table belongs to the whole disk (`/dev/sda`), not to a partition (`/dev/sda1`).
  - Fix: I ran `parted` on `/dev/sda`, then `mkfs.vfat` on `/dev/sda1`. No reboot was needed.

## Task 2.5 — Copy the boot files and flash.

- I ran these from my `rpi4-boot` working folder:

  ```bash
  sudo mkdir -p /mnt/rpi4-boot
  sudo mount /dev/sda1 /mnt/rpi4-boot
  sudo cp -r bcm2711-rpi-4-b.dtb config.txt fixup4.dat overlays start4.elf u-boot.bin /mnt/rpi4-boot/
  sync
  sudo umount /mnt/rpi4-boot
  ```

## Task 2.6 — Boot the board.

- I connected the serial adapter (GND to pin 6, RX to pin 8, TX to pin 10) and ran `tio /dev/ttyUSB0`.
- Problem: `tio` showed nothing at first, because my user had no permission to open `/dev/ttyUSB0`.
  - Fix: `sudo usermod -aG dialout $USER`, then start a new login session.
- Boot output:

```text
U-Boot 2026.10 (Dec 29 2026 - 15:05:45 -0500)

DRAM:  3.9 GiB
RPI 4 Model B (0xc03115)
Core:  178 devices, 18 uclasses, devicetree: board
MMC:   mmc@7e300000: 0, mmc@7e340000: 1
Card did not respond to voltage select! : -110
** Bad device specification mmc 0 **
In:    serial,usbkbd
Out:   serial,vidconsole
Err:   serial,vidconsole
Net:   eth0: ethernet@7d580000

PCIe BRCM: link up, 5.0 Gbps x1 (SSC)
starting USB...
USB XHCI 1.00
Bus xhci_pci: 2 USB Device(s) found
       scanning usb for storage devices... 0 Storage Device(s) found
Hit any key to stop autoboot: 0
U-Boot> 
```
