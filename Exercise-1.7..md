What will a 20,000Ω/V meter read, on its 1V scale, when attached to a 1V source with an internal resistance of 10k? What will it read when attached to a 10k-10k voltage divider driven by a "stiff" (zero source resistance) 1V source?

***

As the source internal resistance and meter resistance are in series, they are added together to get 30000Ω

Using _I = V/R_

I = 1 V/30000Ω = 0.000033 A will flow when the meter is attached to the battery.

Using this current flow we can determine the defection.

1 V/30000Ω * 20000 = 0.666 V

***

This solution uses Thévenin's theorem.

Thévenin's voltage = V<sub>in</sub> * R<sub>2</sub>/(R<sub>1</sub>+R<sub>2</sub>)

Thévenin's voltage = 1 * 10000/(10000+10000) = 0.5 V

Thévenin's resistance = (R<sub>1</sub>*R<sub>2</sub>)/(R<sub>1</sub>+R<sub>2</sub>)

Thévenin's resistance = (10000*10000)/(10000+10000) = 5000

Therefore when using these values in a Thévenin equivalent circuit: 

As the Thévenin's circuit places the Thévenin's resistance and load resistance in series the total resistance is 25000Ω.

Using _I = V/R_

I = 0.5/25000 = 0.00002 A

0.00002 A * 20000Ω = 0.4 V

***
