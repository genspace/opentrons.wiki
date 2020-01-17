## Media

To send a video, (am I wrong about this?), set up an RTSP server on an external device, run ffmpeg on the opentrons and connect to this external device. 

```
cd /var/lib/jupyter/notebooks
ffmpeg -f video4linux2 -s 640x480 -i /dev/video0 -ss 0:0:1 -frames 1 [targetFileName].jpg
ffmpeg -video_size 320x240 -i /dev/video0 -t 00:00:01 [targetFileName].mp4
```

To download that pic or video with wget:

```
wget http://[robot’sIpAddress]:48888/files/[targetFileName].mp4
```

For recording video of a running protocol:

```
/var/lib.jupyter/notebooks/take_a_video_of_running_protocol/signal_handling.py
```

Send a `!kill -10 `cat /var/lib/jupyter/notebooks/signal_handling.pid` command in jupyter notebook to begin recording. Send a `!kill -2 `cat /var/lib/jupyter/notebooks/ffmpeg.pid` command in jupyter notebook to end recording

## Opentrons Jupyter Notebook

Find the raspberry pi on your network:

```
sudo nmap -sP 192.168.1.0/24 | awk '/^Nmap/{ip=$NF}/B8:27:EB/{print ip}'
```

Also, you can portscan whichever ip address you’ve found: `sudo nmap -p- 192.168.1.130`

The opentrons robot will have port 48888 open. Connect to it with a browser: `https://192.168.1.130:48888`

Make a new Python script and paste in the example from [here](https://docs.opentrons.com/#opentrons-api). 

Make sure to edit that, adding “import robot” and “robot.connect()”, as described [here](https://support.opentrons.com/en/articles/1795367-running-the-robot-using-jupyter-notebook).

Alter for what you’re actually putting inside the robot. For example, I looked up the Corning 24-well labware, in this reference [here](https://labware.opentrons.com/).

## Remote Access Via Raspberry Pi And VPN

Set up a Raspberry Pi as a VPN client. 
This link uses PIA (a commercial vpn service as the vpn. 
This uses one RasPi connected to the LAN via WiFi and can be used as the gateway. This is not the solution which creates a second VPN

Roll your own vpn server instead of using PIA as mentioned above.

Set up a Raspberry Pi as a wifi  WiFi access point. 
hostapd
bridge-utils https://www.raspberrypi.org/forums/viewtopic.php?t=100053;
You will probably want to use nmcli, as per this guy’s script
But you’ll want to craft your own nmcli commands as per this link

Alternatively use OpenWRT https://www.makeuseof.com/tag/raspberry-pi-vpn-travel-router/
This seems basic enough: https://openwrt.org/docs/guide-user/network/wifi/bridgedap

This will work for outgoing connections. Add something along 

Find a “Raspberry Pi as VPN WiFi Router” tutorial / script. 

Now trying OpenWRT on the Raspberry Pi

Raspberry Pi as a VPN client, and WiFi bridge. (Latest attempt)
Start with clean Raspbian Buster
Configure config.txt with screen size
boot
Set hostname 
set password 
Reboot
Update
apt -y install network-manager 
apt -y purge openresolv dhcpcd5
Using nmtui connect to Genspace using the WiFi interface (wlan0)
Plug in a USB WiFi dongle
Check that it came up as wlan1
Using nmtui, set up wlan1 as an AP with ssid “gadgetvpn” and password “gadgetvpn123”
Reboot
Test that you can connect to the internet, by connecting a computer to the gadgetvpn ap.

sudo apt -y install openvpn
sudo apt-get install network-manager network-manager-openvpn


download the ovpn file
sudo nmcli connection import type openvpn file theovpnfile.ovpn
# source https://computingforgeeks.com/how-to-use-nmcli-to-connect-to-openvpn-server-on-linux/

turn on tun0 connection from command line
nmcli con show
nmcli con up name_of_the_connection

 
To Do:
Use nmtui (nmcli?, manual?) to set the subnet and ip address range of the gadgetvpn ap.

```
pi@raspberrypi:~ $ curl -X POST 192.168.1.130:31950/camera/picture --output "ot_pic.jpg"
ssh <un>@<ip>
ssh -L 127.0.0.1:48888:192.168.1.130:48888 pi@10.8.0.6
```

How to test that you are connected to the VPN and have access to the other machines
Point your web browser to ipinfo.io. If you are connected to the VPN, the website should report you are in Clifton, NJ. Ping 10.8.0.1, 10.8.0.6. Connect to the Raspberry Pi by running “ssh pi@10.8.0.6”. The password is “gadgetvpn123”. (in progress). If I change the RasPi in the lab, you will need to delete your known_hosts file at “.../USER/.ssh/known_hosts”.

Connect to the Opentrons robot through the VPN (in progress). Point your browser to http://10.8.0.10:48888. This is the robot’s Jupyter notebook. Run "ssh -L 48888:10.42.0.174:48888 pi@10.8.0.6". Point your browser to http://127.0.0.1:48888. 

Solving the “cannot assign requested address” problem.

Hint: force ipv4

source: https://www.electricmonk.nl/log/2014/09/24/ssh-port-forwarding-bind-cannot-assign-requested-address/


How to install xvnc on another machine in the lab

Already having an OpenVPN jump server:
sudo openvpn --config ./client.ovpn 

Already having ssh server enabled on another machine which runs in the lab:
ssh -4 -L 48888:192.168.1.130:48888 -L 31950:192.168.1.130:31950 -L 5901:127.0.0.1:5901 waldo@10.8.0.3

Install Xvnc
source: https://www.server-world.info/en/note?os=Ubuntu_19.04&p=desktop&f=5

vncserver -kill :1
ps -ely | grep vnc

“Opening password file failed.”csource:https://github.com/TigerVNC/tigervnc/issues/457

On the server:
vncserver :1 -geometry 1024x768 -localhost yes -SecurityTypes=none

On the client:
xtigervncviewer 127.0.0.1:1

How to set the gateway and DNS on the Opentrons robot?

Monitoring what’s going on in the Raspi in the robot. 
Namely, why does the pipette crash into the trash bin when it’s trying to do pipette calibration. 

Note: You’ll be using the following commands:
The network scanner “nmap”. Here’s a cheat sheet. 
The command “ip address”. Type “ip address help” to get help with that specific sub-command of “ip”.

Find out your own ip address: `ip address`. Let’s assume  “192.168.1.101” is your ip address. That implies the IP address of *your network itself* is 192.168.1.0. Now, scan the hell out of said network to find everyone on it, including the Raspberry Pi in the robot: `sudo nmap -sP 192.168.1.0/24`

Find the Raspberry Pi. It may very well be the Opentrons robot. Let’s say you found it at 192.168.1.132. Now, portscan the robot itself: `nmap -sV --version-intensity 4  192.168.1.132`

Most likely, the robot is running the ssh daemon called Dropbear. Connect to it using your command-line ssh client: https://support.opentrons.com/en/articles/3203681-enabling-ssh-access-to-your-ot2


You’re logged into the Opentrons robot’s RaspberryPi. It runs ResinOS. (Opentrons has access to it, presumably with a ResinOS account, vpn thing.) Inside that, it runs a Docker container based on Alpine. Inside that, it runs a python API listening for commands from the client. Also in the container, there’s a running Jupyter notebook. And Nginx. I’m not sure if you are logged into the Alpine Docker container (signs point to yes. “alpine-release” file in /etc).

The ResinOS sees a /data directory. This is mounted inside the docker container. This is the only directory which is seen by the docker process. I’m not sure why we can’t run a “docker” command or see any docker-related stuff in the output of the “ps” command. 

In order to access most recent logs, use the journalctf command
(https://github.com/Opentrons/opentrons/blob/4cf1719dcdfc35857366380fff979577d472da3b/CONTRIBUTING.md#buildroot)

The /data/logs directory contains api.log (what the UI says to the API server running on the RasPi) and the serial.log (what the server on the RasPi says to the Smoothie Board.) Appendix 4 shows 

The /data/system directory contains other stuff. Probably important. 

Creating the build system according to the github repo instructions
https://github.com/Opentrons/opentrons/blob/edge/CONTRIBUTING.md#development-setup

Steps:

Install an Ubuntu system, mine is a Virtualbox virtual machine: Xubuntu guest in a Xubuntu host.

pyenv: 
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl git

curl https://pyenv.run | bash

pyenv install 3.6.4

nvm:
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash

node:
nvm install lts/carbon

yarn:
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -

echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

sudo apt-get update && sudo apt-get install --no-install-recommends yarn

errors when installing commitizen

## Appendix 

Raspberry Pi normal initialization: config.txt modification for 800x480 HDMI screen

```
# uncomment if hdmi display is not detected and composite is being output
hdmi_force_hotplug=1

# uncomment to force a specific HDMI mode (this will force VGA)
hdmi_group=2
hdmi_mode=87
hdmi_cvt=800 480 60 6 0 0 0
hdmi_drive=1
max_usb_current=1
```

Test python script which you can paste into a file, save as a .py and drop into the desktop app.

```
# imports
from opentrons import labware, instruments

# metadata
metadata = {
    'protocolName': 'My Protocol',
    'author': 'WTMoose <wtmoose@thingconnect.cc>',
    'description': 'Simple protocol, work, dammit!',
}

# labware
#plate = labware.load('96-flat', '2')

# Try this plate which I found in the labware library. Don’t forget to comment out the above.
plate = labware.load('corning_24_wellplate_3.4ml_flat', '3')

tiprack = labware.load('opentrons-tiprack-300ul', '1')

# pipettes
pipette = instruments.P300_Single(mount='right', tip_racks=[tiprack])

# commands
pipette.transfer(100, plate.wells('A1'), plate.wells('B2')) 
```

Test python script which you can paste into the Jupyter notebook.

```
# imports
from opentrons import robot, labware, instruments

robot.connect()

# metadata
metadata = {
    'protocolName': 'My Protocol',
    'author': 'WTMoose <wtmoose@thingconnect.cc>',
    'description': 'Simple protocol, work, dammit!',
}

# labware
plate = labware.load('96-flat', '2')

# Try this plate which I found in the labware library. Don’t forget to comment out the above.
#plate = labware.load('corning_24_wellplate_3.4ml_flat', '2')

tiprack = labware.load('opentrons-tiprack-300ul', '1')

# pipettes
pipette = instruments.P300_Single(mount='right', tip_racks=[tiprack])

# commands
pipette.transfer(100, plate.wells('A1'), plate.wells('B2')) 
```

Mixing 3 things, and dumping the mix onto a target.

```
# imports
from opentrons import labware, instruments

# metadata
metadata = {
    'protocolName': 'My Protocol',
    'author': 'WTMoose <wtmoose@thingconnect.cc>',
    'description': Oh, Fry! I love the way you mix three things.',
}

# labware


# In the original example
tiprack = labware.load('opentrons-tiprack-300ul', '1')

# Adding a trough-type reservoire from the labware library
trough = labware.load('usascientific_12_reservoir_22ml', '2')

# In the original example
#plate = labware.load('96-flat', '2')

# Try this plate which I found in the labware library. Don’t forget to comment out the above. Changing it to 
plate = labware.load('corning_24_wellplate_3.4ml_flat', '3')


# pipettes
pipette = instruments.P300_Single(mount='right', tip_racks=[tiprack])

# commands

# This squirts the shmoo into the bottom of the well at plate-well A1
pipette.transfer(200, trough.wells('A1'), plate.wells('A1'))



#pipette.transfer(200, trough.wells('A2'), plate.wells('A1'))
#pipette.transfer(200, trough.wells('A3'), plate.wells('A1'))
#pipette.mix(4, 300, plate.wells('A1'))
#pipette.transfer(300, plate.wells('A1'), plate.wells('B1'))
#pipette.transfer(300, plate.wells('A1'), plate.wells('B2'))
```


This is what api.log and serial.log look like when the desktop app issues a “home” command.

```
api.log
2019-07-24 19:16:31,066 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1370] Home before update pos {'A': 218.0, 'Z': 218.0, 'X': 418, 'Y': 350.0}
2019-07-24 19:16:31,099 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1383] Homed position after {'Y': 350.0}
2019-07-24 19:16:34,349 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1370] Home before update pos {'B': 18.0}
2019-07-24 19:16:34,382 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1383] Homed position after {'B': 18.0}
2019-07-24 19:16:37,608 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1370] Home before update pos {'C': 18.0}
2019-07-24 19:16:37,640 opentrons.drivers.smoothie_drivers.driver_3_0 INFO [Line 1383] Homed position after {'C': 18.0}


serial.log
019-07-24 19:16:25,422 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.8 B0.05 C0.05 X0.3 Y0.3 Z0.8 G4P0.005 G28.2AZ\r\n\r\n'
2019-07-24 19:16:27,203 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.8 B0.05 C0.05 X0.3 Y0.3 Z0.8 G4P0.005 G28.2AZ\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:27,206 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:27,211 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:27,214 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:27,252 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:27,255 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:27,260 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:27,262 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 Y50\r\n\r\n'
2019-07-24 19:16:27,269 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 Y50\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:27,271 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:27,276 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:27,279 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.8 Z0.1 G4P0.005 G91 G0Y-28 G0Y10 G90\r\n\r\n'
2019-07-24 19:16:27,320 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.8 Z0.1 G4P0.005 G91 G0Y-28 G0Y10 G90\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:27,322 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:28,138 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:28,140 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 X80\r\n\r\n'
2019-07-24 19:16:28,147 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 X80\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:28,149 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:28,154 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:28,158 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X1.25 Y0.3 Z0.1 G4P0.005 G28.2X\r\n\r\n'
2019-07-24 19:16:29,362 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X1.25 Y0.3 Z0.1 G4P0.005 G28.2X\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,364 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,370 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,372 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 A125 B50 C50 X600 Y400 Z125\r\n\r\n'
2019-07-24 19:16:29,382 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 A125 B50 C50 X600 Y400 Z125\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,384 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,390 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,392 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:29,431 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,433 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,439 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,441 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 Y80\r\n\r\n'
2019-07-24 19:16:29,448 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 Y80\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:29,450 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,455 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,458 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y1.25 Z0.1 G4P0.005 G28.2Y\r\n\r\n'
2019-07-24 19:16:29,784 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y1.25 Z0.1 G4P0.005 G28.2Y\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,787 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,792 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:29,794 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 Y8\r\n\r\n'
2019-07-24 19:16:29,800 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 Y8\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:29,802 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:29,808 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,810 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'G91 G0Y-3 G90\r\n\r\n'
2019-07-24 19:16:29,817 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'G91 G0Y-3 G90\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:29,819 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:30,204 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,206 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'G28.2Y\r\n\r\n'
2019-07-24 19:16:30,562 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'G28.2Y\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,565 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:30,600 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,603 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'G91 G0Y-3 G90\r\n\r\n'
2019-07-24 19:16:30,609 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'G91 G0Y-3 G90\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,611 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:30,995 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:30,998 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M203.1 A125 B50 C50 X600 Y400 Z125\r\n\r\n'
2019-07-24 19:16:31,008 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M203.1 A125 B50 C50 X600 Y400 Z125\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:31,010 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:31,015 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:31,018 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:31,057 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:31,059 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:31,064 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:31,071 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M114.2\r\n\r\n'
2019-07-24 19:16:31,089 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M114.2\r\n\r\nok MCS: X:418.0000 Y:350.0000 Z:218.0000 A:218.0000 B:18.0000 C:18.0000\r\nok
\r\nok\r\n'
2019-07-24 19:16:31,091 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:31,097 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:31,127 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.5 C0.05 X0.3 Y0.3 Z0.1 G4P0.005 G28.2B\r\n\r\n'
2019-07-24 19:16:34,290 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.5 C0.05 X0.3 Y0.3 Z0.1 G4P0.005 G28.2B\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:34,292 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:34,298 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\n\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:34,300 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:34,340 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:34,342 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:34,348 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:34,354 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M114.2\r\n\r\n'
2019-07-24 19:16:34,372 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M114.2\r\n\r\nok MCS: X:418.0000 Y:350.0000 Z:218.0000 A:218.0000 B:18.0000 C:18.0000\r\nok
\r\nok\r\n'
2019-07-24 19:16:34,374 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:34,380 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:34,389 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.5 X0.3 Y0.3 Z0.1 G4P0.005 G28.2C\r\n\r\n'
2019-07-24 19:16:37,550 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.5 X0.3 Y0.3 Z0.1 G4P0.005 G28.2C\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:37,552 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:37,558 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\ro\n\rk\n\r\nok\r\nok\r\n'
2019-07-24 19:16:37,560 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\n'
2019-07-24 19:16:37,599 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.1 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005\r\n\r\nok\r\nok\r\n'
2019-07-24 19:16:37,601 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:37,607 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\no\r\nk\r\nok\r\nok\r\n'
2019-07-24 19:16:37,612 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M114.2\r\n\r\n'
2019-07-24 19:16:37,630 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M114.2\r\n\r\nok MCS: X:418.0000 Y:350.0000 Z:218.0000 A:218.0000 B:18.0000 C:18.0000\r\nok
\r\nok\r\n'
2019-07-24 19:16:37,633 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 19:16:37,638 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\n\no\r\nk\r\nok\r\nok\r\n'
```


This is what api.log and serial.log look like when the desktop app issues a “jog 1mm up” command.

```
api.log
2019-07-24 20:10:00,963 opentrons.deck_calibration.endpoints INFO [Line 608] Dispatching {'command': 'jog', 'axis': 'z', 'direction': 1, 'step': 1, 'token': 'b8d6f67e-ae4e-11e9-95bc-0242aadb
f1da'}

serial.log
2019-07-24 20:10:00,971 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M907 A0.8 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005 G0A32.7\r\n\r\n'
2019-07-24 20:10:01,011 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M907 A0.8 B0.05 C0.05 X0.3 Y0.3 Z0.1 G4P0.005 G0A32.7\r\n\r\nok\r\nok\r\n'
2019-07-24 20:10:01,013 opentrons.drivers.serial_communication DEBUG [Line 67] smoothie: Write -> b'M400\r\n\r\n'
2019-07-24 20:10:01,068 opentrons.drivers.serial_communication DEBUG [Line 70] smoothie: Read <- b'M400\r\n\r\nok\r\nok\r\n'
```