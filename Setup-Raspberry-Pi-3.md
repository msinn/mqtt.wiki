# Setup Raspberry Pi 3

## Create SD card with Raspbian operation system
- Download Raspbian **Jessie** or **Jessie-Lite** image from [raspberrypi.org](https://raspberrypi.org/downloads)
- Write Raspbian image to micro-SD card:
  - on MacOS use the tool **Etcher** to create the card. Etcher can be downloaded [here](https://etcher.io)

## Enable ssh on Raspbian (before first boot)
- after writing the image to the card, mount the image to your desktop computer
  - Etcher does that automatically
- copy an empty file to the mounted **boot** partition. The file must be named **ssh** (without extension)
- enter the micro-SD card into the Raspberry Pi

## First start of the Raspberry Pi
- Connect the Raspberry Pi to your ethernet network
- boot up your Raspberry Pi

```

```

- anmelden mit ssh
    - evtl. public ssh key auf den pi kopieren
        - ssh-copy-id -i ~/.ssh/id_rsa.pub pi@my.ip.address
            - evtl .mit option .o <ssh -o options> vor dem hostnamen
                - ssh -o StrictHostKeyChecking=no pi@10.0.0.189
        - wenn ssh-copy nicht installiert:
            - 
            - cat ~/.ssh/id_rsa.pub | ssh -o StrictHostKeyChecking=no pi@10.0.0.189 mkdir .shh && ’umask 0077; cat >>.ssh/authorized_keys'

- anmelden mit: pi@<hostname> password:raspberry 
    - (Achtung bei physischer Tastatur (kein ssh): englische Tastatur! -> z ist y)
    - Grundkonfiguration mit sudo raspi-config
        - 1. Password ändern
        - 2. Hostnamen anpassen
        - 3: BootOptions: B1: Desktop / CLI
        - 4:I1 - I3:  Tastatur auf deutsch umstellen
            - locale: de_DE.UTF-8
        - 

- WLAN konfigurieren
    - sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
    - - country=DE setzen (statt =GB)
    - hinzufügen:
        - network={     ssid=“SiBa“     psk=“GcfFcAB7vcMn“     key_mgmt=WPA-PSK
    - Energiesparmodus deaktivieren, damit sich der Pi nicht vom WLAN trennt
        - sudo nano /etc/network/interfaces
        - am Ende einfügen (bei Test nicht gemacht):
            - pre-up iw dev wlan0 set power_save off post-down iw dev wlan0 set power_save on
    - Netzwerk Interface wlan0 neu starten:
        - sudo ifdown wlan0 && sudo ifup wlan0

- System mit den neuesten Updates versorgen
    - sudo apt-get -y update
    - sudo apt-get -y upgrade
