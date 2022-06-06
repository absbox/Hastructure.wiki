### Using as RESTful server

`Hastructure` use `spock` as an easy interface taking to exteral work.  The sample syntax can be found in `example` folders.

#### Exposed endpoints
* `/run_deal` with a single json body with two parts
  * deal information, includes `pool` `bonds` `fees` `accounts` `waterfall` and `dates` 
  * projection assumption, the assumption various base on the deals. different collateral assets under pool requires different assumption. i.e `Mortgage` requires `prepayment` `default` `recovery` assumption ,while rental contracts requires `gap days`, `extention rate` `rental raise pct`
* `/run_deal` output
  * Response with either Deal status after end of projection with optional pool cashflow as dataframe

### JSON Schemas