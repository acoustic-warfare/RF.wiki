Welcome to the RF wiki!
# Prerequsites
## Python3
```
sudo apt install python3
sudo apt install python3-dev
sudo apt install pip
```
## Kraken

1. Clone the [RF repo](https://github.com/acoustic-warfare/RF)

Run ```git submodule update --init``` from within the RF repo to init the heimdall daq firmware submodule

2. Install custom KrakenRF RTL-SDR kernel driver
```
cd ~/
git clone https://github.com/krakenrf/librtlsdr
cd librtlsdr
sudo cp rtl-sdr.rules /etc/udev/rules.d/rtl-sdr.rules
mkdir build
cd build
cmake ../ -DINSTALL_UDEV_RULES=ON
make
sudo ln -s ~/librtlsdr/build/src/rtl_test /usr/local/bin/kraken_test

echo 'blacklist dvb_usb_rtl28xxu' | sudo tee --append /etc/modprobe.d/blacklist-dvb_usb_rtl28xxu.conf
```

Restart the system ```sudo reboot```

3. navigate to ```RF/src/kraken/heimdall_daq_fw/Firmware/_daq_core``` 

Copy librtlsdr library and includes to the _daq_core folder
```
cp ~/librtlsdr/build/src/librtlsdr.a .
cp ~/librtlsdr/include/rtl-sdr.h .
cp ~/librtlsdr/include/rtl-sdr_export.h .
```

Run ```make``` to build the data acquisition firmware

4. Navigate back into root of the repo and run ```docker build -t kraken .``` to build the docker image

5. To run the krakensdr direction of arrival code run ```./start.sh```

## PlutoSDR
To use the PlutoSDR there is a quick guide on analogs [page](https://wiki.analog.com/university/tools/pluto/users/quick_start) to follow.

### Using Python for the PlutoSDR.
To be able to use python with Pluto you need to install the adi library. This can be done by:

`pip install pyadi-iio`

and then to use the library:

```
import adi
# Create device from specific uri address
sdr = adi.ad9361(uri="ip:192.168.2.1")
# Get data from transceiver
data = sdr.rx()

```

## UHD
Clone the [AntSDR UHD repo](https://github.com/MicroPhase/antsdr_uhd) and run their [Quick start guide](https://github.com/MicroPhase/antsdr_uhd). 

## Aactivator
install .deb file from [aactivator github releases](https://github.com/Yelp/aactivator/releases)
```
sudo apt install /$HOME/Downloads/aactivator_2.0.0_all.deb
sudo apt install pip
sudo apt install mlocate
sudo apt autoremove
pip install --upgrade virtualenv
```
Lastly add in the .zshrc or .bashrc file
```
eval "$(aactivator init)"
```
Now when you enter the project directory a activation script will create a virtual environment and more. 

## Python libraries
If the activation script failed the required python packages are installed using:
```
pip install numpy
pip install matplotlib
pip install scipy
pip install pyhackrf
pip install pyargus
```