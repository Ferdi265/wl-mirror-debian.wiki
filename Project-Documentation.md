# wl-mirror-debian

This repo contains the debian source package for
[wl-mirror](https://github.com/Ferdi265/wl-mirror).

Debian Mentors page: [wl-mirror](https://mentors.debian.net/package/wl-mirror/)

First supported Debian version is bookworm, since scdoc on bullseye has a bug
that breaks the wl-mirror man page.

## Building on Debian

- install `build-essential`, `wget`, `devscripts`, and `lintian`
- install `debhelper-compat`, `dh-cmake`, `cmake`, `scdoc`, `libwayland-dev`, and `libgles-dev`
- run  
```sh
origtargz -u
gbp buildpackage \
    --git-debian-branch=main \
    --git-ignore-new \
    --git-builder="debuild -i -I -us -uc"
```

Environment variables such as `DEBFULLNAME` and `DEBEMAIL` are expected to be
already set by the user. Set `VERSION` to override the `wl-mirror` release to
be downloaded before building.

After building, the parent folder will contain the built package (including `.dsc`,
`.changes`, `.build`, `.deb`, etc). The package is built unsigned and is
expected to be signed by the user using `debsign`.

## Building on non-Debian

use the build scripts from my [debian-docker-buildscripts](https://github.com/Ferdi265/debian-docker-buildscripts/tree/main) repo