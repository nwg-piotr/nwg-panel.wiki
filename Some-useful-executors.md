In your config directory/nwg-panel you'll find 2 sample executors. The `arch_updates.py` script, together with `au.sh`, checks Arch Linux updates. It's a little bit tricky, and recommended for power users. The `github.sh` script is simple, and bases on the custom module from the [Waybar Wiki](https://github.com/Alexays/Waybar/wiki/Module:-Custom#github-notifications) (thank you!). I added these 2 examples in hope of users' contribution. Feel free to make pull requests.

For some useful system info you may use the [gopsuinfo](https://github.com/nwg-piotr/gopsuinfo) project. Well, my old [psuinfo](https://github.com/nwg-piotr/psuinfo) script does the same job, but the golang version is much lighter on resources.

[![gopsuinfo.png](https://scrot.cloud/images/2021/02/26/gopsuinfo.png)](https://scrot.cloud/image/B8tCg)

1. `gopsuinfo -i a`
2. `gopsuinfo -c g`
3. `gopsuinfo -i t`
4. `gopsuinfo -i m`
5. `gopsuinfo -i n`
6. `gopsuinfo -i u`

Type `gopsuinfo -h` for more options.