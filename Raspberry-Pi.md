# Setup
Burn the image to the micro SD card with `rpi-imager` that can be found [here](https://www.raspberrypi.com/software/).

## GPIO Pins
> Raspberry Pi can be powered by proving **5V/3A** to `pin 4` (+) and `pin 6` (GND) or `pin 2` (+) and `pin 6` (GND)

<img src="https://github.com/UARK-AICV/UARK-AICV.github.io/assets/39104615/797555ac-36ce-4ed1-8ae9-573125e8bb53" alt="gpoi pin drawing" width="800"/>


```bash
sudo raspi-config

# > select (Advanced Options) > select (Network Config) > select (Network Manager)
```

## Kobuki
```
sudo apt install cmake -y
```