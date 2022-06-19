The Executor module displays an icon, and a label on the basis of a script output, in user-defined intervals. You may assign mouse events to it.

![image](https://user-images.githubusercontent.com/20579136/174461336-c59e9352-2bc4-41d8-94e3-2d273385900d.png)

## Script output

Output of the `"script"` command should return 1 or 2 lines.

### 2 lines long output

By default we expect the icon path in the first line, and some text in the second one, e.g:

```text
$ psuinfo -IM
/usr/share/psuinfo/mem.svg
3.1/21.5 GB
```

However, the Executor module will also accept an icon name:

```text
$ /home/piotr/.config/nwg-panel/executors/arch_updates.py
software-update-urgent
1/2
```

### 1 line long output

We expect either a line of text:

```text
$ psuinfo -CM
3.2/21.5 GB
```

or an icon path, or icon name.

The "continuous output" feature known from tint2 is not supported.

## Database

Executors database is a common file to store your executors in. You may add your executor to it, and then import it to any other panel. 
Available since v0.5.7.

![image](https://user-images.githubusercontent.com/20579136/174461375-ec0ccb93-5111-4bc9-88f0-bc7d1fe74343.png)

Also check [Some useful executors](https://github.com/nwg-piotr/nwg-panel/wiki/Some-useful-executors).