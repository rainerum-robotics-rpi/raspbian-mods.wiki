This article describes the details on how to create a slimline Raspbian image with Desktop environment.

## First Time Setup
1. Grab the [latest Raspbian with Desktop release from the Raspberry Pi Foundation website](https://www.raspberrypi.org/downloads/raspbian/) and extract the IMG file.
2. Download and/or install [a suitable tool to read and write image files](https://thepihut.com/blogs/raspberry-pi-tutorials/17789160-backing-up-and-restoring-your-raspberry-pis-sd-card).
3. Write the extracted image file to an SD card that is larger than the file size of the image. Wait until the process has finished and extract the SD card.
4. Insert the SD card in to a Raspberry Pi and attach a Display, Mouse and Keyboard. Start the Raspberry Pi  and wait until it has finished booting.
5. Open a terminal window and execute one of following commands (choose the master branch the get the latest stable):
    1. `curl https://rainerum-robotics-rpi.github.io/raspbian-mods/rpi-setup.sh | bash`
    2. `curl https://raw.githubusercontent.com/rainerum-robotics-rpi/raspbian-mods/master/rpi-setup.sh | bash`
    3. `curl https://raw.githubusercontent.com/rainerum-robotics-rpi/raspbian-mods/develop/rpi-setup.sh | bash`

## Raspbian Image Preparation
1. Use the *Raspberry Pi Configuration* tool from the start menu to configure the keymapping (for ex. en-uk).
2. Shutdown the Raspberry Pi and put the SD card in to the card reader slot of your computer.
3. Read the SD card image with a [suitable tool](https://thepihut.com/blogs/raspberry-pi-tutorials/17789160-backing-up-and-restoring-your-raspberry-pis-sd-card). Name the file with a memorable name and with .img extension.
4. Start VirtualBox and setup a [Raspberry Pi Desktop machine](https://github.com/rainerum-robotics-rpi/raspbian-mods/releases/latest). Furthermore setup the VM to use [a shared folder](https://www.virtualbox.org/manual/UserManual.html#sharedfolders) to read the copied SD card image. Copy the image file in the selected shared folder.
5. Within the the VM copy the file from the shared folder to the user directory.
6. Start the VM and wait until it has finished loading and execute the command `prepare-rpi-image /path/to/raspberrypi-image-file.img`. After the script has finished it will create a new image file with *-slim* appended to its name.
6. Copy the generated file back to the shared folder and shut down the VM.
7. With the VM shut down compress the slim image with any ZIP tool.