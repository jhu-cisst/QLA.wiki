There are two applications of active analog filters on the QLA:
1. Analog sensor (potentiometer) feedback
1. Motor current feedback

In the original QLA design, these filters both had 60 Hz cutoff frequencies. In QLA Rev 1.4b, the potentiometer filter cutoff frequency was changed to 5 kHz, with the intent to do additional (digital) filtering on the FPGA. The potentiometer filter is a Butterworth Filter (maximizes flatness) and the motor current filter is a Bessel Filter (minimizes phase non-linearity).
The filters were designed based on the Application Note, _Designing Active High Speed Filters_, originally published by National Semiconductor as OA-26 (Sept. 1997) and now available from Texas Instruments as [SNOA387C](http://www.ti.com/lit/an/snoa387c/snoa387c.pdf) (May 2013).

In addition to the cutoff frequency, the other design parameters are the gain (K) and the quality (Q). Both filters are unity gain (K=1). For a 2nd order Butterworth Filter, Q = 0.701, and for a 2nd order Bessel Filter, Q = 0.577.

The filter design uses the "Non Equal C Sallen-Key Filter Methodology" presented in Appendix B of the reference Application Note, which is presented in Figure 8 (from the Application Note).
![Sallen-Key Filter](assets/Sallen-Key-Filter.png)  
