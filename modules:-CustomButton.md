This module creates a `Gtk.Button` with an icon, and a command assigned to it. You need to add an item named "**button**&#8209;somename", to `"modules-left"` (/ center / right), and define the button dictionary something like this:

| key           | value  | example      | description |
| ------------------------ | ------- | -------------| ----------- |
| "icon"       | string | "view-grid"            | Icon name or full path. |
| "command"    | string | "nwggrid -p"  | Command to execute on button click. |
| "label"    | string | "Application grid"  | Label to display in the button or as the tooltip text. |
| "label&#8209;position"    | string | ""  | `"left"`, `"right"`, `"top"` or `"bottom"`. Leave blank to show as the tooltip text. |
| "css-name"   | string | "button&#8209;custom"  | Optional name for use in the css file. |

```json
"button-sample": {
      "icon": "view-grid",
      "command": "nwggrid -p",
      "css-name": "button-custom"
}
```