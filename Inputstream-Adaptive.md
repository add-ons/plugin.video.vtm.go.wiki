VTM GO uses MPEG-DASH with Periods for the advertisements, and this is not supported in the current version of Inputstream Adaptive on Kodi 18. You need to have an unreleased inputstream.adaptive installed for this plugin to work fine. 

> Note that these builds claim to be version 2.4.0, while they are not. They might even be overridden by an older version with a higher version. A new release of inputstream.adaptive for Kodi 18 will fix this.

* Download a compiled build the [inputstream.adaptive jenkins server](https://jenkins.kodi.tv/blue/organizations/jenkins/peak3d%2Finputstream.adaptive/activity?branch=master). The current linked files are for version https://github.com/peak3d/inputstream.adaptive/commit/cc6e32d84994e6d61b9a72d90fc5ccc5f872e0fa.
  * [Android aarch64](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/master/137/artifact/cmake/addons/build/zips/inputstream.adaptive+android-aarch64/inputstream.adaptive-2.4.0.zip)
  * [Android armv7](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/master/137/artifact/cmake/addons/build/zips/inputstream.adaptive+android-armv7/inputstream.adaptive-2.4.0.zip)
  * [IOS aarch64](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/master/137/artifact/cmake/addons/build/zips/inputstream.adaptive+ios-aarch64/inputstream.adaptive-2.4.0.zip)
  * [IOS armv7](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/master/137/artifact/cmake/addons/build/zips/inputstream.adaptive+ios-armv7/inputstream.adaptive-2.4.0.zip)
  * [OSX 64bit](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/master/137/artifact/cmake/addons/build/zips/inputstream.adaptive+osx-x86_64/inputstream.adaptive-2.4.0.zip)
  * [Windows 32bit](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/master/137/artifact/cmake/addons/build/zips/inputstream.adaptive+windows-i686/inputstream.adaptive-2.4.0.zip)
  * [Windows 64bit](https://jenkins.kodi.tv/job/peak3d/job/inputstream.adaptive/job/master/137/artifact/cmake/addons/build/zips/inputstream.adaptive+windows-x86_64/inputstream.adaptive-2.4.0.zip)

* A build by somebody else:
  * [Raspberry Pi (Openelec)](http://users.telenet.be/peno/kodi/addons/inputstream.adaptive/inputstream.adaptive.zip) (compiled by @peno64)
  * [Vero4K+ (OSMC)](https://github.com/michaelarnauts/plugin.video.vtm.go/files/3896049/inputstream.adaptive-2.5.3.1.zip) (Make sure you clean up the /usr/lib/kodi/addons/inputstream.adaptive and /usr/share/kodi/addons/inputstream.adaptive folders. The binaries should be placed in lib, the other files in share.)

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
