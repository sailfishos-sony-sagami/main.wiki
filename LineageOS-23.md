These instructions are intended for building Lineage 21 for Sagami. This LineageOS 21 port serves as a base for SailfishOS.

## Building LineageOS

To build LineageOS you need to configure an Android build environment. One option is to use a container with all build dependencies preinstalled. This procedure is described in [Android Build Environment using Podman/Docker](https://github.com/sailfishos-sony-sagami/main/wiki/Android-Build-Environment).

### Enter the build environment

Change the current working directory to the place where the LineageOS source code will be downloaded and compiled. Then enter the build environment with the following command:

```bash
podman run --rm -it -v `pwd`:/android:Z android-build-env:latest
```

### Download the source code
From inside the android build environment we have to initialize the repo and download the LineageOS 21 source code.

```
repo init -u https://github.com/LineageOS/android.git -b lineage-23.0 --git-lfs --no-clone-bundle

# This may take a while ...
repo sync

# Ensure environment variables are set up correctly.
source build/envsetup.sh
croot

# This command will fail if proprietary blobs are not installed.
breakfast pdx215
```

### Extract Proprietary BLOBs

The binary files can be extracted from one of the official builds. Simply download one of the builds from [here](https://download.lineageos.org/devices/pdx215/builds) and follow the [official guide](https://wiki.lineageos.org/extracting_blobs_from_zips_manually).

### Start the Build

Rerun the `breakfast` command and start the build:

```
breakfast pdx215

croot
brunch pdx215
```

After a successful build it will print the path to the directory that contains the build results.

## Installing LineageOS

Follow the official [installation guide](https://wiki.lineageos.org/devices/pdx215/install/).