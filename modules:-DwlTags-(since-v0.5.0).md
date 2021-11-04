The DwlTags module displays tags (free, occupied, selected), layout and the active window name from the [dwl Wayland compositor](https://github.com/djpohly/dwl). Starting from v0.5.0, nwg-panel comes with the new entry point `nwg-dwl-interface`, which provides dwl -> panel communication. It also executes the autostart script, if found.

![sway-taskbar-overview.png](https://scrot.cloud/images/2021/11/04/dwl-tags.png)

For the interface to work, you need to start dwl with the `dwl -s nwg-dwl-interface` command. Probably so far you used the `-s` argument to autostart various stuff. From now on you may do it in the `~/.config/nwg-panel/autostart-dwl.sh` file. It may look something like this:

```bash
#!/usr/bin/env bash

~/.azotebg &
lxsession &
mako --icons 1 --markup 1 --actions 1 --padding 10 --background-color "#81a1c1" --default-timeout 10000 &
nwg-drawer -r &
nwg-panel -c config-dwl &
wlsunset -l 52.4 -L 22.2 -t 4500 &
```

The `nwg-dwl-interface` script will read the dwl output from stdin, and once several lines (4 * number of outputs) save it to the `nwg-dwl-data` file in your cache directory. Then it will send the `SIGUSR1` (10) [signal](https://man7.org/linux/man-pages/man7/signal.7.html) to nwg-panel, for it to read the file and update the DwlTags module instances.

If you'd like to use another signal, e.g. SIGUSR2, you need to:



![sway-taskbar-overview.png](https://scrot.cloud/images/2021/11/04/dwl-tags-config.png)