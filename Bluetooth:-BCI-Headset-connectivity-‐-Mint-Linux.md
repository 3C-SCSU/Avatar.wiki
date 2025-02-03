# Prerequisites

- ## Install Java
- Ensure Java is installed by running:
`sudo apt-get install openjdk-java`

- ## Install Java Runtime Environment (JRE)
- Ensure a Java Runtime Environment is installed by running:
`sudo apt-get install default-jre`

# Installing OpenBCI_GUI on Mint Linux

- ## Download the OpenBCI zip
- Download the Linux zip file [here](https://openbci.com/downloads)

- ## Unzip the OpenBCI archive
- Unzip the downloaded file by running:
`unzip path/to/obenbci_linux.zip`

- ## Navigate to the OpenBCI_GUI directory
- Change to the extracted directory:
`cd OpenBCI_GUI`

- ## Run the OpenBCI GUI
- Execute the application:
`./OpenBCI_GUI`

**If you encounter issues during installation, report them [here](https://github.com/3C-SCSU/Avatar/issues/new)**

# Reading Brainwaves with OpenBCI in the Lab

- ## Prepare the Hardware
- Connect the USB dongle to the USB port on the Chromebook.
- Turn on the BCI headset.

- ## Launch the OpenBCI GUI
- Navigate to the OpenBCI_GUI directory:
`cd OpenBCI_GUI`
- Start the application:
`./OpenBCI_GUI`

- ## Set Up Data Stream
- Select Cython as the Data Source
- Choose Serial (from Dongle) as the Transfer Protocol
- Auto-connect or manually connect to the dongle. This will open the Data Stream window

# Troubleshooting

If you encounter a `failed to initialize board` error:

- ## Check Dongle Permissions
- Verify the permissions of the connected dongle: `ls -l /dev/dongle_name`
- If the output is `crw-rw----`, you need to change the permissions

- ## Update Dongle Permissions
- Change the permissions for the dongle: `sudo chmod 666 /dev/dongle_name`

- ## Retry
- Run the application again and start a new session
- NOTE: `**do not run as sudo! Otherwise it will not work.**`

**If the issue persists, report it [here](https://github.com/3C-SCSU/Avatar/issues/new)**