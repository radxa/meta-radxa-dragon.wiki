## Requirement

- Airbox Dragon 100
- Power supply
    - DC 12V Power adapter
- USB Male A to Male A cable. USB C to USB A cable does not work on all PCs.
- USB A to USB C cable for serial debug

## Boot Airbox Dragon 100 into EDL Download Mode

- Press and hold the EDL button.
- Plug in the DC power cable to power Airbox Dragon 100.
- Connect one end of the USB A-to-A cable to the PC and the other end to the upper USB 3.0 port on Airbox Dragon 100.
- Check the device `9008` on the PC.

```
$ lsusb
...
Bus 001 Device 039: ID 05c6:9008 Qualcomm, Inc. Gobi Wireless Modem (QDL mode)
...
```

## Build Yocto image for Airbox Dragon 100

1. Download Qualcomm Yocto and the supporting layers:

```
mkdir workspace
cd workspace
repo init -u https://github.com/quic-yocto/qcom-manifest -b qcom-linux-scarthgap -m qcom-6.6.90-QLI.1.5-Ver.1.0.xml
repo sync
```

2. Add layer meta-radxa-dragon

```
git clone git@github.com:radxa/meta-radxa-dragon.git layers/meta-radxa-dragon -b scarthgap
```

3. Build machine qcs9075-airbox-dragon-100

```
export EXTRALAYERS="meta-radxa-dragon"
export MACHINE="qcs9075-airbox-dragon-100"
MACHINE=${MACHINE} DISTRO=qcom-wayland QCOM_SELECTED_BSP=custom source setup-environment
bitbake qcom-multimedia-image
```

## FAQs

1.Add more packages

Add the following lines to file qcs9075-airbox-dragon-100.conf

```
IMAGE_INSTALL:append = " \
    alsa-utils \
    evtest \
    e2fsprogs \
    gptfdisk \
    i2c-tools \
    iperf3 \
    libgpiod \
    libgpiod-dev \
    libgpiod-tools \
    memtester \
    parted \
    pciutils \
    picocom \
    ppp \
    stress-ng \
    util-linux \
    usbutils \
    linux-firmware-iwlwifi-7265d \
    linux-firmware-ibt-hw-37-8 \
"
```
