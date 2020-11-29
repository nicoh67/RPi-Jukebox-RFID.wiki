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
`cd; rm buster-install-*; wget https://raw.githubusercontent.com/MiczFlor/RPi-Jukebox-RFID/master/scripts/installscripts/buster-install-default.sh; chmod +x buster-install-default.sh; ./buster-install-default.sh`


