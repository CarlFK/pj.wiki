# Pi JTAG hat

* JTAG host is a pi Pico.
* The pin 1 5v line on the Pico will also power the Pi via pins 2,4. or can be disables and powered from a header.
* The pi can be reset using its RUN pin which is hooked to the pico 
* the pico's tx/rx is hooked to the Pi's tx/rx.
* the pico's RUN has a button.

* [kicanvas.org](https://kicanvas.org/?repo=https%3A%2F%2Fgithub.com%2FCarlFK%2Fpj%2Fblob%2Fmain%2Fproject%2Fpj.kicad_pro)

* JTAG control code https://github.com/cleverca22/wifi-jtag - "the name, is because i originally planned to make the jtag available over wifi with a pico-w" 

* https://www.raspberrypi.com/documentation/computers/config_txt.html#enable_jtag_gpio