
### Maintenance

I've been tried with `Python` and `Clojure` . Dynamic programming languages are not best fit as in structured finance, we are expected lots of combination of data models. It may look efficient to start with dynamic but will become extremely hard to maintain in longer term, especially with more types of fee/bonds/payment types were included.

### Data Modelling

Haskell prevails in data models with ADT/Recursive types and static type checking , which ensure the correctness and concise data modelling.

#### Recursive Type -> <Formula> 
In structured finance there are many calculation/ratios involved, which is a number derived from from another. the `derived` can be a `sum`  or a `multiplier` ,with `rounding` , or a `cap` or a `floor`. All these calculation can't be done in language like Java except writing hundreds line of boilerplate codes. With haskell, it can easily express like :

    Value  =  Pool Float
           |  Bond Float
           |  Sum Value Value

Without un-necessary combinations of

* Sum of Pool1 and Poll2 
* Sum of Bond and Pool 
* Sum of Bond2 and Bond2

Imagine the number of types in structured finance, the benefit of recursive types yield tremendous help in terms of `expressiveness` and low maintenance cost.


### Performance
Given the native compiling, the performance is comforting as well in cashflow projection.