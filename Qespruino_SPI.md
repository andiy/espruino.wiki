> SPI performance improvement using DMA  
> Tested on EspruinoWIFI only

Using DMA improves SPI performance in two ways:
	
1. Eliminates inter-byte gaps caused by software reload of SPI TX register as described [here](
  https://javakys.wordpress.com/2014/09/04/how-to-implement-full-duplex-spi-communication-using-spi-dma-mode-on-stm32f2xx-or-stm32f4xx/)
    * Native SPI: max. 635 kByte/sec (e.g. 5 MBaud)
    * QSPI: max. 1562 kByte/sec (e.g. 12.5 MBaud, which is the hardware limit from the CPU's clock system)
	
2. Transmission commands return immediately after transmission has **started**  
  This allows your application to prepare the next data (or do something else) *in parallel* to transmission.
			
## why not write"Async"?

The chosen procedure is still synchronous, but none-blocking. This is closer to hardware behaviour and allows a more practicable coding avaoiding the async's hell of callbacks as well as the demand for unpredictable buffer queues.

## why wrapper class instead of overriding original SPI class?

- override of native prototypes is possible, but there is *no* option for an inherited call to *super* (see [here](http://forum.espruino.com/conversations/289032/))
- override+inherit is at least necessary for the .setup() method to fetch current baudrate
		
# SAMPLES
## Basic
```javascript
const QSPI= require('Qespruino_spi');
const QSPI1= new QSPI(SPI1);	// SPI1,SPI2,SPI3
QSPI1.setup(...);		// similar to SPI1.setup(...)

// allocate some *flat* transmission buffer
let buf1= E.newUint8Array(byte_cnt);  	// new Uint8Array( E.toArrayBuffer( E.toString({data:0,count:10000})));		

// send something w/o blocking	
buf1[..]=...;
QSPI1.writeInterlaced(buf1);

// we need a 2nd buffer to prepare the next transmission in parallel to transmitting the first one
let buf2= E.newUint8Array(byte_cnt);

// any followup-transmission waits automatically (synchronous) until the previous one finished its job
buf2[..]=...;				
QSPI1.writeInterlaced(buf2);

// now buf2 is on its way to the peripheral.. and buf1 is granted to be available again for new data
buf1[..]=...;
QSPI1.writeInterlaced(buf1);

// ..we go on and on and on... with toggling buffers 
buf2[..]=...;				
QSPI1.writeInterlaced(buf2);
```
## Dealing with CS (select SPI slave) pins 

At the end of a transmission we may need to toggle a CS pin.

We can do this either synchronous..
```javascript
QSPI1.awaitInterlaced()
CS_pin.write( UNSELECT_SLAVE);
```
..or async using a callback.
```javascript
QSPI1.awaitInterlaced(function(){
  CS_pin.write( UNSELECT_SLAVE);
})							
```

## Mixing interlaced with native SPI

```javascript
// just do a synchronous wait for the end of the recent interlaced transmission
QSPI1.awaitInterlaced();
// and now use any transmission method of the native SPI 
// note: **do never use the native .setup method**
SPI1.write(...);
SPI1.write4bit(...);
SPI1.write8bit(...);
SPI1.send(...);
```


# REFERENCE
## QSPI = require('Qespruino_spi');
## QSPIx= new QSPI( SPIx)
 qspi.create module qspi, QSPI constructor
## QSPI.waitInterlaced
## QSPI.writeInterlaced
## QSPI.writeInterlaced$

