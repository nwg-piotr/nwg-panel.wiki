Controls is a panel property rather than a regular module. You don't add it to `"modules-left"` (/ center / right), but set the `"controls"` config key `true`, to turn it on in a certain panel. This will display a panel widget with a popup window pinned up. 

| key          | value  | default  | description |
| ------------ | ------ | ---------| ----------- |
| "alignment"  | string | "right"  | Determines the widget & popup position `"left"` or `"right"'. |
| "components" | array | ["net", "brightness", "volume", "battery"]  | Which components to show. Available values: `"brightness"`, `"volume"`, `"net"`, `"bluetooth"`, `"battery"` |
| "commands"  | dict | {"battery": "", "net": ""}  | You may assign a command to execute when each of `"net"`, `"bluetooth"`, `"battery"` row gets clicked. |
| "custom&#8209;items"  | [dict] | {}  | You may add own commands in custom rows. You need to specify a name and icon to display, and a command to execute, e.g.: `{ "name": "Wallpapers", "icon": "azote", "cmd": "azote" }` |
| "show-values"  | bool | "false" | Determines if to show value labels in the panel widget. |
| "interval"  | int | "false" | Determines if to show value labels in the panel widget. |
| "icon-size"  | int | 16 | Icon size in pixels. |
| "hover-opens"  | bool | "true" | Determines if to open the popup window on mouse hovering the widget. |
| "css-name"  | bool | "false" | Optional name for use in the css file. |
| "net-interface"  | str | "" | Name of the net interface to show in the net component. |
| "menu"  | dict | {}  | Defines a custom menu, appended to the popup window. See below for details. |

## Custom menu

In sample config it's defined as the Exit menu for sway on Arch Linux. Configure according to your needs and environment.

| key          | value  | example  | description |
| ------------ | ------ | ---------| ----------- |
| "name"  | string | "Exit"  | Name to display in collapsed menu item. |
| "icon"  | string | "system-shutdown-symbolic"  | Collapsed menu item icon name. |
| "items"  | [dict] | see below  | List of dictionaries defining menu items (name and command).  |

Example:

```json
"menu": {
        "name": "Exit",
        "icon": "system-shutdown-symbolic",
        "items": [
           { "name": "Lock", "cmd": "swaylock -f -c 000000" },
           { "name": "Logout", "cmd": "swaymsg exit" },
           { "name": "Reboot", "cmd": "systemctl reboot" },
           { "name": "Shutdown", "cmd": "systemctl -i poweroff" }
         ]
      }
```

