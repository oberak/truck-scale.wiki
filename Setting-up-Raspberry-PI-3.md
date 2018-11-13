# Setting up Raspberry pi 3

***
## Components
* Raspberry Pi 3 x 1
* Mirco SD Card 8GB x 1
* Power, Monitor, Keyboard, Mouse, WI-FI

## Install Raspbian(O/S)
* Download : https://www.raspberrypi.org/downloads/
* Image writer download & install: https://etcher.io/
  * Write Raspbian image to Micor SD Card using Image writer

## Raspberry Pi config
### Connect Wi-fi
### Enable SSH
```
$ sudo raspi-config
    >> Interfacing Options > SSH > Enable
$ ifconfig # check IP address
$ connect to pi@[your IP]   using default password "raspberry"
```

### Install SSH Client for windows
  * download: https://mremoteng.org/
  * Install
  * Open
  * choose connection ( Server )
  * Hostname/IP ( 192.168.16.111 )
  * Username ( pi )
  * password ( raspberry)
  * Protocol ( SSH version 2 )
  * connect to Raspberry Pi

  * $ sudo apt-get update
  * $ sudo apt-get dist-upgrade
  * $ curl -sl https://deb.nodesource.com/setup_8.x | sudo -E bash -
  * $ sudo apt-get install -y nodejs
  * $ node -v

### Go to GPIO

### Cannot connect error
```
Go to terminal
$ open.ssh
If same ip address=> delete
```

### install electron
 * $ sudo npm install -g electron --unsafe-perm=true --allow-root