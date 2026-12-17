# grub-stable-map

A small patch to GRUB 2.14 that makes EFI page allocations deterministic enough for Linux hibernation on a Framework Laptop 13 (12th Gen Intel, Insyde BIOS).

The firmware places an 8 KB ACPI data region at a different address on almost every boot when GRUB allocates from the top of low RAM. Linux stores an MD5 of the e820 map in the hibernation image and refuses to resume when the map differs (`Hibernate inconsistent memory map detected!`). This patch:

- takes GRUB's heap and other page allocations from a fixed window at `0x10000000`
- holds the band `0x30000000`–`0x3c200000`, where that ACPI region slides, until the kernel is started
- releases the band immediately before `StartImage`

`embed.cfg` loads only the internal root filesystem (`742d79fc-305e-4d69-9a3d-9f00bd3c1310`). A search of every disk will boot a GParted stick that also has `/boot/grub/grub.cfg`.

The image is installed as `EFI/ubuntu/grubx64-stable.efi` with its own boot entry, `GRUB stable map`. Package updates rewrite the signed `grubx64.efi` and can put the stock Ubuntu entry first. `keep-grub-stable-map` and `99grub-stable-map` put the patched entry back in front after `apt` finishes. A copy of the image is kept at `/usr/local/lib/grub/grubx64-stable.efi`.

## Build

Apply `patches/stable-map.patch` to GRUB 2.14, then:

```sh
./configure --with-platform=efi --target=x86_64 --disable-werror
make
./grub-mkimage -O x86_64-efi -d grub-core -c embed.cfg \
  -o grubx64-stable.efi -p /boot/grub \
  part_gpt part_msdos fat ext2 normal linux configfile \
  search search_fs_uuid search_fs_file search_label \
  gzio test echo cat ls loadenv reboot halt sleep \
  efi_gop all_video video video_fb gfxterm font \
  minicmd gcry_sha256 pbkdf2 password_pbkdf2 \
  luks luks2 cryptodisk loopback chain boot bufio elf
```

Change the UUID in `embed.cfg` before building for another machine.

## Install

```sh
sudo install -m 0644 grubx64-stable.efi /boot/efi/EFI/ubuntu/grubx64-stable.efi
sudo efibootmgr -c -d /dev/nvme0n1 -p 1 -L 'GRUB stable map' \
  -l '\EFI\ubuntu\grubx64-stable.efi'
sudo install -D -m 0755 keep-grub-stable-map /usr/local/sbin/keep-grub-stable-map
sudo install -D -m 0644 grubx64-stable.efi /usr/local/lib/grub/grubx64-stable.efi
sudo install -m 0644 99grub-stable-map /etc/apt/apt.conf.d/99grub-stable-map
```

The stock Ubuntu entry stays in place. If the patched image does not boot, choose Ubuntu from the firmware boot menu.
