<p align="center"><img src="../brand/banner.png" alt="golem" width="640"></p>

golem starts a headless GNOME Shell on its own D-Bus bus and lets an agent click, type, take screenshots and read the accessibility tree of the apps in it, from the command line. Nothing shows on your screen, your mouse stays yours, and it keeps working while your session is locked.

| Repository | Content |
|---|---|
| [golem](https://github.com/golem-desktop/golem) | the `golem` command and its daemon, in Rust |

```sh
golem run firefox https://example.com
golem act 'wait-for "Example Domain"'
golem elements
```
