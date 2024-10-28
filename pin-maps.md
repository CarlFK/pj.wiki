
# JTAG 

| name| pi gpio | pi pin | pico pin | pico gpio |
| ---  | --- | --- | --- | --- |
| TRST | 22 | 15 | 15 | 11 |
| RTCK | 23 | 16 | 14 | 10 |
| TDO | 24 | 18 | 12 | 9 |
| TCK | 25 | 22 | 11 | 8 |
| TDI | 26 | 37 | 10 | 7 |
| TMS | 27 | 13 | 9 | 6 |
| RST | | | | |


# Power  
Pico pin 40 5v line will power the Pi pins 2,4. It can be disables and powered from a header.


| name  | Pico | Pi |  
| ---  | --- | --- |  
| +5v | 40 | 2,4 |


 # Reset
The pi can be reset using its RUN pin 
https://www.raspberrypi.com/documentation/computers/raspberry-pi.html

Pi's RUN (in various locations) is hooked to the pico pin 26 - GPIO 20.
There is also a button and header.

Each family of Pi has its pin 30 in a different place.  and the 3A+ used pin 2 of the header.

| name  | Pi |  
| ---  | --- |  
| Zero | 1 |  
| 2B | 1 |  
| 3A+ | 2 |  
| 3B+ | 1 |  
| 4 | 3 |  

The pico's pin 30 RUN has a button and a header.  There is no provision to remotely reset the pico.

# UART
Pico tx/rx to Pi rx/tx.

| name| pi gpio | pi pin | pico pin | pico gpio |
| ---  | --- | --- | --- | --- |
pico TX | BCM15_RXD | 10 | 1 | GPIO0
pico RX | BCM14_TXD | 8 | 2 | GPIO1

# Beacon 

| LED | pico pin | pico gpio |
| ---| --- | --- |
| LED 1 | 29 | 22 | 

# little bus for whatever

| name| pi gpio | pi pin | pico pin | pico gpio |
| ---  | --- | --- | --- | --- |
x1 | BCM4_GPCLK0 | 7 | 16 | GPIO12
x2 | BCM3_SCL | 5 | 17 | GPIO13
