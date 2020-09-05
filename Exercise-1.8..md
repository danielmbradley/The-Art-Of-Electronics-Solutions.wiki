A 50μA meter movement has an internal resistance of 5k. What shunt resistance is needed to convert it to a 0-1 A meter? What resistance will convert it to a 0-10 V meter?

***

Using _V = IR_

V = 0.00005 * 5000 = 0.25 V 

Divide the voltage that will be present across the device by the required max current for the shunt resistance:

V/I = R

0.25/1 = **0.25Ω shunt resistance**

***

To be able to measure 10V, simply use _V/I = R_ to calculate the total resistance required for full deflection, then adjust the resistor value based on the internal resistance.

10 V/ 0.00005 A = 200000Ω

200000Ω - 5000Ω = **195000Ω**

***
