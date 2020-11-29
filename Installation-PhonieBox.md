# Installer l'OS sur Raspberry Pi

## En utilisant Raspberry Pi Imager
https://downloads.raspberrypi.org/imager/imager_1.4.exe

Installer sur une carte SD l'OS "Raspberry Pi OS Lite"

Mettre la carte SD dans le Raspberry et booter.

https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/INSTALL-stretch#install-raspbian-on-your-rpi

## `raspi-config`
- choisir la localisation (FR)
- Activer SSH
- Boot -> choisir Console Autologin - Text console

## Configurer le WiFi
https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/INSTALL-stretch#configure-the-wifi

## IP statique pour le Pi ?
https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/INSTALL-stretch#set-a-static-ip-address-for-your-rpi

## Samba ? Si nécessaire, SSH peut suffire
https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/INSTALL-stretch#samba-share-files-and-folder-over-your-home-network

# Installer PhonieBox

## Lancer la commande d'installation
~~~
cd; rm buster-install-*; wget https://raw.githubusercontent.com/MiczFlor/RPi-Jukebox-RFID/master/scripts/installscripts/buster-install-default.sh; chmod +x buster-install-default.sh; ./buster-install-default.sh
~~~

## Modifier le fichier php.ini
`php --ini` pour avoir le php.ini associé
~~~
file_uploads = On
upload_max_filesize = 0
max_file_uploads = 20
post_max_size = 0
~~~
https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/INSTALL-stretch#file-upload-via-web-app-changes-in-phpini

# Configurer la carte son
https://raspberrypi.stackexchange.com/questions/39928/unable-to-set-default-input-and-output-audio-device-on-raspberry-jessie

Modifier `sudo vi /usr/share/alsa/alsa.conf` pour changer
~~~
defaults.ctl.card 0
defaults.pcm.card 0
~~~
par (dans le cas de carte son USB)
~~~
defaults.ctl.card 2
defaults.pcm.card 2
~~~


Modifier `sudo vi ~/.asoundrc` pour changer
~~~
pcm.!default {
    type hw
    card 2
}

ctl.!default {
    type hw
    card 2
}
~~~


# Protéger l'OS de la carte SD en lecture seule
Pour éviter des problèmes de plantage de coupure alimentation.
https://github.com/MiczFlor/RPi-Jukebox-RFID/blob/develop/docs/PHONIEBOX_ReadOnly.md

Attention de bien choisir partition ext4 pour éviter les soucis avec les liens symboliques.


# Activation des GPIO

https://github.com/MiczFlor/RPi-Jukebox-RFID/tree/master/components/gpio_control

cd components/gpio_control/
sudo ./install.sh

Puis câbler avec ça :
https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Using-GPIO-hardware-buttons#pin-numbering-on-the-rpi





