## Requirement

- Dragon Q6A with SPI Nor Flash on board
- UFS Module
- Power supply
    - Power adapter which supports USB Type-C PD 2.0 with 12V/2A
    - A dummy 12V power adapter with USB C tail will also work.
- USB Male A to Male A cable. USB C to USB A cable does not work on all PCs.
- USB to TTL cable (3.3V). See [UART Serial Console](https://docs.radxa.com/en/rock5/rock5b/radxa-os/serial)

## Boot Dragon Q6A into EDL Download Mode

- Press and hold the EDL button.
- Plug in the Type-C power cable to power Dragon Q6A.
- Connect one end of the USB A-to-A cable to the PC and the other end to the blue USB 3.0 port on Dragon Q6A.
- Check the device `9008` on the PC.

```
$ lsusb
...
Bus 001 Device 057: ID 05c6:9008 Qualcomm, Inc. Gobi Wireless Modem (QDL mode)
...
```

## Build Yocto image for Dragon Q6A

1. Download Qualcomm Yocto and the supporting layers:

```
mkdir workspace
cd workspace
repo init -u https://github.com/quic-yocto/qcom-manifest -b qcom-linux-scarthgap -m qcom-6.6.90-QLI.1.5-Ver.1.1.xml
repo sync
```

2. Add layer meta-radxa-dragon

```
git clone git@github.com:radxa/meta-radxa-dragon.git layers/meta-radxa-dragon -b scarthgap
```

3. Build machine qcs6490-radxa-dragon-q6a

```
export EXTRALAYERS="meta-radxa-dragon"
export MACHINE="qcs6490-radxa-dragon-q6a"
MACHINE=${MACHINE} DISTRO=qcom-wayland QCOM_SELECTED_BSP=custom source setup-environment
bitbake qcom-multimedia-image
```

## FAQs

1.Add more packages

Add the following lines to file qcs6490-radxa-dragon-q6a.conf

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
    stress-ng \
    util-linux \
    usbutils \
    wifibt-firmware-aic8800d80-usb \
"
```
