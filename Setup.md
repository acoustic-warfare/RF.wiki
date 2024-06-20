Welcome to the RF wiki!
# Prerequsites
## Python3
```
sudo apt install python3
sudo apt install python3-dev
sudo apt install pip
```
## UHD
Can be read about here: [UHD](https://files.ettus.com/manual/page_install.html). 
```
sudo apt-get install libuhd-dev uhd-host
sudo apt-get install -y python3-uhd 
```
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
