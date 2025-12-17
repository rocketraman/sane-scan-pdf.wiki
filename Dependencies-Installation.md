# Dependencies Installation

Unverified system-specific commands for dependency installation:

## Fedora

```
sudo dnf install \
  netpbm-progs \
  ghostscript \
  poppler-utils \
  imagemagick \
  unpaper \
  util-linux \
  tesseract \
  parallel \
  units \
  bc \
  sane-frontends
```

## Ubuntu / Debian

```
sudo apt install \
  netpbm \
  ghostscript \
  poppler-utils \
  imagemagick \
  unpaper \
  util-linux \
  tesseract-ocr \
  parallel \
  units \
  bc \
  sane
```

NOTE: `scanadf` appears to be missing from Ubuntu sane packages, starting from Plucky (Ubuntu 25.04). See [this upstream bug report](https://bugs.launchpad.net/ubuntu/+source/sane-frontends/+bug/2112497).

## Sources:

* @stevesimmons https://github.com/rocketraman/sane-scan-pdf/issues/14
* @timcknowles https://github.com/rocketraman/sane-scan-pdf/issues/15
