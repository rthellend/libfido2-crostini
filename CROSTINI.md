# Using `libfido2` on ChromeOS Crostini

## Why this is needed

Crostini's Linux VM kernel is built without `CONFIG_HIDRAW` and `CONFIG_UHID`, so `/dev/hidraw*` devices do not exist. Stock `libfido2` on Linux relies on `/dev/hidraw*` (both in its native `hid_linux.c` backend and in `hid_hidapi.c` when built with `hidapi-hidraw`), which causes `fido2-token -L` and OpenSSH `-sk` keys to fail even when a security key is passed through to `/dev/bus/usb/`.

This fork adds a `USE_HIDAPI_LIBUSB` CMake option that builds `libfido2` against `hidapi-libusb`, talking to FIDO2/U2F USB HID interfaces directly via `/dev/bus/usb/` in user space.

### Summary of changes

- `CMakeLists.txt`: Added `USE_HIDAPI_LIBUSB` option, which enables `USE_HIDAPI`, selects `hidapi-libusb` instead of `hidapi-hidraw`, and defines `USE_HIDAPI_LIBUSB`.
- `src/hid_hidapi.c`: Disabled Linux `hidraw` `ioctl` / `flock` calls when `USE_HIDAPI_LIBUSB` is defined, and updated `is_fido()` to check `hdi->usage_page == 0xf1d0` when populated or fall back when `usage_page == 0` (as in `hidapi-libusb` 0.13.1).

## Prerequisites

1. Attach your security key to Linux in ChromeOS Settings (**Settings → Developers → Linux development environment → Manage USB devices**).
2. Install the build dependencies (Debian 12 / Bookworm):

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential cmake pkg-config \
  libcbor-dev libssl-dev libudev-dev zlib1g-dev libhidapi-dev
```

## Build and install

Install into `~/.local` (no root required):

```bash
cmake -B build \
  -DUSE_HIDAPI_LIBUSB=ON \
  -DUSE_PCSC=OFF \
  -DBUILD_EXAMPLES=OFF \
  -DBUILD_MANPAGES=OFF \
  -DBUILD_TESTS=OFF \
  -DCMAKE_INSTALL_PREFIX="$HOME/.local"

cmake --build build -j"$(nproc)"
cmake --install build
```

## Using with `LD_LIBRARY_PATH`

Add `~/.local/lib` to `LD_LIBRARY_PATH` (for example in `~/.bashrc`):

```bash
export LD_LIBRARY_PATH="$HOME/.local/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

Verify the security key is detected:

```bash
fido2-token -L
```

Generate and use an OpenSSH FIDO2 key:

```bash
ssh-keygen -t ed25519-sk
```

### Note about `ssh-agent`

On Debian, `/usr/bin/ssh-agent` is setgid (`_ssh`), which causes the dynamic linker (`ld.so`) to ignore `LD_LIBRARY_PATH` for `ssh-agent` and its child `ssh-sk-helper`. Direct `ssh` and `ssh-keygen` invocations honor `LD_LIBRARY_PATH`, but if you need `ssh-agent` / `ssh-add` to work with `-sk` keys as well, register the library path system-wide instead of relying on `LD_LIBRARY_PATH`:

```bash
echo "$HOME/.local/lib" | sudo tee /etc/ld.so.conf.d/libfido2-crostini.conf
sudo ldconfig
```
