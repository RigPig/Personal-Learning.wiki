# Step 1: Install Ubuntu on the Server
- Use Rufus to create a bootable USB drive with Ubuntu
- Boot the server with the USB via BIOS/UEFI
- Follow the standard Ubuntu install
- Update Ubuntu
`sudo apt update && sudo apt upgrade -y`
# Step 2: Install and Configure OSSEC Manager
- At a minimum, the following packages should be installed:
`apt-get install build-essential make zlib1g-dev libpcre2-dev libevent-dev libssl-dev`
- On Ubuntu you will need the build-essential package in order to compile and install OSSEC.
To install the package run the following command.