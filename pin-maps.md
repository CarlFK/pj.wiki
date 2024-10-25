Pin maps

* JTAG host is a pi Pico.



| name  | pi gpio | pi pin | pico pin | pico gpio |
| ---  | --- | --- | --- | --- |
| RST | | | | |
| TCK | 25 | 22 | 11 | 8 |
| RTCK | 23 | 16 | 15 | 11 |
| TRST | 22 | 15 | 14 | 10 |
| TDO | 24 | 18 | 12 | 9 |
| TDI | 26 | 37 | 4 | 2 |
| TMS | 27 | 13 | 16 | 12 |


RUN header pins
<table>

<tr><th>Pi model</th><th>RUN</th><th>PEN</th><th>Global EN</th></tr>

<tr> <th>Zero</th> <td>1</td> <td>2</td>  </tr>

<tr> <th>2B / 2B+</th> <td>1</td> <td>2</td>  </tr>
<tr> <th>3A+</th> <td>2</td> <td>1</td>  </tr>
<tr> <th>3B+</th> <td>2</td> <td>1</td>  </tr>

<tr> <th>4</th> <td>3</td> <td>2?</td> <td>1</td>  </tr>

<tr> <th></th> <td></td> <td></td>  </tr>

</table>