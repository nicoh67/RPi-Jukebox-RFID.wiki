# Installer l'OS sur Raspberry Pi

## En utilisant Raspberry Pi Imager
https://downloads.raspberrypi.org/imager/imager_1.4.exe

Installer sur une carte SD l'OS "Raspberry Pi OS Lite"

Mettre la carte SD dans le Raspberry et booter.

https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/INSTALL-stretch#one-line-install-command

## `raspi-config`
- choisir la localisation (fr_FR.UTF-8)
- Localisation Europe/Paris
- Choisir clavier French (si besoin de connexion directe)
- Activer SSH
- Boot -> choisir Console Autologin - Text console
- Configurer Wifi (entrer SSID & passphrase)

## Configurer le WiFi
https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/INSTALL-stretch#configure-the-wifi

Si Power Managment On (mais visiblement Off par défaut)

`sudo iwconfig wlan0 power off`


## IP statique pour le Pi ?
Pas besoin chez moi, DHCP avec réservation adresse MAC, mais si besoin :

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

https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Troubleshooting-FAQ#audio-is-not-working

Modifier `sudo vi /usr/share/alsa/alsa.conf` pour changer
~~~
defaults.ctl.card 0
defaults.pcm.card 0
~~~
par (dans le cas de carte son USB)
ATTENTION ! Si l'HDMI est branché, il est positionné en 0,
cela décale l'index de l'USB à 2 (donc si l'HDMI est branché, 1=headphones et 2=USB).
~~~
defaults.ctl.card 1
defaults.pcm.card 1
~~~

Modifier `sudo vi ~/.asoundrc` et `sudo vi /etc/asound.conf` pour changer
~~~
pcm.!default {
    type hw
    card 1
}

ctl.!default {
    type hw
    card 1
}
~~~

Si cela ne fonctionne pas, aller dans les Settings de PhonieBox > "External Devices & Interfaces" > "Select volume manager" et choisir "amixer".

Atention, avec 'amixer', il semble qu'un backup pose problème. Essayer plutôt avec mpd.

`$ sudo reboot`

## Son par bluetooth

https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Bluetooth

Attention par contre à modifier le fichier `sudo vi /etc/asound.conf` comme suit  (et non comme indiqué sur la page) :
```
pcm.btsam {
    type plug
    slave.pcm {
        type bluealsa
**        service "org.bluealsa"**
        #interface "hci0"
        device "A8:E2:C1:5F:05:48"
        profile "a2dp"
        delay -20000
    }
    hint {
        show on
        description "Salle à manger"
    }
}
```




# Protéger l'OS de la carte SD en lecture seule
Pour éviter des problèmes de plantage de coupure alimentation.
https://github.com/MiczFlor/RPi-Jukebox-RFID/blob/develop/docs/PHONIEBOX_ReadOnly.md

Attention de bien choisir partition ext4 pour éviter les soucis avec les liens symboliques.


# Activation des GPIO
https://github.com/MiczFlor/RPi-Jukebox-RFID/tree/master/components/gpio_control

Puis câbler avec ça :
https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Using-GPIO-hardware-buttons#pin-numbering-on-the-rpi

![](https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/img/GPIO-pin-numbering.png)

* Rotary Encoder : Volume Up/Down GPIO5/GPIO6 (PIN29/PIN31) and GND, GPIO12 (PIN36) pour le Switch
* ROUGE : Play/Pause/Halt (or how you call it) GPIO27 (PIN13) and GND
* VERT  : Next GPIO23 (PIN16) and GND
* JAUNE : Previous GPIO22 (PIN15) and GND
* BLEU : Zzz (mise en veille dans 15 minutes) GPIO19 (PIN35) and GND
* NOIR : Shutdown (Appui 2 secs) GPIO3 (PIN5) and GND (Pimoroni On/Off Shim)


## Utiliser un potentiomètre simple pour régler le volume (non inclus dans PhonieBox)

Besoin de faire un montage et un script Python expliqués ici :
http://razzpisampler.oreilly.com/ch08.html

![](http://razzpisampler.oreilly.com/images/rpck_1201.png)




# Activation du RFID-read (RC522)

Le plus simple est de l'avoir déjà connecté, en suivant les consignes de cette page :

https://github.com/MiczFlor/RPi-Jukebox-RFID/wiki/Wiring_for_RC522_card_reader

(ou celle-ci, plus simple) : https://raspberry-pi.fr/rfid-raspberry-pi/

Si vous avez connecté par la suite, il faut :
* Lancer le script `/home/pi/RPi-Jukebox-RFID/components/rfid-reader/RC522/setup_rc522.sh` (lui donner les droits d'exécution si ça ne marche pas)
* Lancer `/home/pi/RPi-Jukebox-RFID/scripts/daemon_rfid_reader.py` et passer une carte RFID pour tester :)


# Bouton On/Off
Utiliser le Pomoroni On/Off Shim ?

https://www.youtube.com/watch?v=9S8yvfvFSNg

# Optimisations de consommation d'énergie

Pour éteindre la lumière LED Power du Raspberry au démarrage, vous pouvez ajouter cette ligne de code dans ~/.bashrc :

`echo 0 | sudo tee /sys/class/leds/led1/brightness`

Pas encore trouvé comment éteindre la LED du RC522 (possibilité avec Soft-power mode ?? https://forum.arduino.cc/index.php?topic=406061.0)



# Backup de carte SD
Comme la carte SD peut souffrir d'extinctions brutales du Raspberry, il est vivement conseillé de la sauvegarder.

Sous Windows, en utilisant [Win32DiskImager](https://sourceforge.net/projects/win32diskimager/) pour la sauvegarde dans un fichier .img.

**ATTENTION !** Il est vivement conseillé de bien vérifier après une sauvegarde qu'elle a bien fonctionné en la restaurant sur une autre carte SD et en testant dans le Raspberry (il m'a fallu 3 tentatives avant d'avoir une image qui fonctionne bien).

## Restauration de la sauvegarde
* Insérer la nouvelle carte SD
* Pour être sûr, formatter avec [SD Card Formatter](https://www.sdcard.org/downloads/formatter/)
* Pour être sûr, utiliser Raspberry Pi Imager avec l'image "Raspberry Pi OS Lite (32-bit)
* Ressortez la carte SD, et remettez-là dans le lecteur du PC
* Utiliser Win32DiskImager en faisant écrire, à partir du fichier .img créé par la sauvegarde.

## Sauvegarde programmée
En cours de préparation : Sauvegarde par le réseau ou sur clé USB des settings et du dossier audiofolders, et possibilité de restauration rapide.