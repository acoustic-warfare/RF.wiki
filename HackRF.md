sudo apt install hackrf
sudo hackrf_info

Download hackrf-2024.02.1 from releses at greatscottgadgets/hackrf github
cd Downloads/hackrf-2024.02.1/firmware-bin
hackrf_spiflash -w hackrf_one_usb.bin

hackrf_info should now display: Firmware Version: 2024.02.1


