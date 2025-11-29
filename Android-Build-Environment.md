You could build Android or Sailfish HADK bits on your Linux PC directly. Alternatively you can use a container with all build-related packages. This document describes how to create such a container with Podman. All of this is based on the build environment of the [sailfishos-sony-nagara](https://github.com/sailfishos-sony-nagara/main/wiki/Android-build-environment) port.

## Setting up an Android Build Environment using Podman/Docker

To build the environment, you can use Podman and docker configuration in https://github.com/sailfishos-sony-sagami/main repository.

To use Podman with the included Dockerfile, proceed as follows:

* change to `android-build` subdirectory of main repository
* rename `.gitconfig.template` to `.gitconfig` and fill-in information
* build the image: `podman build --no-cache -t android-build-env .`

After that, you can enter the environment with
```
podman run --rm -it -v `pwd`:/android android-build-env:latest
```
from inside your `$ANDROID_ROOT` directory. If using this environment, `$ANDROID_ROOT` will be set to `/android`. 