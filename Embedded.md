# ADC
* Few things we need to keep in mind-
* Sampling time
* Resolution of the conversion - Bit conversion bit selection
* Scan mode
* EOC selection
* ADC conversion on/off
* If more than one ADC channels are selected then we need to configure channel data read sequence in ADC_SQR<x>

# UART
* Offers full duplex data exchange with external equipment compliant to NRZ asynchronous serial data protocol. Developed by Intel
* Supports also LIN, SIR(smart card protocol and infra red data association) and modem applications(CTS/RTS).
* Allows multiprocessor communication
* No clock is needed but 1 Rx, 1 Tx and 1 Gnd is needed
* fully duplex and asynchronous 
* programmable data word length(8 or 9 bits)
* Parity control support and interrupt control
## Registers
#### USART_SR(status register) 
* Contains TXE(Tx buffer empty) and RXNE(Rx not empty) to handle data transmission or receiving
#### USART_DR
* Composition of-
1. TDR(transmit data register)
2. RDR(Receiver data register)

#### USART_BRR
* configure clock speed

#### USART_GTPR
#### USART_CR1
* Control the data buffer

#### USART_CR2
#### USART_CR3

# I2C
* Two lines are needed for communication. One for clock and one for data(half duplex)-
1. SDA - Data line 
2. SCL - clock line
* invented by Philips
* Master, slave concept. Master should know the address to communicate with slave
* Address may be 7 bit or 10 bit
* SDA and SCL should be connected to **pull ** operation. without it no communication will happen between master and slave
* Master only generate the clock
* multi master setup is possible. if 2 master communicate with same slave then data inconsistency problem may occur(because bus is common) so its programmers responsibility to handle it
* Master always generate start and stop condition towards slaves.
* On startup, every slave is in alert mode. Its programmer responsibility to connect with specific slave. With one master slave connectivity will be 1 by one.
## communication
* In UART, start is always 1 bit low and stop is 1 bit high(with or without parity)
* In i2c, start condition is - 
```

       1___|___        |
SDA        |    \      |
       0   |     \_____|_
           |           |
       1___|___________|___
SCL        |   Start   |
       0
```
* In i2c, stop condition is - 
```

       1   |      _____|
SDA        |     /     |
       0___|____/      |_
           |           |
       1___|___________|___
SCL        |   Stop    |
       0
```
### Data Validation
* 




