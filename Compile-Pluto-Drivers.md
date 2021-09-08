Instructions for compiling the gnuradio drive for the Adalm-Pluto

# Suse Dependencies
```bash
sudo zypper install libxml2-devel boost-devel doxygen
sudo zypper install libusb-1_0-devel
sudo zypper install gnuradio gnuradio-devel 
sudo zypper install libboost_filesystem1_66_0-devel libboost_system1_66_0-devel libboost_thread1_66_0-devel libboost_date_time1_66_0-devel
sudo zypper in python-devel swig
```

# Ubuntu Dependencies
```bash
sudo apt-get install python-dev swig libboost-all-dev doxygen cmake libxml2-dev flex bison libaio-dev libavahi-client-dev libavahi-common-dev
```

You can install gnuradio using the ubuntu system installer first, and then run through these steps.

# Install
```bash
git clone https://github.com/analogdevicesinc/libiio

cd libiio
git submodule update --init --recursive
mkdir build
cd build
cmake ..
make 
sudo make install




git clone https://github.com/analogdevicesinc/libad9361-iio.git

cd libad9361-iio
git submodule update --init --recursive  
mkdir build
cd build
cmake ..
make 
sudo make install



git clone https://github.com/analogdevicesinc/gr-iio

cd gr-iio
mkdir build
cd build
cmake  -DCMAKE_INSTALL_PREFIX=/usr ..
make -j
sudo make install
sudo ldconfig
```

# Test It
Plug a pluto in, and run `iio_info -s` or `iio_info -u usb:`  Copy the `usb:1.57.5`.  Make a gnuradio block "PlutoSDR Source" and paste it into the "Device URI" field and try it.
