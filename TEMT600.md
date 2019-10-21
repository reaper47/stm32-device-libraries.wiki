The TEMT600 is an ambient light sensor sensitive to the visible spectrum.

## Structures

### TEMT600_HandleTypeDef

This structure holds everything the user needs to make TEMT600 sensor work.

```c
typedef struct {
	float percentage_brightness;
	uint16_t lux;
        uint16_t raw_value;
} TEMT600_HandleTypeDef;
```

The `percentage_brightness` and `lux` represent the brightness as a percentage deduced by dividing the raw sensor value by the ADC's maximum (4095), and the illuminance and luminous emittance, respectively. 

## Configurations

### ADC

The following configurations in `MX_ADC1_Init` are set when the sensor is used in DMA mode with a timer.

```c
hadc1.Init.ClockPrescaler = ADC_CLOCK_SYNC_PCLK_DIV4
hadc1.Init.ContinuousConvMode = DISABLE;
hadc1.Init.DiscontinuousConvMode = DISABLE;
hadc1.Init.ExternalTrigConvEdge = ADC_EXTERNALTRIGCONVEDGE_RISING;
hadc1.Init.ExternalTrigConv = ADC1_2_EXTERNALTRIG_T2_TRGO;
hadc1.Init.NbrOfConversion = TEMT600_N_SAMPLES;
hadc1.Init.DMAContinuousRequests = ENABLE;

sConfig.SamplingTime = ADC_SAMPLETIME_601CYCLES_5;
```

The following configurations in `HAL_ADC_MspInit` are set when the sensor is used in DMA mode with a timer.

```c
hdma_adc1.Instance = DMA1_Channel1;
hdma_adc1.Init.Direction = DMA_PERIPH_TO_MEMORY;
hdma_adc1.Init.PeriphInc = DMA_PINC_DISABLE;
hdma_adc1.Init.MemInc = DMA_MINC_ENABLE;
hdma_adc1.Init.PeriphDataAlignment = DMA_PDATAALIGN_HALFWORD;
hdma_adc1.Init.MemDataAlignment = DMA_MDATAALIGN_HALFWORD;
hdma_adc1.Init.Mode = DMA_CIRCULAR;
hdma_adc1.Init.Priority = DMA_PRIORITY_LOW;
```
## User Functions

### void TEMT600_Init(TEMT600_HandleTypeDef *htemt)

Initializes the TEMT600 handle. 

You can either use this function or do `TEMT600_HandleTypeDef htemt = { 0 };` to initialize it.

*Parameters*
  * `htemt`: the TEMT600 handle

### void TEMT600_CalculateLux(TEMT600_HandleTypeDef *htemt)

Calculates the brightness percentage and lux, and stores the results in the TEMT600 handle.

It is used only with DMA on a timer. The DMA samples the sensor and stores the values in the `buffer` field of the handle. When this function is called, it performs the calculations from the values stored in the buffer.

*Parameters*
  * `htemt`: the TEMT600 handle

### void TEMT600_ToJson_Partial(char *buffer, TEMT600_HandleTypeDef *htemt)

Prepares partial JSON for the TEMT600.

Partial JSON means that the string returned do not contain the enclosed braces For example, "lux:1,bright:2" is partial JSON while "{lux:1,bright:2}" is full JSON.

*Parameters*
  * `buffer`: the JSON's buffer
  * `htemt`: the TEMT600 handle
