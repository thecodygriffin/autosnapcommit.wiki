# Job Story
When using KVM/QEMU virtualization, I want the ability to automate the creation and maintenance of regular snapshots using libvirt, so that I do not have to do so manually.

# Assumptions
1. The virtual machine uses KVM/QEMU
2. All interactions with the virtual machine use libvirt
3. The virtual machine's host may have AppArmor installed
4. External, disk-only snapshots are preferred over internal, memory-state snapshots
5. External, disk-only snapshots due not require the maintenance of metadata
6. External, disk-only snapshots can be taken regardless of machine state
7. A blockcommit can only be performed when the machine state is running
8. The automation schedule is controlled with a systemd timer and service

# Requirements
1. There must be a total of 3 snapshots at all times
2. Upon the creation of a 4th snapshot, the oldest snapshot must be merged back into the base disk image
3. If AppArmor is installed, it must be temporary disabled for the virtual machine so that libvirt can create the snapshot and perform the merge back
4. A log must be produced to document the snapshot creation and blockcommit merge

# References
* [libvirt: External Snapshot management](https://wiki.libvirt.org/I_created_an_external_snapshot_but_libvirt_will_not_let_me_delete_or_revert_to_it.html)
* [libvirt: Efficient live full disk backup](https://libvirt.org/kbase/live_full_disk_backup.html)
* [Debian Bug #932456: libvirt-daemon-system: blockcommit => permission denied](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=932456)