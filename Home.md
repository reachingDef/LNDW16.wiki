# Compiling the esp-open-sdk

GCC 6 is by default not able to compile the crosstool-ng chain (gcc 4.8 in particular). It complains about the redeclaration of an inline statement. Therefore we have two options:
1. Downgrade to GCC 5 
2. Manual patching

For option two do the following: Clone the SDK and run make. After all packages have been downloaded you can kill the process. Then find the header file "cfns.h" and remove the ifdef inline statements directly before the declaration of the "const char* libc_name_p" function.

# Printing data

We need initialize the baud rate so call "uart_div_modify( 0, UART_CLK_FREQ / ( 115200 ) );" in the init function.
# Links:

- https://github.com/pfalcon/esp-open-sdk

- https://github.com/esp8266/esp8266-wiki/wiki/Toolchain

- https://www.mikrocontroller.net/articles/ESP8266

- http://nodemcu.com/index_en.html

- https://github.com/nodemcu/nodemcu-firmware

- http://neilkolban.com/tech/esp8266/