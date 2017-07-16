# Raspberry pi as Jtag adapter

## Installing Openocd on raspberry pi (raspbian os):

```
sudo apt-get install git autoconf libtool make pkg-config libusb-1.0-0 libusb-1.0-0-dev telnet
git clone git://git.code.sf.net/p/openocd/code openocd
cd openocd/
./bootstrap
./configure --enable-maintainer-mode --enable-bcm2835gpio --enable-sysfsgpio
make -j4
sudo make install
```

![alt text](https://github.com/rohiniNarasipur/Jtag/blob/master/IMAG2821.jpg "Jtag")