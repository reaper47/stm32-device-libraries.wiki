## Weather

A collection of functions used to manipulate weather data.

### Structures

#### Temperature_t

This structure is used to store temperature measurements.

```c
typedef struct {
	float fahrenheit;
	float celsius;
} Temperature_t;
```

Its fields are self-explanatory.

### User Functions

#### float calculate_heat_index_fahrenheit(float T, float RH)

Calculate the heat index using [the Heat Index Equation](https://www.wpc.ncep.noaa.gov/html/heatindex_equation.shtml).

*Parameters*
  * `T`: the temperature in Fahrenheit
  * `RH`: the relative humidity

*Returns*
  * a float: the heat index in Fahrenheit

#### float to_fahrenheit(float T)

Convert a temperature in Celsius to Fahrenheit

*Parameters*
  * `T`: the temperature in Celsius

*Returns*
  * a float: the temperature in Fahrenheit

#### float to_celsius(float T)

Convert a temperature in Fahrenheit to Celsius

*Parameters*
  * `T`: the temperature in Fahrenheit

*Returns*
  * a float: the temperature in Celsius