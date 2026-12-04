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

## Secret scanning

Every push runs `hooks/pre-push`: it blocks key, keystore, `.env` and service account files and scans the outgoing commits with gitleaks. Install it after cloning:

```sh
for r in . server web apple android push cloud; do ln -sf "$PWD/hooks/pre-push" "$(git -C $r rev-parse --absolute-git-dir)/hooks/pre-push"; done
```

Never push with `--no-verify`. If the hook blocks a push, remove the secret and rotate it.

## Keeping it current

Every submodule tracks `main`. After a pull request merges in any submodule, move the pointer here in the same session:

```sh
git pull
git submodule update --remote --merge
git add -A && git commit -m "chore: bump <submodule> to <short sha>" && git push
```

Run `git config submodule.recurse true` once per clone so `git pull` also updates the submodules. A fresh clone uses `git clone --recurse-submodules`.
