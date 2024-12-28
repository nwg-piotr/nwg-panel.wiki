On first run, the program creates the `nwg-panel` config directory in `$XDG_CONFIG_HOME` or `~/.config`. It also copies sample `config` and `style.css` files, as well as the user-definable icon sets (light and dark).

Run `nwg-panel-config` to manage your panels. It should be visible to your launcher. 

The initial window allows to manage your config files, add / reorder / remove panels, and choose one to edit.

![panel-selector.png](https://raw.githubusercontent.com/nwg-piotr/nwg-shell-resources/master/images/nwg-panel/panel-selector.png)

Click a pencil to edit a panel.

![config-panel.png](https://raw.githubusercontent.com/nwg-piotr/nwg-shell-resources/master/images/nwg-panel/config-panel.png)

Click the Modules left (/center / right) button to add, reorder or remove modules.

![config-modules.png](https://raw.githubusercontent.com/nwg-piotr/nwg-shell-resources/master/images/nwg-panel/config-modules.png)


# Multi-monitor configuration

In order to show different modules on each display, do the following:

1. Create one panel for each monitor. Configure each panel with the modules you want to use.
1. In the _Panel_ settings (click the pencil icon in the panels list), use the _Output_ or _Monitor_ selector to pick where each panel/bar should be shown.

For systems where the connected outputs change dynamically (like a laptop), you may want to decide whether a panel should be launched based on the outputs that are currently connected. This can be accomplished with the filters _"Run if outputs exist"_ and _"Run if outputs absent"_, located at the bottom of the _Panel_ settings. Each is a **comma-separated** list of output names. The panel will only be launched if **all** the outputs in _"Run if outputs exist"_ are connected **AND all** the outputs in _"Run if outputs absent"_ are disconnected.

> [!TIP]
> Go to _Common_ settings (bottom-left button in the panel list) and make sure that _"Restart on display connected"_ is enabled. This will ensure that the layout you defined is applied automatically when an output is connected or disconnected.

<h3>Simple multi-monitor example:</h3>

Consider a laptop that can be used while docked (built-in display `eDP-1` + an external display `HDMI-A-1`) or undocked (only using the built-in display `eDP-1`). When docked, we want the bar in `eDP-1` to contain a taskbar and a power menu, and `HDMI-A-1` to contain a taskbar and systray. When undocked, we want a fully featured bar with taskbar, systray and power menu.

To implement this, we would create 3 panels:
- `docked-builtin`: Has the taskbar and power menu modules. _Output_ = "eDP1", _Run if outputs exist_ = "HDMI-A-1"
- `docked-external`: Has the taskbar and systray modules. _Output_ = "HDMI-A-1"
- `undocked`: Has the taskbar, systray and power menu modules. _Output_ = "eDP1", _Run if outputs absent_ = "HDMI-A-1"

