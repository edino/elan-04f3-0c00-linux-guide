## Elan 04f3:0c00 Fingerprint Sensor - Complete Ubuntu Setup Guide

This guide provides the complete, step-by-step process to compile, install, and enable the community-developed `elanmoc2` driver for the unsupported Elan Match-on-Chip fingerprint sensor (`04f3:0c00`) on Ubuntu 25.10 and 26.04 LTS. It also explains where the fingerprint is used (PAM) and how to clean up the build tools.

## Prerequisites & Verification

First, verify that your fingerprint reader is the supported Elan Match-on-Chip model:

```bash
lsusb | grep -i elan

```

*Expected Output:* `Bus XXX Device YYY: ID 04f3:0c00 Elan Microelectronics Corp. ELAN:ARM-M4`

---

## Step 1: Install Authentication Stack & Build Dependencies

You need both the base Ubuntu fingerprint daemon tools and the development libraries required to compile the custom driver.

```bash
sudo apt-get update
sudo apt-get install -y \
  fprintd \
  libpam-fprintd \
  meson \
  ninja-build \
  libglib2.0-dev \
  libgusb-dev \
  libnss3-dev \
  libpixman-1-dev \
  libcairo2-dev \
  libgirepository1.0-dev \
  libssl-dev \
  libudev-dev \
  systemd-dev \
  libgudev-1.0-dev \
  gobject-introspection

```

---

## Step 2: Clone the Driver Repository

Clone the specific community branch (`elanmoc2`) of the `libfprint` fork maintained by Davide Depau.

```bash
git clone --depth 1 -b elanmoc2 https://gitlab.freedesktop.org/depau/libfprint.git
cd libfprint

```

---

## Step 3: Configure, Compile, and Install

1. **Configure the build directory** (disabling API documentation to avoid extra dependencies):
```bash
meson setup builddir -Ddoc=false

```


2. **Compile the library**:
```bash
ninja -C builddir

```


3. **Install the driver** onto the system:
```bash
sudo ninja -C builddir install

```



---

## Step 4: System Binding & Service Restart

Ensure your OS recognizes the newly installed library and loads it into the active authentication daemon.

1. **Update Dynamic Linker Bindings:**
```bash
sudo ldconfig

```


2. **Restart the Fingerprint Service:**
```bash
sudo systemctl restart fprintd

```



---

## Step 5: Enroll Your Fingerprint

Run the enrollment utility to register your fingerprint:

```bash
fprintd-enroll -f right-index-finger

```

> **⚠️ CRUCIAL ENROLLMENT TIP:**
> When the utility starts, place your finger on the sensor. As soon as you see `Enroll result: enroll-stage-passed`, **lift your finger completely off the sensor**. Place your finger back on the sensor at a slightly different angle.
> Repeat this **"touch → lift → touch"** sequence until all stages complete. Keeping your finger pressed continuously will cause the hardware firmware to time out and fail.

## Step 5.1: Enroll any other Fingerprints

Run the enrollment utility to register another fingerprint, below I show how to enroll the left finger fingerprints:

```bash
fprintd-enroll -f left-index-finger

```

---

## Step 6: Choose Where the Fingerprint Is Used (PAM)

**Lock screen and GNOME login: nothing to do.** On Ubuntu, GDM has its own fingerprint service (`/etc/pam.d/gdm-fingerprint`). Once a finger is enrolled, lock the screen (`Super` + `L`), wait a few seconds and touch the sensor. Typing your password still works.

After a restart, prefer your password for the first login: a fingerprint cannot unlock the GNOME keyring, so apps may ask for your password later.

**`sudo` and everything else (optional).** The **Fingerprint authentication** profile in `pam-auth-update` is off by default. Turning it on adds the fingerprint to `/etc/pam.d/common-auth`, which `sudo`, administrator windows and other programs share. Before you enable it, know that:

- the fingerprint is asked for **before** the password, so each prompt can wait up to 10 seconds for a finger before you can type;
- this also happens when you cannot reach the sensor, for example with the laptop lid closed.

If you still want it:

```bash
sudo pam-auth-update --enable fprintd
```

Keep a second terminal open with `sudo -s` while you test, so that you can undo the change. To go back to password only:

```bash
sudo pam-auth-update --disable fprintd
```

---

## Step 7: Clean Up Build Environment (Optional)

To keep your host OS pristine, you can safely remove the compilers and development headers now that the driver is permanently installed in `/usr/local/lib/`.

```bash
sudo apt-get autoremove --purge \
  meson ninja-build libglib2.0-dev libgusb-dev \
  libnss3-dev libpixman-1-dev libcairo2-dev \
  libgirepository1.0-dev libssl-dev \
  libudev-dev systemd-dev \
  libgudev-1.0-dev gobject-introspection

```

---

## Bonus: Hardware Reverse Engineering & Probing

If you are interested in hardware communication protocols, you can use the `elan_probe.py` script included in the `gianniskokkinis` guide repo.

This script utilizes `pyusb` to claim the device interface and probe the IN/OUT endpoints (`0x81-0x84`, `0x01-0x04`) of the ARM-M4 chip.

**Running the Probe:**

```bash
sudo python3 elan_probe.py

```

*Note: This performs a calibration check, queries enrolled count, queries metadata for finger indices, and detects partial/dirty presses directly from the hardware.*

```

```
