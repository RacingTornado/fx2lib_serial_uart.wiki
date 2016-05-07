Welcome to the fx2lib_serial_uart wiki!

## **Currently Working:**


Right now software UART kind of works(please see [Issue ](https://github.com/RacingTornado/fx2lib_serial_uart/issues/2) for more information).

Currently PA0 and PA1 are the pins being used . This can be changed by software. Using minicom this tool can be tested. Open up 2 terminals

`sudo minicom -o -s `

To set up the minicom terminal parameters.
`sudo minicom -o name`

Open up a minicom terminal connected to your UART  to TTL device to see the echo of whatever you write. The interrupt routine is heavily optimized to keep it short. Most processing has to be done in the interrupt because otherwise it seems to miss the start bit .
