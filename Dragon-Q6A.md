## Requirement

- Dragon Q6A with SPI Nor Flash on board
- UFS Module
- Power supply
    - Power adapter which supports USB Type-C PD 2.0 with 12V/2A
    - A dummy 12V power adapter with USB C tail will also work.
- USB Male A to Male A cable. USB C to USB A cable does not working on all PCs.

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