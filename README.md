# SceneAxi downloads

Files of the SceneAxi Engine Desktop application for Linux x86_64. This repository holds no
source code.

The files are on the [releases page](https://github.com/Vhailors/sceneaxi-downloads/releases).
The [SceneAxi site](https://sceneaxi-umbrella.vercel.app/engine) links to the same files.

## Check and run

Download the AppImage or the Debian package together with `SHA256SUMS` into one folder:

```bash
sha256sum --ignore-missing -c SHA256SUMS

# The portable AppImage:
chmod +x SceneAxi-Engine-Desktop-0.0.0-linux-x86_64.AppImage
./SceneAxi-Engine-Desktop-0.0.0-linux-x86_64.AppImage

# Or the Debian package:
sudo apt install ./SceneAxi-Engine-Desktop-0.0.0-linux-amd64.deb
```

This is an early build. It is not code-signed and does not update itself.

## Licences

No licence is granted for SceneAxi's own code. The third-party software inside the files
stays under its own licences, listed in [`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).
