Code that extends the HAL library.

## GPIO

### User Functions

#### void GPIO_SetOutput(GPIO_TypeDef *port, uint16_t pin)

Set the GPIO pin to output.

*Parameters*
  * `port`: the pin's port
  * `pin`: the pin number

#### void GPIO_SetInput(GPIO_TypeDef *port, uint16_t pin)

Set the GPIO pin to input.

*Parameters*
  * `port`: the pin's port
  * `pin`: the pin number

## Time

The use of this module is to measure time precisely. The code comes from Carmine Noviello's [Mastering STM32](https://leanpub.com/mastering-stm32) book.

### User Functions

#### void DWT_Init();

Inialise the Data Watchpoint and Trace unit.

#### void DWT_DelayUs(uint32_t us);

Delay the execution for a given number of microseconds.

*Parameters*
  * `us`: the number of microseconds
