# SPI PERFORMANCE IMPROVEMENT (DMA) 

> Tested on EspruinoWIFI only

## ABSTRACT
using DMA improves SPI performance in two ways:
	
1. eliminates inter-byte gaps caused by software reload of SPI TX register as described in
  https://javakys.wordpress.com/2014/09/04/how-to-implement-full-duplex-spi-communication-using-spi-dma-mode-on-stm32f2xx-or-stm32f4xx/
  * native SPI: max. 635 kByte/sec (e.g. 5 MBaud)
  * QSPI: max. 1562 kByte/sec (e.g. 12.5 MBaud, which is the hardware limit from the CPU's clock system)
	
1. QSPI.writeInterlaced() returns as immediately after transmission has *started*
  this allows your application to prepare the next data (or do something else) *in parallel* to transmission.
  the next call to QSPI.writeInterlaced() waits for any pending transmission to finish (e.g. synchronous), and then starts the next tx.
	
  if you need to know when transmission ends - e.g. to toggle a CS pin - use QSPI.awaitInterlaced()
				
### why not write"Async"?
The chosen procedure is is some kind of pseudo-async. This allows a more practicable coding avaoiding the async's hell of callbacks.

### why wrapper class instead of overrideing original SPI class?
- override of native prototypes is possible, but there is option for an inherited call to super (see http://forum.espruino.com/conversations/289032/)
- override+inherit is at least necessary for QSPI.setup to fetch current baudrate
		
## SAMPLES
### Basic
```javascript
const QSPI= require('Qespruino_spi');
const qspi1= new QSPI(SPI1);	// SPI1,SPI2,SPI3
qspi1.setup(...);		// similar to SPI1.setup(...)

// allocate some *flat* transmission buffer
let buf1= E.newUint8Array(byte_cnt);  	// new Uint8Array( E.toArrayBuffer( E.toString({data:0,count:10000})));		

// send something w/o blocking	
buf1[..]=...;
qspi1.writeInterlaced(buf1);

// we need a 2nd buffer to prepare the next transmission in parallel to transmitting the first one
let buf2= E.newUint8Array(byte_cnt);

// any followup-transmission waits automatically (synchronous) until the previous one finished its job
buf2[..]=...;				
qspi1.writeInterlaced(buf2);

// now buf2 is on its way to the peripheral.. and buf1 is granted to be available again for new data
buf1[..]=...;
qspi1.writeInterlaced(buf1);

// ..we go on and on and on... with toggling buffers 
buf2[..]=...;				
qspi1.writeInterlaced(buf2);
```
### Dealing with CS (select SPI slave) pins 
At the end of a transmission we may need to toggle a CS pin.
We can do this either synchronous..
```javascript
qspi1.awaitInterlaced()
CS_pin.write( UNSELECT_SLAVE);
```
..or async using a callback.
```javascript
qspi1.awaitInterlaced(function(){
  CS_pin.write( UNSELECT_SLAVE);
})							
```
### Mixing interlaced with native SPI
```javascript
// just do a synchronous wait for the end of the recent interlaced transmission
qspi1.awaitInterlaced();
// and now use any transmission method of the native SPI 
// note: **do never use the native .setup method**
SPI1.write(...);
SPI1.write4bit(...);
SPI1.write8bit(...);
SPI1.send(...);
```


## REFERENCE
### qspi.create module qspi, QSPI constructor
### QSPI.waitInterlaced
### QSPI.writeInterlaced
### QSPI.writeInterlaced$

