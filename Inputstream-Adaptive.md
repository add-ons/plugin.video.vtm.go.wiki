VTM GO uses MPEG-DASH with Periods for the advertisements. Support for this is recently added to Inputstream Adaptive 2.4.3, but it is still a bit rough around the edges.

Most Kodi 18 installs can install this updated version, but not all of them. You can find the details in [this table](https://github.com/peak3d/inputstream.adaptive/wiki/Stakeholders#platforms).

## Manually compiling Inputstream Adaptive

The preferred way is to update Inputstream Adaptive trough your Kodi installation, or trough a package update. Almost all installs of Kodi should be able to upgrade this way. If this is not the case, you might want to try to install a manually compiled version.

* Download a compiled build the [inputstream.adaptive jenkins server](https://jenkins.kodi.tv/blue/organizations/jenkins/peak3d%2Finputstream.adaptive/activity?branch=Leia_backport).
  * [Android aarch64](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/Leia_backport/3/artifact/cmake/addons/build/zips/inputstream.adaptive+android-aarch64/inputstream.adaptive-2.4.3.zip)
  * [Android armv7](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/Leia_backport/3/artifact/cmake/addons/build/zips/inputstream.adaptive+android-armv7/inputstream.adaptive-2.4.3.zip)
  * ~[IOS aarch64](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/Leia_backport/3/artifact/cmake/addons/build/zips/inputstream.adaptive+ios-aarch64/inputstream.adaptive-2.4.3.zip)~ *(unsigned)*
  * ~[IOS armv7](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/Leia_backport/3/artifact/cmake/addons/build/zips/inputstream.adaptive+ios-armv7/inputstream.adaptive-2.4.3.zip)~ *(unsigned)*
  * [macOS 64bit](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/Leia_backport/3/artifact/cmake/addons/build/zips/inputstream.adaptive+osx-x86_64/inputstream.adaptive-2.4.3.zip)
  * [Windows 32bit](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/Leia_backport/3/artifact/cmake/addons/build/zips/inputstream.adaptive+windows-i686/inputstream.adaptive-2.4.3.zip)
  * [Windows 64bit](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/Leia_backport/3/artifact/cmake/addons/build/zips/inputstream.adaptive+windows-x86_64/inputstream.adaptive-2.4.3.zip)

* A build by somebody else:
  * [LibreELEC on Raspberry Pi](http://users.telenet.be/peno/kodi/addons/inputstream.adaptive/inputstream.adaptive-2.4.3-leia-0a07161.zip) *(compiled by @peno64)*
  * [OSMC on Vero4K+](https://github.com/michaelarnauts/plugin.video.vtm.go/files/3896049/inputstream.adaptive-2.5.3.1.zip) (Make sure you clean up the /usr/lib/kodi/addons/inputstream.adaptive and /usr/share/kodi/addons/inputstream.adaptive folders. The binaries should be placed in lib, the other files in share.)

* Or you can just compile it yourself:
```bash
git clone -b Leia https://github.com/xbmc/xbmc.git
git clone https://github.com/peak3d/inputstream.adaptive
cd inputstream.adaptive && mkdir build && cd build
cmake -DADDONS_TO_BUILD=inputstream.adaptive -DADDON_SRC_PREFIX=../.. -DCMAKE_BUILD_TYPE=Release -DCMAKE_INSTALL_PREFIX=../../xbmc/addons -DPACKAGE_ZIP=1 ../../xbmc/cmake/addons
make
cd ../../xbmc/addons/
zip -r /tmp/inputstream.adaptive.zip inputstream.adaptive
```
The zip file will be in `/tmp/inputstream.adaptive.zip`. For Raspberry Pi instructions, see [here](https://github.com/michaelarnauts/plugin.video.vtm.go/issues/101#issuecomment-541317533).
