By default the program will use the `style.css` file, placed in your nwg-panel config directory. You may use a different file by adding the `-s |--style` argument:

```text
nwg-panel -s my_style.css
```

If you specify the `css-name` value for a certain item in the config file, you can use it as `#my-name` in the css style sheet like this:

```css
/* Sample executor-weather uses "css-name": "weather" */
#weather {
    font-size: 16px
}
```

Take a look at comments in the default `style.css` file to learn more.