The SwayTaskbar module displays tasks from a selected or all outputs, with the program icon and name, and the layout indicator; allows to switch between them and toggle the container layout (`tabbed stacking splitv splith`) with the mouse scroller. The context (right click) menu allows to move task to workspaces, toggle floating and kill the task.

![sway-taskbar-overview.png](https://scrot.cloud/images/2021/02/15/sway-taskbar-overview.png)

In the `Workspaces-menu` field you need to put the workspaces you defined in the sway config.

![module-sway-taskbar.png](https://scrot.cloud/images/2021/02/15/module-sway-taskbar.png)

In case you use the [autotiling](https://github.com/nwg-piotr/autotiling) script on selected workspaces (`-w` | `--workspaces` argument),
remember to start autotiling **before** the panel. This way you'll be able to see which workspaces autotiling is active on in the Sway Taskbar: "a" will be added before the workspace number. Autotiling 1.4 needed.
