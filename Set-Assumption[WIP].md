`Hastructure` handle setting assumption in a very unique way => "Cooking"

Imange that when you trying to set assumptions for a pool ,which involves lots of factors. Take mortgage as example. Mortgage prepay rate is going to increase towards to maturity, and default rates was pretty low during the starting period of loan.

These multiple assumptions utilmately will be reflected in a single default rate vector during the lifetime cashflow projection.

`Hastructure` handles it by using a `AssumptionBuilder` function , which takes in a vector of `Receipts` which will be put into a `pot` which will yield a final vector at the end. for example: 

| Receipt  | Assumption Builder  | Result  | 
|---|---|---|
| Set a lifetime constant default rate 5%  | DefaultConstant 5%  | set a default vector with constant rate 5%  |
| ramp up/delicne target rate 10%  |  change the rate vector   |   |
|   |   |   | 