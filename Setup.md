Welcome to the RF wiki!
# Prerequsites
## Python3
```
sudo apt install python3
sudo apt install python3-dev
sudo apt install pip
```
## Kraken

clone the [RF repo](https://github.com/acoustic-warfare/RF)

run ```git submodule update --init``` from within the RF repo to init the heimdall daq firmware submodule

navigate to ```RF/src/kraken/heimdall_daq_fw/Firmware/_daq_core``` and run ```make``` to build the data acquisition firmware

navigate back into root of the repo and run ```docker build -t kraken .``` to build the docker image

to run the krakensdr direction of arrival code run ```./start.sh```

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