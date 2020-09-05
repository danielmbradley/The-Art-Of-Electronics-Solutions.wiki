New York City requires about 10<sup>10</sup> watts of electrical power, at 115 volts (this is plausible: 10 million people averaging 1 kilowatt each). A heavy power cable might be an inch in diameter. Let's calculate what will happen if we try to supply the power through a cable 1 foot in diameter made of pure copper. Its resistance of 0.05μΩ (5x10<sup>-8</sup> ohms) per foot. Calculate (a) the power lost per foot from "I<sup>2</sup>R losses," (b) the length of cable of over which you will lose all 10<sup>10</sup> watts, and (c) how hot the cable will get, if you know the physics involved (σ = 6x10<sup>-12</sup>W/K<sup>4</sup>cm<sup>2</sup>). If you have done your computations correctly, the result should seem preposterous. What is the solution to this puzzle?

***

A. 

The total current that will flow through the cable is able to be calculated using:

_I = P/V_

I = P/V = 10<sup>10</sup> W/115 V = 86956521.739 A = 8.696x10<sup>7</sup>

(8.696x10<sup>7</sup>)<sup>2</sup> x 5x10<sup>-8</sup> = **3.781x10<sup>8</sup> W/ft**

***

B.

10<sup>10</sup> W/3.781x10<sup>8</sup> W/ft = **26.45 ft**

***

C.

Using _T = ∜(P/(Aσ))_

Converting ft to cm: 26.45 ft = 806.196 cm

The surface area of the copper cabling will be:

Area of the side of a cylinder = 2π * r * h= 2π * 15.24 = 95.755744 * 806.196 = 77.197898x10<sup>3</sup>

Area of the end of a cylinder = π * r<sup>2</sup> = π * 15.24<sup>2</sup> = 729.6587699

Total surface area = 77.197898x10<sup>3</sup> + (729.6587699 * 2) = 78657.2154 cm<sup>2</sup>

T = ∜(10<sup>10</sup>/(78657.2154*6x10<sup>-12</sup>)) = **12065.00609℃**

Of course 12065.01℃ is a crazy temperature, it's over the melting point of copper at 1085℃. The solution to this problem is to use a material in the wire with a lower resistance, as well as to increase the surface area of the wire by using strategies such as multicore wire and thicker cables.

***
