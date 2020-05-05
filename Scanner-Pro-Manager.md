# Scanner Pro Manager
A desktop application to issue UART commands and upload firmware to Scanner Pro boards.

Download and install from [releases.](https://github.com/oschwartz10612/Scanner-Pro-MK3/releases).

## Connect
Ensure you have a Scanner Pro board connected to your computer. The COM port for the device should show up here:
![](https://raw.githubusercontent.com/oschwartz10612/Scanner-Pro-MK3/master/docs/port.png)
Press "Update" to refresh for new boards.

## Upload Firmware

Once you have a board connected you can upload firmware. Click "Select File" and browse to a binary hex firmware file.
![](https://raw.githubusercontent.com/oschwartz10612/Scanner-Pro-MK3/master/docs/file.png)
Once selected, press "Run". The application will upload the firmware to the board.

## Send UART commands
Some firmware may elect for the user to interact with the board with UART commands such as the FCPS firmware. First connect with the board:
![](https://raw.githubusercontent.com/oschwartz10612/Scanner-Pro-MK3/master/docs/connect1.png)

You should see the following text appear in the console.
![](https://raw.githubusercontent.com/oschwartz10612/Scanner-Pro-MK3/master/docs/connect2.png)

Once connected you may type commands into the input area and send them with either the enter key or by pressing the "Send" button. Responses from the board will show up in the console.
![](https://raw.githubusercontent.com/oschwartz10612/Scanner-Pro-MK3/master/docs/commands.png)




