# BrightnessSlider (W.I.P.)

*This note is for further reference, as the changes described here have not yet been released in v0.7.1.*

Since v0.7.2 the brightness slider in the [Controls module](https://github.com/nwg-piotr/nwg-panel/wiki/modules:-Controls), apart from `light` and `brightnessctl` commands, also supports [ddcutil](http://www.ddcutil.com), that allows to control external (not built-in) displays. However, having another Controls instance on each output would be a waste of resources. That's why we thought to add a separate tiny module, capable of using `ddcutil`.

<div align="center" ><img src="https://user-images.githubusercontent.com/20579136/175500605-a4a94225-e4e9-41fd-b0c2-f3bbfe044109.png"></div>

You need to install `ddcutil` and give it all necessary permissions, following [this guide](https://www.ddcutil.com/i2c_permissions). In case it happened not to work, you may need to start `i2c-dev` in `/etc/modules-load.d/i2c-dev.conf` (or another location named in `man modules-load.d`).

Your monitor needs to support [DDC/CI](https://en.wikipedia.org/wiki/Display_Data_Channel), and it must be enabled in monitor settings.