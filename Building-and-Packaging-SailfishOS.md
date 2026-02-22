This document describes building and packaging the hybris and SailfishOS-related packages.

## Environment variables in .hadk.env
```shell
export ANDROID_ROOT="$HOME/path/to/hadk"
export VENDOR="sony"
export DEVICE="pdx215"
export PORT_ARCH="aarch64"
```

## Setting up an Android Build Environment
Follow chapter 4 of the official HADK quide.

## Setting up the source tree
```shell
HABUILD_SDK $

cd $ANDROID_ROOT

repo init -u https://github.com/LineageOS/android.git --depth=1 -b lineage-21.0

# Add local manifests
cd .repo
git clone https://github.com/sailfishos-sony-sagami/local_manifests.git
cd -
```

## Download/Sync the sources
```shell
HABUILD_SDK $

# Sync sources
repo sync

# If the device submodules are not checked out
repo forall -c 'git submodule update --init --recursive'

# Set environment
source build/envsetup.sh

# Apply Hybris patches
hybris-patches/apply-patches.sh --mb
```

## Build hybris-hal and droidmedia
```shell
HABUILD_SDK $

cd $ANDROID_ROOT

# setup environment
source build/envsetup.sh

# remove out to rebuild without additional android bits
# pulled by some services below (miniaudiopolicyservice)
rm -rf out

source build/envsetup.sh
export USE_CCACHE=1

# init build environment
breakfast pdx215 userdebug

# build hybris-hal, kernel, and droidmedia
make -j$(nproc --all) hybris-hal droidmedia
```

## Build the packages

First install the SDK targets according to the official HADK guide.
Note about `hybris-updater-script`: Since we do not define a boot partition, building hybris-boot can throw a warning that it is skipping the `hybris-updater-script` target. This is ok, we just have to fake it so that we can build the RPM package.

```shell
# PLATFORM SDK

# Workaround for not defining a boot partition in fstab
touch ./out/target/product/pdx215/hybris-updater-script

cd $ANDROID_ROOT

rpm/dhd/helpers/build_packages.sh --droid-hal
rpm/dhd/helpers/build_packages.sh --configs
rpm/dhd/helpers/build_packages.sh --mw
rpm/dhd/helpers/build_packages.sh --gg
rpm/dhd/helpers/build_packages.sh --version
```