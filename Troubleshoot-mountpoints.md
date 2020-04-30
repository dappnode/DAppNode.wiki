DAppNode can automatically detect and mount external SSD drives connected via USB, thanks to a fork of a utility called [usbmount](https://github.com/dappnode/usbmount). If you plugged your drive and you cannot see it in the list of available mountpoints, check the following points.

---

## Partition format

The most likely issue is you used a drive which is not formatted with a format natively compatible with DAppNode OS. We don't support partitions in NTFS (Windows) or APFS, HFS+, etc. (MacOS).
The recommended filesystem format is ext4, but you can also use FAT32.

## Disk not formatted

Make sure your disk is formatted with a valid partition table and partitions. Use a utility like [gparted](https://gparted.org/) for Linux, or [AOMEI Partition Assistant](https://www.diskpart.com/) for Windows to accomplish that.

## Internal disks

If you added a disk internally in your DAppNode (it's not USB connected),  it's not going to be mounted automatically, and you will need to configure it manually adding an entry in `/etc/fstab`. As a reference you can follow [this guide](https://medium.com/@sh.tsang/partitioning-formatting-and-mounting-a-hard-drive-in-linux-ubuntu-18-04-324b7634d1e0)