The Executor module displays an icon, and a label on the basis of a script output, in user-defined intervals.

| key            | value    | default | description |
| ------------------------- | ------- | -------------| ----------- |
| "script"       | string   | ""      | Path to the script to execute or just a command w/ arguments. |
| "interval"     | int      | 0       | Every how many seconds repeat the script execution. Set `0` to execute just once. |
| "icon-size"    | int      | 16      | Icon size in pixels. |
| "css-name"     | string   | ""      | Optional name for use in the css file. |
| "show-icon"    | bool     | true    | Determines if to display the icon. |
| "tooltip-text" | string   | ""      | Optional label to show when the pointer hovers the executor. |
| "on-left-click" | string | ""  | Command to execute on mouse left click. |
| "on-middle-click" | string | ""  | Command to execute on mouse middle click. |
| "on-right-click" | string | ""  | Command to execute on mouse right click. |
| "on-scroll-up" | string | ""  | Command to execute on mouse scroll up. |
| "on-scroll-down" | string | ""  | Command to execute on mouse scroll down. |