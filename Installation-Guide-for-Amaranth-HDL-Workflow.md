# Installation Guide for Amaranth HDL Workflow

This guide provides two methods for setting up the tools required for the Amaranth HDL workflow:

1. **Using the OSS CAD Suite** – a comprehensive, pre-packaged set of open-source tools.
2. **Installing Tools Individually from Source** – for greater customization and flexibility.

This guide provides installation instructions for both Linux (Ubuntu 22.04 LTS) and Windows. Linux can be run directly as the primary operating system on a computer or through Windows using `Windows Subsystem for Linux (WSL)` or `VirtualBox`. The guide covers all three approaches. Running a standard Linux distribution or using `VirtualBox` is straightforward and does not require any additional steps. However, using `WSL` involves some extra steps, which are outlined in this guide.

## Method 1: Using the [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build)

The `OSS CAD Suite` is a binary distribution that includes a wide range of open-source tools for digital logic design, such as RTL synthesis, formal hardware verification, place & route, FPGA programming, and testing. It supports multiple hardware description languages (HDLs), including Verilog, Migen, and Amaranth.
Benefits of Using OSS CAD Suite:

* Provides all the necessary tools in one place.
* Ensures you have the latest versions.
* Easy to update or remove specific tools as needed.


## Method 2: Installing all of the tools individually.
This method is more complex and time-consuming, but it offers the advantage of installing only the necessary tools on your PC. Additionally, this approach allows you to install the tools separately from the `OSS CAD Suite` binary distribution, which can be useful if certain tools are not functioning correctly and you want to try a different version.

### Step 1: Create a Designated Folder

Create a folder to store all the tools. This folder will be used for the `OSS CAD Suite` installation and, optionally, for installing tools individually. It is recommended to clone this repository in the designated folder.
### Step 2: Install the `OSS CAD Suite`

1. Download the `OSS CAD Suite`:
   * Visit the [OSS CAD Suite Releases page](https://github.com/YosysHQ/oss-cad-suite-build/releases/tag/2024-09-12).
   * Download the installer:
        * Windows: `oss-cad-suite-windows-x64-<year_month_day>.exe`
        * Linux:   `oss-cad-suite-linux-x64-<year_month_day>.targz`

2. Run the Installer:
   * Windows: Right-click the downloaded file and select "Run as Administrator". Make sure the path does not contain any spaces.
   * Linux  : Extract the downloaded tar.gz file to the designated directory.

3. Set Up the Environment:

   * Windows:
      * From an existing Command Prompt (CMD):
      ```
      <extracted_location>\oss-cad-suite\environment.bat
      ```

      * To create a new Command Prompt with the environment set:
      ```
      <extracted_location>\oss-cad-suite\start.bat
      ```
   * Linux:
     ```
     export PATH="<extracted_location>/oss-cad-suite/bin:$PATH"
     ```
     or
     ```
     source <extracted_location>/oss-cad-suite/environment
     ```
Once the environment is correctly set up, you will see `[OSS CAD-Suite]` before the terminal commands like this for WSL:

![image](https://github.com/user-attachments/assets/4f33182d-971e-448a-8ac5-cd6883fd3530)

Or like this for Windows:


4. Verify the Installation:

Run the following commands in the terminal to check if the environment is functioning correctly:
```
python --version
yosys --version
```
### Step 3: Running a Blinky Example

1. Set the environment using the command as explained above.

2. Navigate to the example directory:
   ```
   cd SDR-HLS/2.HLSImplementation/Examples/Blinky
   ```
3. Run the example using:
   ```
   python3 Blinky.py
   ```
   If you do not see an error message stating that Python couldn't import Amaranth, then Amaranth is installed correctly.

4. To build for a specific board, such as the ULX3S, run:
   ```
   python3 Blinky.py -b -p amaranth_boards.ulx3s.ULX3S_85F_Platform  
   ```
  **Note**: Different boards may require changes to some lines in the Blinky.py file or additional tools.

5. To program the board, add the `-dp` flag:
   ```
   python3 Blinky.py -b -p amaranth_boards.ulx3s.ULX3S_85F_Platform -dp
   ```
6. Use the `-h` flag to see all available options:
   ```
   python3 Blinky.py -h
   ```
### Issues/Added Steps for Programming the Board
_________________________________________________________________________________________________________
#### Zadig Installation and Setting the Drivers for Windows or WSL

If programming doesn't work, you may need to install a driver using Zadig.

1. Download Zadig from this [link](https://zadig.akeo.ie/).
2. Connect your FPGA board directly to the USB port (do not use a USB hub).
3. Open Zadig:
      * Select `Options` in the toolbar and select `List All Devices`.
      * Deselect `Ignore Hubs or Composite Parents`
      * Find your FPGA board in the list of devices.
      * Choose `WinUSB` as the driver (if that does not work, try libusb).
      * Click Replace Driver.
      * Wait for it to finish replacing the driver and exit Zadig

![image](https://github.com/user-attachments/assets/e0494bd8-5123-45a8-9614-de5759f6204d)

The picture above shows how the window should look like, where you replace the driver with WinUSB driver.

#### Programming the board through WSL
To program the board using WSL instead of a Linux OS directly on the computer, additional steps are needed:
1. Install the [usbipd](https://github.com/dorssel/usbipd-win/releases) tool:
   * Go to the latest release page for the `usbipd-win` project.
   * Select the .msi file and run the installer. **NOTE:** Run the installer in Windows.
 
2. After installing `usbipd`, connect your board to the USB port. List all of the USB devices connected to Windows by opening PowerShell in administrator mode and entering the following command:
```
usbipd list
```
You should see output similar to:
```
<busid>  0403:6015  ULX3S FPGA 85K v3.0.8  Not Shared
```
3. Share the device using the `usbipd bind` command:
```
usbipd bind --busid <busid>
```
Verify the device is shared:
```
usbipd list
```
4. Attach the USB device in WSL:
```
usbipd attach --wsl --busid <busid>
```
5. Open WSL and list the attached USB devices:
```
lsusb
```
You should see output like:
```
Bus 00y Device 00x: ID 0403:6015 Future Technology Devices International, Ltd Bridge(I2C/SPI/UART/FIFO)
```
6. Change permissions for the USB device file:
```
sudo chmod 666 /dev/bus/usb/00x
```
Now you can program the board using `openFPGALoader` or another tool that can program that specific board.