# Reflash BIOS
1. Download latest BIOS (https://downloadcenter.intel.com/download/26948/BIOS-for-Intel-Joule-Compute-Module) to a Windows computer
2. Remove any of the following: Intel Android Device USB driver, Intel DnX driver, and Intel Platform Flash Tool
3. Extract the BIOS package.
4. Run FlashUsbDriver-#.#.#.exe to install required drivers
5. Reboot the windows computer
6. Unplug any cables you may have connected to the development platform to completely power it off.
7. Plug in the Type-C USB cable to a USB port on your host computer.
8. Ensure the 12V power supply is powered and operational - Do not plug in the development platform yet!
9. Hold down the DNX Boot button on the development platform
10. While holding down the DnX button, connect the 12VDC power connector and then release the DnX button. The device will power up and enter DnX mode.
11. Now connect  the USB cable to the Type-C USB port on the development platform.
12. On the host workstation, open Device Manager and verify that the development platform is recognized correctly by finding the Intel DnX Device entry under Universal Serial Bus devices.
13. Next, in Windows Explorer, return to the firmware folder previously downloaded and extracted (uncompressed). Release and debug versions of the update binary should be in the root folder.
14. Copy the relevant .bin file to the DNX folder (only one as having multiple versions in the folder can cause the update process to fail). The flashing batch file (Flash.bat) in the DNX folder will use the binary held in this folder.
15. On the host computer, open a command prompt window by clicking the Start menu button or [Window+R] combo and running the cmd applicaiton.
16. Within the cmd instance, navigate to the DNX directory that was previously downloaded, extracted and where the target BIOS image is located.
17. In the command prompt window, enter the following command. Revise the file name to match the desired BIOS file within the DNX folder.
18. The cmd window will echo information about the BIOS update process. You should see output similar to the following when the script has finished flashing the BIOS:
19. Unplug the USB cable and power supply from the development platform to power it completely off.

See https://software.intel.com/en-us/flashing-the-bios-on-joule for original instructions

# Install Ubuntu Core
1. Download a Ubuntu 16.04 Desktop image here: (http://people.canonical.com/~platform/snappy/tuchuck/desktop-final/tuchuck-xenial-desktop-iso-20170317-0.iso)
2. Install the image onto a USB flash drive.  Instructions here: https://developer.ubuntu.com/core/get-started/installation-medias
3. Boot the system from the USB flash drive
4. The system will automatically execute the first stage of installation, including eMMC storage partitioning and image installation. After installation is complete, a prompt dialog will be shown and you will need to restart the system
5. Boot the system on the eMMC storage and finish the install configuration
6. Follow the instructions and enter appropriate options for language, WiFi, location (timezone), and keyboard layout
7. Pick a hostname, user account and password
8. Wait for the configuration to finish. If you connected to a WiFi network at step 4, it will take several minutes to download and apply additional updates. You can now reboot the system
9. Ubuntu is installed. Use your account and password to log in

See https://developer.ubuntu.com/core/get-started/intel-joule for original instructions

# Install Payload Software
1.	Install the required dependencies
	1.	python
	<!-- 2.	pymavlink
		1.	`pip install pymavlink` -->
	2.	pynmea2
		1.	`pip install pynmea2`
	3.  pyserial
		1.  `sudo apt-get install python-serial`
	4.	libuhd
		1.	`sudo apt-get install libboost-all-dev libusb-1.0-0-dev python-mako`
		2.	`sudo apt-get install doxygen python-docutils cmake build-essential`
		2.	`git clone git://github.com/EttusResearch/uhd.git`
		3.	`cd <uhd_repo>/host`
		4.	`mkdir build`
		5.	`cd build`
		6.	`cmake ../`
		7.	`make -j5`
		8.	`sudo make install`
		9.	`sudo ldconfig`
2.	Install the software
	1.	`cd <radio_collar_tracker_drone>`
	2.  `./autogen.sh`
	3.  `./configure`
	4.	`make -j5`
	5.	`sudo make install`
3.	Configure the USRP for the first time
	1.	`/usr/local/lib/uhd/utils/uhd_images_downloader.py`