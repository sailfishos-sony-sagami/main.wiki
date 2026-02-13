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

repo init -u https://github.com/LineageOS/android.git -b lineage-21.0

# Add local manifests
cd .repo
git clone https://github.com/sailfishos-sony-sagami/local_manifests.git
cd -
```