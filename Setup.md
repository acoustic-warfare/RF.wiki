Welcome to the RF wiki!
# Prerequsites
## Python3
```
sudo apt install python3
sudo apt install python3-dev
sudo apt install pip
```
## UHD
Clone the [AntSDR UHD repo](https://github.com/MicroPhase/antsdr_uhd) and run their [Quick start guide](https://github.com/MicroPhase/antsdr_uhd). 

## SoapySDR
```
sudo apt-get install cmake g++ libpython3-dev python3-numpy swig
git clone https://github.com/pothosware/SoapySDR.git
cd SoapySDR
mkdir build
cd build
cmake ..
make -j`nproc`
sudo make install -j`nproc`
sudo ldconfig #needed on debian systems
SoapySDRUtil --info
```
## Python libraries
```
pip install numpy
pip install matplotlib
pip install scipy
pip install pyhackrf
pip install pyargus
```
