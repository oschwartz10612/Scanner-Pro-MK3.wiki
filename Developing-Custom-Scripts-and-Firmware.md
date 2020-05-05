## Set up the Arduino IDE
1. Download and install the [Arduino IDE](https://www.arduino.cc/en/Main/Software).
2. Open preferences
3. Next to "Additional Boards Manager URLs:" paste the following URL: `https://raw.githubusercontent.com/oschwartz10612/Scanner-Pro MK3/master/arduino_board/package_scannerpro_index.json`
4. Click "Okay"
5. Add the board in boards manager. Tools > Board > Boards Manager...
6. Scroll to the bottom to "Scanner Pro MK3"
7. Hover over the entry and click install.

## Write your script
It is recommended to start with the simple example.

## Export your firmware
Sketch > Export compiled Binary
The binary hex file will be placed into your sketch folder.

## Make a pull request!
Once you have written and your firmware, open a pull request. 