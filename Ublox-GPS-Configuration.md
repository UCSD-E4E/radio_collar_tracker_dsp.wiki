# Install Control Software
1. Install U-center Windows from https://www.u-blox.com/en/product/u-center-windows

# Configure GPS
1. Download the Ublox configuration file from https://raw.githubusercontent.com/UCSD-E4E/radio_collar_tracker_drone/master/scripts/gps_logger/UBX_CFG.txt
2. Plug in the GPS module via USB
3. Allow Windows to install the device
4. Open the U-center Windows software
5. Connect to the GPS using the options in Receiver.  Default should be a COM port and baud 9600.
6. Use Tools -> GNSS Configuration to upload the Ublox configuration file to the GPS.  Select the downloaded configuration file, then click "File > GNSS"