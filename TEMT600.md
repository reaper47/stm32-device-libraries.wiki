The TEMT600 is an ambient light sensor sensitive to the visible spectrum.

## Structures

### TEMT600_HandleTypeDef

This structure holds everything the user needs to make TEMT600 sensor work.

```c
typedef struct {
	ADC_HandleTypeDef *hadc;
	uint8_t is_conversion_completed;
	uint16_t buffer[TEMT600_N_SAMPLES];
	uint16_t sensor_value;
	float percentage_brightness;
	uint16_t lux;
} TEMT600_HandleTypeDef;
```
The `hadc` field is the ADC handle used to sample the sensor.

The `is_conversion_completed` field is 1 when the DMA completed a conversion cycle, and 0 when it has not.

The `buffer` field is used to store the sensor's readings on DMA conversions. The `TEMT600_N_SAMPLES` is a define found in the header file. Its default is 8.

The `sensor_value`, `percentage_brightness`, and `lux` represent the raw sensor value, the brightness as a percentage deduced by dividing the raw sensor value by the ADC's maximum (4095), and the illuminance and luminous emittance, respectively. 

## Configurations

### DMA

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

### Timer

The following configurations in `MX_TIM2_Init` are set when the sensor is used in DMA mode with a timer.

```c

```



### GPIO



## User Functions

### void TEMT600_Init(TEMT600_HandleTypeDef *htemt, ADC_HandleTypeDef *hadc)



### void TEMT600_Start(TEMT600_HandleTypeDef *htemt)



### void TEMT600_Stop(TEMT600_HandleTypeDef *htemt)



### void TEMT600_Sample(TEMT600_HandleTypeDef *htemt)



### void TEMT600_Sample_DMA(TEMT600_HandleTypeDef *htemt)



### void TEMT600_Init_DMATimer(TEMT600_HandleTypeDef *htemt, ADC_HandleTypeDef *hadc, TIM_HandleTypeDef *htim)



### void TEMT600_Sample_DMATimer(TEMT600_HandleTypeDef *htemt)



### void TEMT600_ToJson_Partial(char *buffer, TEMT600_HandleTypeDef *htemt)

