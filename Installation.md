# Dependencies

- `python` (python3)
- `python-gobject`
- `gtk3`
- `gtk-layer-shell`
- `python-setuptools`
- `python-i3ipc`: for use with sway WM
- `wlr-randr`: for use with other wlroots-based Wayland compositors

The **Controls** module depends on:

- `light`: for the brightness slider
- `alsa`, `alsa-utils`, `python-pyalsa`: for the volume slider *(the latter is not necessary, but 
  recommended if available)*
- `bluez`, `bluez-utils`: for bluetooth status
- `upower` or `acpi`: for battery status
- `python-netifaces`: for net interface status

**Note:** for now the bluetooth status won't work on systemd-less distributions.

The **Playerctl** module depends on: 
  - `playerctl` 

# To install

```text
git clone https://github.com/nwg-piotr/nwg-panel.git
cd nwg-panel
sudo python setup.py install --optimize=1
```

# To uninstall

```text
sudo rm -r /usr/lib/python3.9/site-packages/nwg-panel*
sudo rm /usr/bin/nwg-panel
```

# To stay up to date

The program is still under early development. Config keys may change unexpectedly. After installing the latest version, consider running it once with the `-r` | `--restore` argument, to overwrite your `config` and `style.css` files with current default ones. **To prevent your custom settings from being overwritten, save them under other filenames**. You can use them with `-c` and `-s` arguments.

# To start

Add to autostart in your sway config file:

```text
exec_always nwg-panel
```

This will start the panel with settings from the default `config` file and styling from the `style.css` file.

Use `-c` or `--config` argument to specify a different config file name.

Use `-s` or `--style` argument to specify a different css file name.
