# Common Issues

### My tablet does not show up in the control panel (but otherwise works)
**Symptoms:**
* You see the following message in the control panel: "No tablet detected. Please plug in or turn on your Wacom tablet."
* The cursor moves in response to your pen

**Causes:**
* The most likely cause of this problem is a missing libwacom tablet definition. The control panel relies on libwacom to get tablet information and will show this message if no information is available.

**Solutions:**
* [Install the latest libwacom](https://github.com/linuxwacom/libwacom/wiki) library version.
* [File a libwacom bug](https://github.com/linuxwacom/libwacom/issues) requesting a tablet definition file for your device.
* Create a tablet definition file for your device, save it inside `/usr/share/libwacom`, and [share it with libwacom](https://github.com/linuxwacom/libwacom/issues) developers.


### A second cursor appears when I bring the pen into proximity
**Symptoms:**
* A cross-shaped cursor appears when I bring the pen into proximity and moves around with it
* The mouse pointer does not move when I bring the pen into proximity

**Causes:**
* The GNOME desktop's Wayland compositor creates an independent cursor for pen input by design.

**Solutions:**
* Ignore the second cursor
* Switch to an Xorg session of GNOME by logging out, clicking the gear icon next to the login button, selecting "GNOME on Xorg" (or another non-GNOME desktop), and log in.