# SceneAxi downloads

Files of SceneAxi Engine Desktop, a native scene and game editor for x86-64 Linux. This
repository holds only the downloads, not the project's source.

The files are on the [releases page](https://github.com/Vhailors/sceneaxi-downloads/releases).
The [SceneAxi site](https://sceneaxi-umbrella.vercel.app/engine) links to the newest
files, [`native-editor-0.0.0-21410c6`](https://github.com/Vhailors/sceneaxi-downloads/releases/tag/native-editor-0.0.0-21410c6).
The older `desktop-linux` releases are the earlier Electron application.

## Check and run

The editor needs glibc 2.34 or newer, such as Ubuntu 24.04 or Linux Mint 22, and a Vulkan
graphics driver.

Download the AppImage or the Debian package together with `SHA256SUMS` into one folder:

```bash
sha256sum --ignore-missing -c SHA256SUMS

# The portable AppImage:
chmod +x SceneAxi-Engine-Desktop-0.0.0-linux-x86_64.AppImage
./SceneAxi-Engine-Desktop-0.0.0-linux-x86_64.AppImage

# Or the Debian package:
sudo apt install ./SceneAxi-Engine-Desktop-0.0.0-linux-amd64.deb
```

This is an early build. It is not code-signed and does not update itself. No screen reader can
use the editor; the `sceneaxi` command in the Debian package does the same authoring from a
terminal.

## Licences

The [SceneAxi Game Licence](https://sceneaxi.raijuna.com/licence) covers the native editor.
You may publish and sell what you make with it, and you may not pass on or sell the editor
itself. It does not cover the older Electron application. The third-party software inside the files
stays under its own licences. The native editor's packages carry their texts, in
`usr/share/doc/sceneaxi-desktop`. For the Electron application they are in
[`THIRD-PARTY-NOTICES.txt`](THIRD-PARTY-NOTICES.txt).
