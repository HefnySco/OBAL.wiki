# Configuring Raspberry


## Raspberry Pi OS Lite (Legacy)

Download [Raspberry Pi OS Lite (Legacy)](https://www.raspberrypi.com/software/operating-systems/ "Raspberry Pi OS Lite (Legacy)").
## Enable SPI & I2C Buses

It is important to enable I2C & SPI Buses. These are two interfaces that are needed to communicate with sensors on the board.

To enable them you need to execute command.

`sudo raspi-config
`
An interface will appear like the image below, and you can easily go through it to enable I2C & SPI.

[![Interface Options](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_interface_options.png "Enable SPI")](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_interface_options.png "Interface Options")

[![Select SPI](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_spi_options.png "Select SPI")](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_spi_options.png "Select SPI")


[![Enable I2C](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_spi_options_selected.png "Enable SPI")](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_spi_options_selected.png "Enable SPI")


[![Enable I2C](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_i2c_options_selected.png "Enable I2C")](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_i2c_options_selected.png "Enable I2C")

You then need to reboot the board and login again.

`sudo reboot now
`

## Change I2C Bus Speed

Now you need to **enable I2C bus speed 400KHz**. This is a simple step. run command:

`sudo nano /boot/config.txt
`
and search for **dtparam=i2c_arm=on** and add  **,i2c_arm_baudrate=400000** next to it.
the result should be:

[![/boot/config.txt](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_config.png "/boot/config.txt")](https://raw.githubusercontent.com/HefnySco/OBAL/main/images/rpi_config_config.png "/boot/config.txt")

**dtparam=i2c_arm=on,i2c_arm_baudrate=400000**
then press CTRL-X and save and exit.
you need to restart again

`sudo reboot now
`


IMPORTANT OBAL is tested on [Raspberry Pi OS Lite (Legacy)](https://www.raspberrypi.com/software/operating-systems/), Although Ardupilot can run on [Raspberry Bullseye-64bit](https://downloads.raspberrypi.org/raspios_lite_arm64/images/raspios_lite_arm64-2022-09-26/2022-09-22-raspios-bullseye-arm64-lite.img.xz) after this [PR-22418](https://github.com/ArduPilot/ardupilot/pull/22418), but you need to recombile Linux kernel to enable CONFIG_STRICT_DEVMEM. for more details about this topic pleae check my article [here](https://medium.com/@mohammad.hefny/running-ardupilot-on-raspberry-os-64-bullseye-832f7d28bc22).

Remaining steps are the same for both OS-Legacy or OS-64.
