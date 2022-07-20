### Using as RESTful server

`Hastructure` use `yesod` as an easy interface taking to external application.

#### Exposed endpoints

* `/run_deal2` with a single json body with two parts
  * deal information, includes `pool` `bonds` `fees` `accounts` `waterfall` and `dates` 
  * projection assumption
    * the assumption various base on the deals and fall into 3 categories
       * pool assumptions
         > different collateral assets under pool requires different assumption. i.e `Mortgage` requires `prepayment` `default` `recovery` assumption ,while rental contracts requires `gap days`, `extention rate` `rental raise pct`
       * rate assumptions
         > applicable for pool assets or bonds which uses floating interestrate
       * call assumptions 
         > enable user to apply different call assumption to simulate liquidation of the deal.
  * Bond Pricing
    including discount curve to price the bond with cashflow projected
* `/run_deal2` output
  * Response with either Deal status after end of projection with optional pool cashflow as dataframe