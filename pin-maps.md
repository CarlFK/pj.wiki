Pin maps

### JTAG host is a pi Pico.

| name  | pi gpio | pi pin | pico pin | pico gpio |
| ---  | --- | --- | --- | --- |
| RST | | | | |
| TCK | 25 | 22 | 11 | 8 |
| RTCK | 23 | 16 | 15 | 11 |
| TRST | 22 | 15 | 14 | 10 |
| TDO | 24 | 18 | 12 | 9 |
| TDI | 26 | 37 | 4 | 2 |
| TMS | 27 | 13 | 16 | 12 |


### The pin 1 5v line on the Pico will also power the Pi via pins 2,4. or can be disables and powered from a header.

| name  | Pi | Pico |  
| ---  | --- | --- |  
| +5v | 2,4 | 40 |


### The pi can be reset using its RUN pin which is hooked to the pico pin 26 - GPIO 20

| name  | Pi |  
| ---  | --- |  
| Zero | 1 |  
| 2B | 1 |  
| 3A+ | 2 |  
| 3B+ | 2 |  
| 4 | 3 |  

### the pico's tx/rx is hooked to the Pi's tx/rx.

| | Pi | Pico | |
| ---| --- | --- | --- |
| TX | 8 | 2 | RX |
| RX | 10 | 1 | TX |

the pico's pin 30 RUN has a button.  and a header.
