# uwuAOSP

1. Initialize

We suggest using our Repo fork for source checkouts. Without it, retrying an incomplete shallow fetch may fetch the full history, even if `--depth` is specified.

We recommend initializing with the release manifests:

```bash
repo init --repo-url=https://github.com/uwuAOSP/git-repo.git --repo-branch=main --no-repo-verify -u https://github.com/uwuAOSP/platform_vendor_uwu-versions.git -b main --git-lfs -m 17.2.xml
```

Or track our development repositories:

> [!NOTE]
> The development branch may be unstable.

```bash
repo init --repo-url=https://github.com/uwuAOSP/git-repo.git --repo-branch=main --no-repo-verify -u https://github.com/uwuAOSP/platform_manifests.git -b uwu-17.2 --git-lfs
```

2. Sync

```bash
repo sync -c -j$(nproc --all) --force-sync --force-checkout --no-clone-bundle --no-tags --optimized-fetch --prune
```

3. Setup environment

```bash
source build/envsetup.sh
```

```bash
lunch uwu_devicecode-cp4a-userdebug
```

> [!TIP]
> For new device bringup, see the [instructions on our website](https://uwuaosp.uwuniverse.org/docs/bringup-17/).

4. Build an OTA package:

```bash
meow otapackage
```
