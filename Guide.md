## Intro

Power cord goes “flat side” to the “front” of the robot. (This is now marked with tape and marker. Line up the arrows.) Rocker switch above the power cord receptacle. The robot should now log into the Genspace wifi. It knows the password.

From a Linux terminal (probably similar on a Mac.) Type these commands to see who is on the network. You’ll have to put in your password to run the command which starts with “sudo”.

`sudo nmap -sP {ip}`

or this fancier command, puts an extra blank line between records:

`sudo nmap -sP {ip} | sed 's,Nmap,\n&,g'`

This will list all devices on the network which are identifying themselves via avahi (also called zeroconf) (also called bonjour.)

`avahi-browse -a`

Grab the Opentrons application from https://opentrons.com/ot-app. For Linux, download the “.appimage” file and set it to executable with the following command. Substitute the filename, obvs!

`chmod +x filename.appimage`

Run the Opentrons application. In the Opentrons application, select the robot. Optionally calibrate.

## Get Camera Image

Acquiring an image from the onboard camera: https://support.opentrons.com/en/articles/2831465-using-the-ot-2-s-camera

## Running the Opentrons Jupyter Notebook

Find the raspberry pi on your network:

`sudo nmap -sP {ip} | awk '/^Nmap/{ip=$NF}/B8:27:EB/{print ip}'`

Let’s say you’ve found the address 192.168.0.130

… or, find all computers on the network and figure out which one is the Opentrons “manually”

`sudo nmap -sP 192.168.1.0/24`

Also, you can portscan whichever ip address you’ve found

`sudo nmap -p- 192.168.1.130`

The opentrons robot will have port 48888 open. Connect to it with a browser: https://192.168.1.130:48888

Make a new notebook and paste in the example from https://docs.opentrons.com/#opentrons-api. 

Make sure to edit that, adding “import robot” and “robot.connect()”, as described in: https://support.opentrons.com/en/articles/1795367-running-the-robot-using-jupyter-notebook

Alter for what you’re actually putting inside the robot. For example, I looked up the Corning 24-well labware, in this reference here: https://labware.opentrons.com/

## Building an Opentrons Labware

Try using this https://github.com/Opentrons/opentrons/tree/edge/labware-designer, by following the readme in this directory. (Hint: It requires you to clone the “opentrons” repo and following this to get a dev environment running. https://github.com/Opentrons/opentrons/blob/edge/CONTRIBUTING.md#development-setup)

Or do it manually: https://support.opentrons.com/en/articles/3136504-creating-custom-labware-definitions

labware.load() and labware.create() are discussed here https://docs.opentrons.com/labware.html

## Building an Opentrons Module

To read: https://support.opentrons.com/en/articles/2715311-integrating-the-ot-2-with-other-lab-equipment

Follow the “LED_Control” example in https://github.com/tinkersprojects/G-Code-Arduino-Library, on an Arduino with USB → Serial interface. Example (Adafruit Metro Mini)

Emulate a MagDeck in some way. The MagDeck firmware is at https://github.com/Opentrons/opentrons-modules
Implement one of the MagDeck’s gcodes on the Arduino. Say, make gcode 0 blink the LED on the Arduino, and return the requisite “ok ok”. We may have to make the Arduino report the model and serial numbers.

If all else fails, try to replicate the MagDeck in toto, i.e., get a SAMD Arduino and build the opentrons-modules repo according to their instructions. This would be the kitchen-sink approach.

Other gcode projects as example:

https://github.com/james-martinez/grbl-cnc-arduino-nano-board

https://github.com/gnea/grbl

##Creating A Protocol

Find the simplest protocol, and use it with 24-well plate as labware. Try to use it with a custom labware.

## Monitoring what’s going on in the Raspi in the robot. 

Namely, why does the pipette crash into the trash bin when it’s trying to do pipette calibration. 

Note: You’ll be using the following commands:

The network scanner “nmap”. Here’s a cheat sheet. 

The command “ip address”. Type “ip address help” to get help with that specific sub-command of “ip”.

Find out your own ip address: ip address

Most likely 192.168.x.y. Let’s assume  “192.168.1.101” is your ip address. That implies the IP address of *your network itself* is 192.168.1.0. Now, scan the hell out of said network to find everyone on it, including the Raspberry Pi in the robot.

`sudo nmap -sP 192.168.1.0/24`

Find the Raspberry Pi. It may very well be the Opentrons robot. Let’s say you found it at 192.168.1.132. Now, portscan the robot itself:

`nmap -sV --version-intensity 4  192.168.1.132`

Most likely, the robot is running the ssh daemon called Dropbear. Connect to it using your command-line ssh client https://support.opentrons.com/en/articles/3203681-enabling-ssh-access-to-your-ot2

`curl -X POST 192.168.1.130:31950/server/ssh_keys\
	-H "Content-Type: application/json"\
	-d "{\"key\":\"ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC3qpwZBdHwKcUjR6NQHOmN0Vxv0lqIdoJlhoOZZkVjyq0O+gGt0oQQrV6nPox9dsiUuhGv9/D/QlNDuiMc9eGoodyK+3JiJY5ESl4NTxVaU1bfFetqNYAELyYrXUmFDZDhsp48z2xDkX1/6djyoaDzG4+O8/fmRatuqkv6CFE+aExg6qfluLCV0RMh70jVJQWqYc0/Dld4kd0+7xutxfcea4mTWfoHe5tPs1Y3A7ZST/cn1yJoV7+LXI8LgJ2FBrxuryXUhL/PU1eDnCkfDxFmzQ/7orAR9BjOJOXqkwzd4tz1xCxi0jG0cxV39FVEcqB1h0lZjtgj4pn9xfjpOyV7 origin@assmodeus\"}"`

You’re logged into the Opentrons robot’s RaspberryPi. Some info:

It runs ResinOS. (Opentrons has access to it, presumably with a ResinOS account, vpn thing.)

Inside that, it runs a Docker container based on Alpine.

Inside that, it runs a python API listening for commands from the client.

Also in the container, there’s a running Jupyter notebook. And Nginx.

I’m not sure if you are logged into the Alpine Docker container (signs point to yes. “alpine-release” file in /etc).

The ResinOS sees a /data directory. This is mounted inside the docker container. This is the only directory which is seen by the docker process. I’m not sure why we can’t run a “docker” command or see any docker-related stuff in the output of the “ps” command. 

The /data/logs directory contains api.log (what the UI says to the API server running on the RasPi) and the serial.log (what the server on the RasPi says to the Smoothie Board.) Appendix 4 shows 

The /data/system directory contains other stuff. Probably important. 

## Creating The Build System 

According to the github repo instructions: https://github.com/Opentrons/opentrons/blob/edge/CONTRIBUTING.md#development-setup

Steps:

Install an Ubuntu system, mine is a Virtualbox virtual machine: Xubuntu guest in a Xubuntu host.

pyenv: 

`sudo apt-get install -y make build-essential libssl-dev zlib1g-dev libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl git`

`curl https://pyenv.run | bash`

`pyenv install 3.6.4`

`nvm: curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.34.0/install.sh | bash`

`node: nvm install lts/carbon`

`yarn: curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -`

`echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list`

`sudo apt-get update && sudo apt-get install --no-install-recommends yarn`

errors when installing commitizen

Note: You can check the api.log and serial.log look like when the desktop app issues commands













