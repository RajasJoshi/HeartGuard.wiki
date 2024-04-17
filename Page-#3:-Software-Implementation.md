Here, the software development process is outlined, including the programming languages used, libraries, and development tools.

* **Programming Language:** C++
* **Libraries:**
  * **ECG Signal Processing:**  iir1
  * **PPG Signal Processing:**  CircularDelay, DigitalFilter
  * **GPIO Control:** libgpiod
  * **User Interface:** QT5
* **Development Tools**
  * **Compilers and tools:** cmake, a modern C++17 compiler (`gcc-8`, `clang-6.0`, `MSVC 2017` or above),
  
## 3.2.1 Software Setup Instructions

Before running the HeartGuard Lite software, you need to install some tools on your Raspberry Pi. Here are the steps:

1. Update your Raspberry Pi:

```shell
sudo apt update
sudo apt upgrade
```

Install the C++ compiler and cmake:

```shell
sudo apt install build-essential cmake
```

Install the libgpiod-dev library:

```shell
sudo apt install libgpiod-dev
```

Install the QT5 development packages:

```
apt-get install qtdeclarative5-dev-tools
apt-get install libqcustomplot-dev
```

To install the iir library, please follow the instructions mentioned in [iir1](https://github.com/berndporr/iir1)

These commands will install the GCC C++ compiler, cmake, and the libgpiod-dev library, iir1 library and QT5 libraries which are required to build and run the HeartGuard Lite software.

### Enabling I2C on Raspberry Pi

Before running the HeartGuard Lite software, you need to enable the I2C interface on the Raspberry Pi. Here are the steps:

1. Open the Raspberry Pi configuration tool from the terminal:

```shell
sudo raspi-config
```

2. Navigate to 5 Interfacing Options and press Enter.
3. Navigate to `P5 I2C` and press Enter.
4. When asked Would you like the ARM I2C interface to be enabled?, select <Yes> and press Enter.
5. You should see a message saying `The ARM I2C interface is enabled`. Press Enter to continue.
6. Finally, select `<Finish>` to exit the configuration tool.

#### Enabling I2C-0 on Raspberry Pi

The I2C-0 interface is typically used for HAT EEPROM, but it can be used for other purposes if you're not using a HAT that requires the EEPROM. Here are the steps to enable it:

1. Open the `/boot/config.txt` file in a text editor:

```shell
sudo nano /boot/config.txt
```

2. Add the following line to the end of the file:

```
dtparam=i2c_vc=on
```

3. Save the file and exit the text editor.

After enabling I2C, you should reboot your Raspberry Pi:

```shell
sudo reboot
```

After the Raspberry Pi reboots, you can check that the I2C interface has been enabled by running:

```shell
ls /dev/*i2c*
```

You should see /dev/i2c-1 and /dev/i2c-0 in the output, which indicates that the I2C interface is enabled.

## Available CMake Options

* BUILD_SHARED_LIBS - enables or disables the generation of shared libraries

## How to build from command line

The backend Heartguard application can be built using the following commands:

```shell
cd HeartGuard/Software/Firmware/
mkdir -p build # md build (on Windows)
cd build
cmake -DBUILD_SHARED_LIBS=FALSE -DCMAKE_BUILD_TYPE=Release ..
cmake --build .
cmake --build . --target package
```

The frontend Heartguard application can be built using the following commands:

```shell
cd HeartGuard/Software/GUI/
cmake -B build
cd build
cmake --build .
```

## How to run the heartguard applications

Once you are done compiling the backend application, to run it, navigate to the heartguard compilation folder and run it using the commands:

```shell
cd HeartGuard/Software/Firmware/build/project/heartguard
sudo./heartguard
```

To run the front end, in a separate tab navigate to the GUI compilation folder and run it using the commands:

```shell
cd HeartGuard/Software/GUI/
sudo ./heartguard_lite
```