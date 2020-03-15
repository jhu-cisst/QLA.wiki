There are two applications of active analog filters on the QLA:
1. Analog sensor (potentiometer) feedback
1. Motor current feedback

In the original QLA design, these filters both had 60 Hz cutoff frequencies. In QLA Rev 1.4b, the potentiometer filter cutoff frequency was changed to 5 kHz, with the intent to do additional (digital) filtering on the FPGA. The potentiometer filter is a Butterworth Filter (maximizes flatness) and the motor current filter is a Bessel Filter (minimizes phase non-linearity).
The filters were designed based on the Application Note, _Designing Active High Speed Filters_, originally published by National Semiconductor as OA-26 (Sept. 1997) and now available from Texas Instruments as [SNOA387C](http://www.ti.com/lit/an/snoa387c/snoa387c.pdf) (May 2013).

In addition to the cutoff frequency, the other design parameters are the gain (K) and the quality (Q). Both filters are unity gain (K=1). For a 2nd order Butterworth Filter, Q = 0.701, and for a 2nd order Bessel Filter, Q = 0.577.

The filter design uses the "Non Equal C Sallen-Key Filter Methodology" presented in Appendix B of the reference Application Note, which is presented in Figure 8 (from the Application Note).
![Sallen-Key Filter](assets/Sallen-Key-Filter.png)  

## Potentiometer Filter Design

For a Butterworth filter, Q = 0.707, or sqrt(2)/2. The design intent is to set n = sqrt(2) so that (n/Q)^2 = 4.
With these values, and gain K=1, we get m=1 (see formula in Application Note).

All QLA versions use capacitor value C = 0.047 uF. With n = sqrt(2), n^2\*C = 2C, which is 0.094 uF (we are using 0.1 uF).

Since m=1, the resistor values are equal and are used to set the filter cutoff frequency. For a cutoff frequency of Fc, the value of R is given by R = 1/(2π\*Fc\*m\*n\*C) = 2.39446\*10^6/Fc. Note that this is an approximation, since the caps are not exactly the correct values. It may be a little more accurate to use an average value for C:  C_avg = (0.047 + 0.1/2)/2 = 0.0485 uF. In this case, R = 2.3204\*10^6/Fc.

### Potentiometer Filter, 60 Hz cutoff frequency

This design is used prior to QLA Rev 1.4b.

![Potentiometer Filter, 60 Hz](assets/QLA-Pot-Filter-60Hz.png)

R = 2.3204*10^6/60 = 38.7K (Design uses 39.2K)

### Potentiometer Filter, 5 kHz cutoff frequency

This design is used in QLA Rev 1.4b+.

![Potentiometer Filter, 5kHz](assets/QLA-Pot-Filter-5kHz.png)

R = 2.3204*10^6/5000 = 464 Ohm (Design uses 464 Ohm).

## Motor Current Filter Design

For a Bessel Filter, Q = 0.577 (perhaps sqrt(3)/3) and the cutoff frequency must be multiplied by 1.274.
The design intent is to set n = sqrt(4/3) so that (n/Q)^2 = 4.
With these values, and gain K=1, we get m=1 (see formula in Application Note).

All QLA versions use capacitor value C = 0.068 uF. With n = sqrt(4/3), n^2\*C = (4/3)C, which is 0.091 uF (we are using 0.1 uF).

Since m=1, the resistor values are equal and are used to set the filter cutoff frequency. For a cutoff frequency of Fc, the value of R is given by R = 1/(2π\*1.274\*Fc\*m\*n\*C) = 1.591\*10^6/Fc. Note that this is an approximation, since the caps are not exactly the correct values. It may be a little more accurate to use an average value for C:  C_avg = (0.068 + 0.1\*3/4)/2 = 0.0715 uF. In this case, R = 1.51313\*10^6/Fc.

### Motor Current Filter, 60 Hz cutoff frequency

This design is used for all versions of QLA.

![Motor Current Filter, 60 Hz](assets/QLA-Motor-Current-Filter-60Hz.png)

R = 1.591\*10^6/60 = 26.5K (Design uses 26.7K)

R = 1.51313\*10^6/60 = 25.2K (Design uses 26.7K)

### Motor Current Filter, higher cutoff frequency

This design is currently being tested.

For 5 kHz:

R = 1.591\*10^6/5000 = 318 Ohm (Can use 316 Ohm)

R = 1.51313\*10^6/5000 = 303 Ohm (Can use 300, 301 or 309 Ohm)

For 30 kHz:

R = 1.591\*10^6/30000 = 53 Ohm

R = 1.51313\*10^6/30000 = 50 Ohm

For 60 kHz, divide above values by 2.
