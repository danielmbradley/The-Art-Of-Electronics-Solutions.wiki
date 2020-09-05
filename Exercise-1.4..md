Show that several resistors in parallel have resistance:

R = 1/(1/R<sub>1</sub> + 1/R<sub>2</sub> + 1/R<sub>3</sub> + ...)

***

Given 1/(1/R<sub>1</sub> + 1/R<sub>2</sub>) = R<sub>1+2</sub>

We can therefore say - 

1/(1/R<sub>1+2</sub> + 1/R<sub>3</sub>) = 1/(1/R<sub>1</sub> + 1/R<sub>2</sub> + 1/R<sub>3</sub>) = R<sub>1+2+3</sub>

It can then be proved via induction that R<sub>1...n</sub> of n resistances R<sub>1</sub>, R<sub>2</sub>,...,R<sub>n</sub> in parallel is:

R<sub>1...n</sub> = 1/(Σ<sup>n</sup><sub>i=1</sub> 1/R<sub>i</sub>)

Now it's trivial to say that with n = 1 the equality holds. Next we say that n = x is true so that:

R<sub>1...x</sub> = 1/(Σ<sup>x</sup><sub>i=1</sub> 1/R<sub>i</sub>)

Next we can see that this holds for n = x + 1. Therefore the resistance of R<sub>1...(x+1)</sub> for x+1 resistances R<sub>1</sub>, R<sub>2</sub>,...,  R<sub>x+1</sub> in parallel is equal to the resistance of two resistors  R<sub>1...x</sub> and  R<sub>1+x</sub> in parallel then:

R<sub>1...(k+1)</sub> = 1/((1/R<sub>1...x</sub>)+(1/R<sub>x+1</sub>)) = 1/Σ<sup>x</sup><sub>i=1</sub> 1/R<sub>i</sub> + 1/R<sub>x+1</sub> = 1/Σ<sup>x+1</sup><sub>i=1</sub> 1/R<sub>i</sub>

which proves the equality holds for n = x + 1. Finally the resistance of n resistors is parallel is given by:

**R<sub>1...n</sub> = 1/Σ<sup>n</sup><sub>i=1</sub> 1/R<sub>i</sub> = 1/((1/R<sub>1</sub>)+(1/R<sub>2</sub>)+...+(1/R<sub>n</sub>))**



