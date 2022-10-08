# ABSRACT
Flash ADC is the fastest among all the other ADCs. It is also known as a parallel ADC. It comprises high-speed 2^N-1 comparators, 2^N resistive 
voltage divider circuits along with a 2^N-1:N priority encoder. It’s suitable for high speed and low resolution application due to its parallel architecture.
### Advantages
* It is the fastest ADC and is utilized in high bandwidth applications.
### Disadvantages
* These ADC are more power-consuming as compared to ADCs implemented with different techniques.
* It is a limited resolution of up to 8-bits.
* Increase bits lead to a large  die area. With an 8-bit resolution, it needs a die area big enough to accommodate 255 comparators (2^N-1).
* The resistors and comparators should be matched to provide an accurate reference voltage to the comparators by the voltage divider network.
###  Applications
* Satellite communication
* Radar processing
* Oscilloscopes

## REFERENCE CIRCUIT AND CIRCUIT DETAILS
![flash_adc_cd](https://user-images.githubusercontent.com/84078024/194376173-90036ab8-751f-4e39-83b6-8915f3b9f533.jpeg)

ADC mainly comprises of:-

1. Resistor Voltage Divider Circuit:
The resistive voltage divider as the name suggests is a simple circuit network of resistors connected in series with an input voltage to scale down its voltage. It happens because of the distribution of input voltage among all the resistors. This circuit is used to produce reference voltage or to step down the magnitude of a high voltage. If two resistors are connected in series then
                  Vout = R2 x Vin / R1+R2.

2. The comparator is a basic operational amplifier that is used to either compare two analog voltages or an input voltage to a reference voltage. It then outputs a binary signal. The comparators are mostly a part of devices that need the digitization of their input voltage.

The working of a comparator is quite simple. The input voltage is connected to the positive terminal while the other voltage and the reference voltage is connected to the negative terminal of the comparator.
   > If V+ > V- then Vout will be 1 and Vout will be 0 if V+ < V-

3. The priority encoder does not produce ambiguous results even if two or more inputs are in a high state simultaneously. Instead, it delivers the binary code on the highest input priority basis. The priority mechanism can either be ascending or descending.

### TRANSFER CHARACTERISTICS
![3bit_flashadc_transchar](https://user-images.githubusercontent.com/84078024/194700056-93a6831c-7467-4248-8196-2a3d089d108f.jpeg)
