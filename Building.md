# Getting Started

## Prerequisites

The following packages have been used while developing this application.
> **(NOTE some things may be missing and others are not actually needed)**

**1. Install the following packages:**

```
sudo apt update
sudo apt install alsa-utils cmake libboost-all-dev libusb-1.0.0-dev libssl-dev libprotobuf-dev protobuf-c-compiler protobuf-compiler libqt5multimedia5 libqt5multimedia5-plugins libqt5multimediawidgets5qtmultimedia5-dev libqt5bluetooth5 libqt5bluetooth5-bin qtconnectivity5-dev pulseaudio librtaudio-dev librtaudio6 libkf5bluezqt-dev libtag1-dev
```

If you plan on using the Qt video library instead of the OMX library you'll also have to install the following packages and follow the proceeding instruction:

```sudo apt install qt5-default qml-module-qtquick2 qtdeclarative5-dev qtmultimedia5-dev libqt5multimedia5-plugins qml-module-qtquick* qml-module-qtmultimedia qml-module-qt-labs-settings qml-module-qt-labs-folderlistmodel libqt5xmlpatterns5-dev libqt5bluetooth5 qtconnectivity5-dev qml-module-qtbluetooth libqt5charts5 qml-module-qtcharts```

```sudo apt-get install build-essential protobuf-compiler libusb-1.0-0-dev libssl-dev openssl libglib2.0-dev libboost-dev libudev-dev libtag1-dev libprotobuf-dev libgstreamer1.0-dev gstreamer1.0-plugins-base-apps gstreamer1.0-plugins-bad gstreamer1.0-libav gstreamer1.0-alsa libgstreamer-plugins-base1.0-dev gstreamer1.0-pulseaudio libfaad-dev libfftw3-dev librtlsdr-dev libusb-1.0-0-dev mesa-common-dev libglu1-mesa-dev zlib1g-dev portaudio19-dev libsndfile1-dev libsamplerate0-dev bluez bluez-obexd pulseaudio-module-bluetooth qtconnectivity5-dev qml-module-qtbluetooth libkf5bluezqt-dev qml-module-org-kde-bluezqt qtbase5-private-dev libcanberra-dev libgconf2-dev libpulse-dev libmp3lame-dev libsoapysdr-dev libmpg123-dev```

Then compile and build qt-gstreamer:
```
git clone git://anongit.freedesktop.org/gstreamer/qt-gstreamer
cd qt-gstreamer
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=/usr -DCMAKE_INSTALL_LIBDIR=lib/$(dpkg-architecture -qDEB_HOST_MULTIARCH) \
-DCMAKE_INSTALL_INCLUDEDIR=include -DQT_VERSION=5 -DCMAKE_BUILD_TYPE=Release -DCMAKE_CXX_FLAGS=-std=c++11
make -j4
sudo make install
sudo ldconfig
```

**2. Then continue following the steps to build Intelligent-Auto:**

_**Raspberry Pi Specifically**_
For a Raspberry Pi, you will also need to run the following commands to build the ilclient:
```
cd /opt/vc/src/hello_pi/libs/ilclient
make
```


**3. Clone the repo with all submodules:**
```
cd ~
git clone https://github.com/rsjudka/intelligent-auto
cd intelligent-auto
```
_Pay close attention to the next steps as they are split between whether or not a raspberry pi is used._

_If NOT on a Raspberry Pi, use the following commands:_
```
mkdir build
cd build
cmake -DCMAKE_BUILD_TYPE=Release ../
make
```
_If using a Raspberry Pi, use the following instead:_
```
mkdir build
cd build
cmake -DRPI_BUILD=TRUE -DCMAKE_BUILD_TYPE=Release ../
make
```

_If building on a Raspberry Pi with qt-gstreamer, use the following cmake command instead:_
```
cmake -DRPI_BUILD=True -DGST_BUILD=True -DCMAKE_BUILD_TYPE=Release ../
```

If using qt-gstreamer, from a terminal run the following command:
 ```raspi-config```
Enable the experimental GL driver with **fake KMS** under **Advanced Options**.

Bump up the memory split to **256** for good measure.






The following list of packages were required to be installed to build Intelligent-Auto and the possible variations:

*  	alsa-utils
*  	cmake
*  	libboost-all-dev
*  	libusb-1.0.0-dev
*  	libssl-dev
*  	libprotobuf-dev
*  	protobuf-c-compiler
*  	protobuf-compiler
*  	libqt5multimedia5
*  	libqt5multimedia5-plugins
*  	libqt5multimediawidgets5
*  	qtmultimedia5-dev
*  	libqt5bluetooth5
*  	libqt5bluetooth5-bin
*  	qtconnectivity5-dev
*  	pulseaudio
*  	librtaudio-dev
*  	librtaudio6
*  	libkf5bluezqt-dev
*  	libtag1-dev
*       build-essential 
*       protobuf-compiler 
*       libusb-1.0-0-dev 
*       libssl-dev openssl 
*       libglib2.0-dev 
*       libboost-dev 
*       libudev-dev 
*       libtag1-dev 
*       libprotobuf-dev 
*       libgstreamer1.0-dev 
*       gstreamer1.0-plugins-base-apps 
*       gstreamer1.0-plugins-bad 
*       gstreamer1.0-libav 
*       gstreamer1.0-alsa 
*       libgstreamer-plugins-base1.0-dev 
*       gstreamer1.0-pulseaudio 
*       libfaad-dev 
*       libfftw3-dev 
*       librtlsdr-dev 
*       libusb-1.0-0-dev 
*       mesa-common-dev 
*       libglu1-mesa-dev 
*       zlib1g-dev 
*       portaudio19-dev 
*       libsndfile1-dev 
*       libsamplerate0-dev 
*       bluez 
*       bluez-obexd 
*       pulseaudio-module-bluetooth 
*       qtconnectivity5-dev 
*       qml-module-qtbluetooth 
*       libkf5bluezqt-dev 
*       qml-module-org-kde-bluezqt 
*       qtbase5-private-dev 
*       libcanberra-dev 
*       libgconf2-dev 
*       libpulse-dev 
*       libmp3lame-dev 
*       libsoapysdr-dev 
*       libmpg123-dev