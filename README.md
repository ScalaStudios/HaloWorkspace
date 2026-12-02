# Halo workspace

Every Halo repository in one checkout, as git submodules.

| Path | Repository |
| --- | --- |
| `server` | [ScalaStudios/Halo](https://github.com/ScalaStudios/Halo) |
| `web` | [ScalaStudios/HaloWeb](https://github.com/ScalaStudios/HaloWeb) |
| `apple` | [ScalaStudios/HaloApple](https://github.com/ScalaStudios/HaloApple) |
| `android` | [ScalaStudios/HaloAndroid](https://github.com/ScalaStudios/HaloAndroid) |
| `push` | [ScalaStudios/HaloPush](https://github.com/ScalaStudios/HaloPush) |
| `cloud` | [ScalaStudios/HaloCloud](https://github.com/ScalaStudios/HaloCloud) |

```sh
git clone --recurse-submodules https://github.com/ScalaStudios/HaloWorkspace.git
git submodule update --remote --merge
```

Work, branch and open pull requests inside each submodule. Commit here only to move the pinned revisions forward.
