This document describes how the current proof-of-concept version can be installed to the internal disk of the workstation.
* The documentation is published purely as a basis for further discussions and feedback.
* This is not an official statement of a final or approved installation method.
* In the example the `digabi2-bootc` image will be started along Ubuntu 24.04, installed with YTL Linux installation script.

# Step 1: Create a 10G disk partition

The current disk image is 8G. If you create a 10G partition you can be sure you won't overwrite any existing partition data.

Since the YTL Linux installation consumes whole disk, the existing root partition must be shrinked.

# Step 2: Add boot option to existing OS

If you finalised the shrinkin process with your existing OS you might find handy to write the required GRUB configuration at this point. Of course, this can be done as the last step, after preparing the `digabi2-bootc` partition.

As root, add GRUB configuration file:

```
cat << EOF
menuentry 'Digabi2' {
   search --no-floppy --label root --set=root
   chainloader /EFI/fedora/grubx64.efi
   boot
}
EOF
```

As root, update GRUB configuration:

```
update-grub
```

In this grub configuration, the GRUB found on the digabi2-bootc partition is booted (chainloader). The reason for this is that the current digabi2-bootc implementation uses [RedHat's Boot Loader Specification](https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/8/html/managing_monitoring_and_updating_the_kernel/assembly_building-a-customized-boot-menu_managing-monitoring-and-updating-the-kernel) to create boot options, which does not require the GRUB `blscfg` module to be found in YTL Linux's GRUB.

There are multiple ways to make this process more straightforward later.

# Step 3: Write data to partition

1. Install 7-zip which will be used to unpack the disk partitions from the disk image: `sudo apt install 7zip`
1. Download the latest disk image: `wget https://dl.abitti.fi/linux/digabi2-bootc.iso` and check the disk sha256sum
1. Unpack the three partitions from the disk image: `7z -aou x digabi2-bootc.iso`
1. You'll get three files while the `1.EFI-SYSTEM.img` and `2.root.img` are needed below
1. Write the `2.root.img` to the target disk partition (replace `TARGET-PARTITION` with your partition device node): `sudo dd if=2.root.img of=/dev/TARGET-PARTITION bs=10240 status=progress`
1. Create a temporary mount point & mount the newly written filesystem for unpacking EFI partition content: `mkdir /tmp/target && sudo mount /dev/TARGET-PARTITION /tmp/target`
1. Unpack the `1.EFI-SYSTEM.img` to the mounted filesystem: `sudo 7z x -aoa -o/tmp/target 1.EFI-SYSTEM.img`
1. Now the `/tmp/target` should contain three directories: `EFI`, `boot` ja `ostree`

Reboot and profit!

# Updating

Repeat steps 2 and 3 to update.

# Discussion

At the moment, the process above cannot be used to boot `digabi2-bootc` using Windows Bootloader. This is because the Linux partition uses `btrfs` format, which is not readable by Windows Bootloader. Hence, it cannot chainload the GRUB binary in that partition.


