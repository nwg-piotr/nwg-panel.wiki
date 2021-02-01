# Installation

## Dependencies

- `python` (python3)
- `python-gobject`
- `gtk3`
- `python-setuptools`
- [python-i3ipc](https://github.com/altdesktop/i3ipc-python): for use with sway WM
- `wlr-randr`: for use with other wlroots-based Wayland compositors

The **Controls** module depends on:

- `light`: for the brightness slider;
- `alsa`, `alsa-utils`, `python-pyalsa`: for the volume slider *(the latter is not necessary, but 
  recommended if available)*;
- `bluez`, `bluez-utils`: for bluetooth status
- `upower` or `acpi`: for battery status

**Note:** for now the bluetooth status won't work on systemd-less distributions.

The **Playerctl** module depends on: 
  - `playerctl` 

## To install

```text
git clone https://github.com/nwg-piotr/nwg-panel.git
cd nwg-panel
sudo python setup.py install --optimize=1
```

## To uninstall

```text
sudo rm -r /usr/lib/python3.9/site-packages/nwg-panel*
sudo rm /usr/bin/nwg-panel
```

# Usage

Add to Autostart in your sway config file:

```text
exec_always nwg-panel
```

This will start the panel with settings from the default `config` file and styling from the `style.css` file.

Use `-c` or `--config` argument for a different config file name.

Use `-s` or `--style` argument for a different css file name.
