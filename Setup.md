# Setup
## Raspbian
Note: We use [NOOBS](https://www.raspberrypi.org/downloads/noobs/) to install the operating system onto the Pi. The kit we are using came with NOOBS preinstalled on an SD card, but if needed it can be downloaded and copied to an SD card (see instructions [here](https://www.raspberrypi.org/learning/software-guide/quickstart/) if you need help).
1. To install Raspbian, we simply need to boot the Pi to NOOBS and select Raspbian in the list of options. Select the language and keyboard as desired. Then hit the 'i' key or click Install. (Note: to reset the Pi to you can hit the shift key during boot to launch NOOBS again and reinstall Raspbian.)

[[images/noobs.gif]]

## Connect to WiFi
In most cases you can use the instructions [here](https://www.raspberrypi.org/learning/software-guide/wifi/) to connect to wifi.

If connecting to a network with a setup more complicated than a shared key (such as a corporate network), follow these instructions:
1. Open a terminal and type: sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
2. Edit that file, add something like (example for MSCHAP):

```
network={
 ssid="[ssid]"
 key_mgmt=WPA-EAP
 eap=PEAP
 identity="[domain]\[username]"
 password="[password]"
 phase2="auth=MSCHAPV2"
}
```
3. CTRL-O, enter to save, CTRL-X to exit
4. Reboot (sudo reboot)