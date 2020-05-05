Firmware 2.0 comes currently has the following scripts:
1. Distribution

`Completes the distribution dialog with a scan of the computer barcode and the student ID.`

2. PXI

`Completes the PXI screen with a scan of the computer barcode and the student ID.`

3. PXI with FCPSON

`Completes the PXI screen with a scan of the computer barcode and places the text "FCPSON" into the computer name.`

## Install
1. Plug in the Scanner Pro to a USB port on a computer.

2. [Download](https://github.com/oschwartz10612/Scanner-Pro-MK3/releases) and run Scanner Pro Manager.

3. Ensure that the port is correctly selected.

4. Download the latest firmware from [releases.](https://github.com/oschwartz10612/Scanner-Pro-MK3/releases)

5. Click "Select File" and choose the firmware .hex file.

4. Click "Run".

More information about using Scanner Pro Manager can be found [here](https://github.com/oschwartz10612/Scanner-Pro-MK3/wiki/Scanner-Pro-Manager).

## Execute Command
Interaction with the device is done through UART commands. This is only for the precompiled firmware from [releases.](https://github.com/oschwartz10612/Scanner-Pro-MK3/releases)

1. Plug in the Scanner Pro to a USB port on a computer.

2. Run Scanner Pro Manager

3. Ensure that the port is correctly selected

4. Click "Connect" and ensure that the device connects.

5. Plug a scanner into the Scanner Pro and scan the following barcode to change the device into program mode.
![program](https://raw.githubusercontent.com/oschwartz10612/Scanner-Pro-MK3/master/docs/program.png)

6. Wait for the following output
```
Ready to accept commands!
```

7. Type the command in the input next to "Send" and click "Send"

More information about sending UART commands can be found [here](https://github.com/oschwartz10612/Scanner-Pro-MK3/wiki/Scanner-Pro-Manager).

## Available SET Commands
After installing FCPS firmware it is required that you call both of the below SET commands to enable functionality of the board. 
```
SET school_code <code>
```
Sets the school code for the PXI script. This appends to the front of a scanned barcode.

```
SET script <script code>
```
Sets the current active script. Use `GET installed_scripts` to see available installed script codes.

## Available GET Commands
```
GET school_code
```
Gets the current school code.
```
GET script
```
Gets the current active script.
```
GET installed_scripts
```
Gets the current installed script codes.