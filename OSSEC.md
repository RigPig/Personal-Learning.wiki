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
`apt-get install build-essential zlib1g-dev`
- To use the system’s pcre2 libraries, install the libpcre2 development package:
`apt-get install libpcre2-dev`
## Installation of OSSEC HIDS is very simple, the install.sh shell script automating most of it. 
`                        wget -q -O - https://updates.atomicorp.com/installers/atomic | sudo bash

                        # Update apt data
                        sudo apt-get update

                        # Server
                        sudo apt-get install ossec-hids-server

                        # Agent
                        sudo apt-get install ossec-hids-agent`
- Start OSSEC: 
`sudo /var/ossec/bin/ossec-control start`
## Configure OSSEC
- Modify the configuration file:
`sudo nano /var/ossec/etc/ossec.conf`

- Adjust settings, such as:
Enable email notifications.
Add agents' IP addresses.
Configure log monitoring paths.
# Step 3: Install and Configure OSSEC Agents
## Prepare the OSSEC Manager
- On the OSSEC Manager, create a key for each Windows agent:
`sudo /var/ossec/bin/manage_agents`
- Follow the prompts to add the agent IP and copy the created key.
## Download and Install the OSSEC Windows Agent
- Download the latest Windows OSSEC agent from the [download page](https://www.ossec.net/register-for-ossec/) 
- Install the Agent:

Run the installer on the Windows machine.
> During installation:
> Choose the default installation directory.

> Set the agent to connect to the OSSEC Manager by providing the manager's IP address.
## Configure the Windows Agent
- Open OSSEC Agent Manager:

After installation, open the OSSEC Agent Manager from the Start menu.
- Add the Agent Key:

Click on Manage > Add Key.
Paste the agent key generated earlier on the OSSEC Manager.
- Test Connectivity:

Use the Test button in the OSSEC Agent Manager to verify communication with the OSSEC Manager.
- Start the Agent:

Click Start in the OSSEC Agent Manager to start the agent service.
