
### Data Modelling
I've been tried with `Python` and `Clojure` . Dynamic programming languages are not best fit as in structured finance, we are expected lots of combination of data models. It may look efficient to start with dynamic but will become extremely hard to maintain in longer term, especially with more types of fee/bonds/payment types were included.

Haskell prevails in data models with ADT and static type checking , which ensure the correctness and concise data modelling.


### Performance
Given the native compiling, the performance is comforting as well in cashflow projection.