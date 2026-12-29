---
layout: page
title: Mirrors
---

## Alternative package sources

You may use one of the community-supported mirrors:

* [https://mirrors.bfsu.edu.cn/entware/](https://mirrors.bfsu.edu.cn/entware/)
* [https://mirrors.cqupt.edu.cn/entware/](https://mirrors.cqupt.edu.cn/entware/)
* [https://mirrors.nju.edu.cn/entware/](https://mirrors.nju.edu.cn/entware/)
* [https://entware.diversion.ch/](https://entware.diversion.ch/)
* [https://entware.maghuro.top/](https://entware.maghuro.top/)

Please, follow [this guide](https://github.com/Entware/Entware/wiki/Using-HTTPS-with-opkg) to make sure the package manager can use HTTPS transport.
Then, edit URL in `/opt/etc/opkg.conf` and run `opkg update`.


## Creating your own mirror

The best way to create or synchronize your mirror is to use rsync backend:

```
rsync rsync://bin.entware.net/
```

This way, you’ll reduce the load on the main hosting and avoid speed limits.
