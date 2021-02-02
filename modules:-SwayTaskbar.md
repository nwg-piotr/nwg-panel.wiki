The SwayTaskbar module displays tasks from a selected or all outputs, with the program icon and name, and the layout indicator; allows to switch between them and toggle the container layout (`tabbed stacking splitv splith`) with the mouse scroller. The context (right click) menu allows to move task to workspaces, toggle floating and kill the task.



| key                   | value  | default | description |
| --------------------- | ------ | --------| ----------- |
| "workspace-buttons"   | bool   | false   | Determines if to show workspace numbers as clickable buttons. |
| "show-app-icon"       | bool   | true    | Determines if to show the application icon. |
| "show-app-name"       | bool   | true    | Determines if to show the application name label. |
| "show-layout"         | bool   | true    | Determines if to show the graphical container layout indicator. |
| "name-max-len"        | int    | 10      | How many chars shorten the application name to. |
| "workspaces&#8209;spacing"  | int    | 0       | Space between tasks from different workspaces. |
| "task-spacing"        | int    | 0       | Space between tasks from the same workspace. |
| "all-outputs"         | bool   | false   | Determines if to show tasks from all workspaces or just from the current output. |
| "image-size"          | int    | 16      | Application icon size. |
| "workspace-menu"      | list   | [1, 2, 3, 4, 5, 6, 7, 8] | Place workspaces you defined in the sway config file here. |
