# Getting Started

## Prerequisites

The following packages have been used while developing this application.
> **(NOTE some things may be missing and others are not actually needed)**

Install the following packages:
*	alsa-utils
*	cmake
*	libboost-all-dev
*	libusb-1.0.0-dev
*	libssl-dev
*	libprotobuf-dev
*	protobuf-c-compiler
*	protobuf-compiler
*	libqt5multimedia5
*	libqt5multimedia5-plugins
*	libqt5multimediawidgets5
*	qtmultimedia5-dev
*	libqt5bluetooth5
*	libqt5bluetooth5-bin
*	qtconnectivity5-dev
*	pulseaudio
*	librtaudio-dev
*	librtaudio6
*	libkf5bluezqt-dev
*	libtag1-dev
```
sudo apt update
sudo apt install <package>
```
> **NOTE add multiple packages with a single space between**

If you plan on using the Qt video library instead of the OMX library (i.e. not using a Raspberry Pi) you'll also most likely want to install the following packages:

>> **The option to build with the Qt Video Library instead is available when using a Raspberry Pi 3 (or later) or another Linux device:**

*	libgstreamer1.0-0
*	gstreamer1.0-plugins-base
*	gstreamer1.0-plugins-good
*	gstreamer1.0-plugins-bad
*	gstreamer1.0-plugins-ugly
*	gstreamer1.0-libav
*	gstreamer1.0-doc
*	gstreamer1.0-tools
*	gstreamer1.0-x
*	gstreamer1.0-alsa
*	gstreamer1.0-gl
*	gstreamer1.0-gtk3
*	gstreamer1.0-qt5
*	gstreamer1.0-pulseaudio
```
sudo apt install <package>
```
### NOTE add multiple packages with a single space between

Raspberry Pi Specifically
For a Raspberry Pi, you will also need to run the following commands to build the ilclient:
```
cd /opt/vc/src/hello_pi/libs/ilclient
make
```

### Building
Clone the repo with all submodules:
```
cd ~
git clone https://github.com/rsjudka/intelligent-auto
cd intelligent-auto
```
It is assumed you have cloned this repo with all submodules and are in it’s root directory before moving on.  Pay close attention to the next steps as they are split between whether or not a raspberry pi is used.

If NOT on a Raspberry Pi, use the following commands:
```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ../
make
```
If using a Raspberry Pi, use the following instead:
```
mkdir build
cd build
cmake -DRPI_BUILD=TRUE -DCMAKE_BUILD_TYPE=Release ../
make
```