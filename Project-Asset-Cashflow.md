## Mortgage
`Mortgage` was a loan contract with borrower repay it's loan on typically montly basis with principal and interest.

### Contractual Cashflow
Contractual Cashflow refers to the principal and interest cashflow yield from the mortgage assuming the borrower will pay in full on timely basis and won't prepay any amount .

### with Prepayment/Default/Recovery assumption
User can set assumption to factor in cashflow impact from possible borrower behavior.
* Prepayment -> Extra principal will be paid and outstandbing balance will drop
* Default -> a portion of oustanding balance will be deducted from future principal inflow
* Recovery -> Recovery Lag & Recovery Rate -> determine the recovery amount from default and how long it will take to have that .

### RESTful API
