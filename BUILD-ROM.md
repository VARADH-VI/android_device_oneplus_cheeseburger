# OnePlus 5 custom ROM build workspace

Base: LineageOS 22.2 (Android 15), device: cheeseburger. Device changes belong on lineage-22.2; this rom-manifest branch orchestrates the complete Android source checkout. The upstream Android manifest and its two includes are retained, with an absolute GitHub remote and explicitly declared device dependencies.

## Build

Use a Linux build host following the [official build prerequisites](https://wiki.lineageos.org/devices/cheeseburger/build/), ideally 32 GB RAM or more and 400 GB or more free disk. Install repo, Git, Android build dependencies and adb; configure Git identity.

```bash
mkdir -p ~/android/cheeseburger
cd ~/android/cheeseburger
repo init -u https://github.com/VARADH-VI/android_device_oneplus_cheeseburger.git -b rom-manifest
repo sync -c --fail-fast -j4
```

### Proprietary vendor files (required)

The public source does not include OnePlus proprietary binaries. From a matching installed official LineageOS 22.2 system with rooted ADB enabled, connect the OnePlus 5 and run the extraction script from the Android checkout. Alternatively extract from a matching unpacked ROM as documented by LineageOS. The device script extracts the common and device-specific files together.

```bash
adb devices
adb root
(cd device/oneplus/cheeseburger && ./extract-files.py)
```

Verify vendor/oneplus/cheeseburger and vendor/oneplus/msm8998-common exist before building.

```bash
source build/envsetup.sh
breakfast cheeseburger
brunch cheeseburger
```

Build outputs are under out/target/product/cheeseburger/. Do not flash without verifying a successful build and following the device installation guide. Google Apps are optional and must match Android 15 arm64.

## Personal skin plan

Initially preserve upstream telephony, camera, fingerprint, networking and power management. Customize launcher, resource overlays and then SystemUI; keep framework changes small. Fork individual upstream projects only when modifying them, and update their manifest entries. Benchmark battery and responsiveness against an unmodified build before claiming improvements.

## Status

Manifest configured; full source sync, proprietary extraction, compilation and on-device testing remain to be performed. Upstream branches are moving references; after a successful sync save a revision-pinned manifest with repo manifest -r -o pinned.xml for reproducibility.
