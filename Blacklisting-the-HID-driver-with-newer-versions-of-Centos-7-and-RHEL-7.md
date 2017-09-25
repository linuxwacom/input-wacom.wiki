### Issue Summary ###
Recent Centos 7/RHEL 7 break support for newer Wacom devices by transferring control of Wacom devices to the hid subsystem. While the HID subsytem has full upstream kernel support for Wacom devices, the RHEL/Centos kernel does not.

### Wacom Devices Affected as of September 2017: ###
1. Intuos Pro (Second Generation)
0. Cintiq Pro 13 and 16
0. Mobile Studio Pro
0. DTH-1152

> Note: Future devices will also be affected. You still need to update [wacom.ko](http://linuxwacom.sourceforge.net/wiki/index.php/Input-wacom) for the affected devices.

### Operating systems affected: ###
This change took place sometime between the following two releases:
"CentOS Linux release 7.2.1511 (Core)" (kernel 3.10.0-327.el7.x86_64) and "CentOS Linux release 7.4.1708"(kernel 3.10.0-693.el7.x86_64). To check if you are affected, issue the command:

<pre>
lsmod | grep wacom
</pre>

Example output:

<pre>
wacom                  88002  0 
hid_wacom              91810  0 
</pre>

If you see both wacom and hid_wacom listed and you are not using an Intuos 4 wireless tablet, your system is affected.


### Issue Fix ###
To fix this issue you must stop ("blacklist") the HID driver from controlling your device. To do this, add <code>usbhid.quirks=0xVID:0xPID:0x00000004</code> to your kernel command line, where the VID and PID of your device are obtained from lsusb. 

Example lsusb output:
<pre>
$ lsusb
Bus 002 Device 003: ID 056a:0357 Wacom Co., Ltd PTH-660 [Intuos Pro (M)]
...
</pre>

The VID/PID of the Inutuos Pro 2 is <code>0x056A:0x0357</code>.

To edit the grub config:
<pre>
sudo vim /etc/default/grub
</pre>

Where "vim" can be substituted for the editor of your choice.

Example edited GRUB_CMDLINE_LINUX:

<pre>
GRUB_CMDLINE_LINUX="crashkernel=auto rd.lvm.lv=centos/root rd.lvm.lv=centos/swap rhgb quiet usbhid.quirks=0x056A:0x0357:0x00000004"
</pre>

Finally [update your kernel command line](https://wiki.centos.org/HowTos/Grub2) on Centos 7 / RHEL 7 with the command:

<pre>
sudo grub2-mkconfig -o /boot/grub2/grub.cfg
</pre>

And then reboot to see your changes.