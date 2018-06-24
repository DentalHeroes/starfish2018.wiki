# Setup
## Install Raspbian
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
## Update Software
We use the Debian Advanced Package Tool ([APT](https://wiki.debian.org/Apt)) to update the software on the Pi.
1. Open a terminal. This can be done via the Raspberry Pi menu or using the shortcut.

[[images/open-terminal.png]]

2. In the terminal type `sudo apt-get update`. Note: sudo is a special command that runs the subsequent command as superuser. For more information on sudo (and on any command) you can type "man [command]", such as `man sudo`.
3. Then type `sudo apt-get upgrade`. Note: this step may take quite some time, up to an hour or more depending on your Internet connection speed, wifi network, and the number of updates needed.
## Set Up Secure Shell (Optional)
It is possible to set up SSH to allow the Raspberry Pi to be accessed remotely from another computer. 
1. Click the Raspberry Pi menu, then Preferences, and then Raspberry Pi Configuration.
2. Select the Interfaces tab.
3. Click the Enabled radio button next to SSH.
4. Open a terminal and type `ifconfig`. The output will contain the IP address of the Pi (next to inet). Then use an SSH program (such as [PuTTY](https://www.putty.org/)) to connect. The default Raspberry Pi user name is "pi" and the password is "raspberry". Note: to change the default password type `sudo passwd pi` in the terminal and follow the prompts.