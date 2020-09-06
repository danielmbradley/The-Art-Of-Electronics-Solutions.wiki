The very high internal resistance of _digital multimeters_, in their voltage measuring ranges can be used to measure extremely low _currents_ (even though the DMM may not offer a low current range explicitly). Suppose, for example, you want to measure the small current that flows through a 1000MΩ "leakage" resistance (that term is used to describe a small current that ideally should be absent entirely, for example through the insulation of an underground cable). You have available a standard DMM, whose 2V DC range has a 10MΩ internal resistance, and you have available a DC source of +10V. How can you use what you've got to measure accurately the leakage resistance?

***

**Connect the two in series.** 

Using _V = IR_

This assumes that the +10VDC source is precise

If the internal DMM resistance in the 2V range is 10M, the voltage you read when the two are in series is 10M * I<sub>leakage</sub>, so you can work out what I<sub>leakage</sub> is.

Therefore, you can again use V = IR to work out that R<sub>leakage</sub> will be equal to (10V - V<sub>dmm</sub>) / I<sub>leakage</sub>.

***