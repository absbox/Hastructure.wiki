1. Start with reprensentitive asset with attributes
    * Interest rate
    * Term
    * Balance

2. Default risk is being priced at interest rate
   Set each asset with base default rate by `Interest Rate` bucket
    * Interest rate in [ 0.0%, 1% ] => 1%
    * Interest rate in [ 1%, 3% ] => 2%

3. Default risk reduces when mortgage comes to end of life
   * Construct a declining default curve from `base default rate`
       *  i.e the default rate start to decline from 36 Months before maturity

4. Default risk fluctuate to external cycle, covid 19 or macro environment
   Given curve built from step 3 . Mutiply by a time series `stress factor` 
   [  [2022-1,1.2],[2022-2,1.25] ]
   When projection cashflow in `2022-1`, default rate of all mortgage loans will mutiply factor by `1.2`
   
   