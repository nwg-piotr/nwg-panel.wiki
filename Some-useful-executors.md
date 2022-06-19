In your config directory/nwg-panel/executors you'll find 2 sample executors. The `arch_updates.py` script, together with `au.sh`, checks Arch Linux updates. It's a little bit tricky, and recommended for power users. The `github.sh` script is simple, and bases on the custom module from the [Waybar Wiki](https://github.com/Alexays/Waybar/wiki/Module:-Custom#github-notifications) (thank you!). I added these examples in hope of users' contribution. Feel free to make pull requests.

For some useful system info you may use [gopsuinfo](https://github.com/nwg-piotr/gopsuinfo). Well, my old [psuinfo](https://github.com/nwg-piotr/psuinfo) script does the same job, but the golang version is lighter on resources.

![image](https://user-images.githubusercontent.com/20579136/174461811-80acb741-5778-4075-b32c-2489e6726cdc.png)

1. `gopsuinfo -i a`
2. `gopsuinfo -c g`
3. `gopsuinfo -i t`
4. `gopsuinfo -i m`
5. `gopsuinfo -i n`

Type `gopsuinfo -h` for more options.