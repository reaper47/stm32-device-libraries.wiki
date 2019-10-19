This library is used to sample DHT11/DHT22 sensors easily. It takes care of detecting whether a DHT11 or DHT22 is used. It does so by checking the resulting data buffers. If the decimal parts of both the humidity and the temperature are 0, then it's a DHT11.

The following steps are required to use the library:
1. Adjust the `DHT_GPIO_Port` define to the port you plugged the data pin in
1. Adjust the `DHT_Pin` define to the pin number you plugged the data pin in
1. Call `DHT_Sample()` whenever you want to take a sample
1. Wait at least 1s before taking the next sample

## Structures

### SampleDHT

This structure is what is returned after sampling. 

```c
typedef struct {
	uint8_t station_id;
	float humidity;
	float temperature_celsius;
	float temperature_fahrenheit;
	float heat_index_celsius;
	float heat_index_fahrenheit;
} SampleDHT;
```

The `station_id` field represents the station where the sensor is. 
For example, your room might be station #1, your basement station #2, your backyard 
station #3, etc.

The remaining fields are self-explanatory. The heat index is calculated using the [Heat Index Equation](https://www.wpc.ncep.noaa.gov/html/heatindex_equation.shtml).

## Functions

### SampleDHT DHT_sample()

Take a sample.

*Returns*
  * The results in a SampleDHT structure

### void DHT_ToPost(char *buffer, SampleDHT sample, char *endpoint, char *host)

Sends the message to clients connected to the desired URL.

*Parameters*
  * `buffer`: the buffer to store the HTTP POST header
  * `sample`: the sample returned from DHT_sample()
  * `endpoint`: the post endpoint
  * `host`: the host's address, i.e. "192.168.0.170:8090"