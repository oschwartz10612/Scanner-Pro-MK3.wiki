# Scanner Library
The library provides easy usage of Scanner Pro board functions.

## Import
```cpp
#include <Scanner.h>
```

## Initialize
```cpp
Scanner Scanner;
```

## Scanner::write(int data)
Writes a single ASCII value to the target device. 

Accepts decimal, or hexadecimal. Refer to http://www.asciitable.com/ for a list of accepted values.

`Returns nothing`

## Scanner::print(String data)
Prints a string of characters to the target device. 

Accepts a String

`Returns nothing`

## Scanner::available()
Poll the buffer to see if there is data to read. 

`Returns boolean; true if buffer contains data; false if buffer is empty`

## Scanner::read_enter()
Read data from the buffer until carriage return or enter is reached. 

`Returns String`

## Scanner::read_tab()
Read data from the buffer until a tab is reached. 

`Returns String`

## Scanner.disable_output() 
Disables keyboard HID output to device. Must be called before initializing the serial interface with Serial.begin();

`Returns nothing`