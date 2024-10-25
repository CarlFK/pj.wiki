
# JTAG 

| name  | pi gpio | pi pin | pico pin | pico gpio |
| ---  | --- | --- | --- | --- |
| RST | | | | |
| TCK | 25 | 22 | 11 | 8 |
| RTCK | 23 | 16 | 15 | 11 |
| TRST | 22 | 15 | 14 | 10 |
| TDO | 24 | 18 | 12 | 9 |
| TDI | 26 | 37 | 4 | 2 |
| TMS | 27 | 13 | 16 | 12 |


# Power  
Pico pin 40 5v line will power the Pi pins 2,4. It can be disables and powered from a header.


| name  | Pico | Pi |  
| ---  | --- | --- |  
| +5v | 40 | 2,4 |


 # Reset
The pi can be reset using its RUN pin which is hooked to the pico pin 26 - GPIO 20.
There is also a button and header.


| name  | Pi |  
| ---  | --- |  
| Zero | 1 |  
| 2B | 1 |  
| 3A+ | 2 |  
| 3B+ | 2 |  
| 4 | 3 |  

The pico's pin 30 RUN has a button and a header.  There is no provision to remotely reset the pico.

# UART
Pico tx/rx to Pi rx/tx.

| | Pi | Pico | |
| ---| --- | --- | --- |
| TX | 8 | 2 | RX |
| RX | 10 | 1 | TX |


# Beacon 
| LED | pico pin | pico gpio |
| ---| --- | --- |
| LED 1 | 29 | 22 | 


# gpio bus 


| name  | pi gpio | pi pin | pico pin | pico gpio |
| ---  | --- | --- | --- | --- |
| b1 | 9 | 21 | 10 | 7 |
| b2 | 11 | 23 | 9 | 6 |
| b3 | 0 | 27 | 7 | 5 |
| b4 | 5 | 29 | 6 | 4 | 
| b5 | 6 | 31 | 5 | 3 |

