In early iterations QUANTITY per trade was a setting. Viably trading over COVERAGE
was assured by calculating a BDI where buy down orders could still be placed for
QUANTITY down to the market price where COVERAGE would be exhausted. Now that BDI
is set and quantity is variable, the current implementation solves the resulting
equation below for _QB_. The reason for the switch is explained at the end of this
page.

I'm guessing I way overcomplicated this and there's a simpler solution, but here's
what I came up with originally to stretch the funds where BDI was being calculated.

### Knowns
_MP_ = Current market price ($)  
_Bal_ = Current account balance to trade with ($)  
_f_  = Fee per transaction (%)  
_Cov_ = The drop in market price to cover (%)  
_QB_ = Quantity bought per transaction (#)  

This static interval (_I_ ) can be expressed by two variables:  
* _MP<sub>∆</sub>_  – the nominal drop in market price to cover.  
* _Xact_  – the # of buy transactions made over the course of the covered drop.  

If COVERAGE is 20%, equating to a drop in market price of $100, and 25 buys are made over the course of the drop, then the BDI would have been at $4 increments.  

[[/images/formula_1.png|Formula 1]]

_MP<sub>∆</sub>_ can be expressed with  COVERAGE(_Cov_)  and _MP_:  

[[/images/formula_2.png|Formula 2]]

_MP_ and _Cov_  are two knowns so the dividend is solved.

The divisor _Xact_ it more involved. If the price dropped to where COVERAGE was exhausted, then the total cost (_C<sub>TOT</sub>_ ) will have been equal to the average cost of all buy transaction (_C<sub>AVE</sub>_ ) multiplied by the # of transactions (_Xact_ ):  

[[/images/formula_3.png|Formula 3]]

So solving for _Xact_:  

[[/images/formula_4.png|Formula 4]]

If COVERAGE does gets exhausted then the cash balance will be zero. In that case the _C<sub>TOT</sub>_  will have equalled the cash balance (_Bal_ ) at the beginning of the price drop:  

[[/images/formula_5.png|Formula 5]]

Assuming a quantity of 1, the cost of any buy transaction will be the market price (_MP_ ) plus the fee (_f_ ), which holds true for the average, and since in this case _f_  is a percentage of _MP_:  

[[/images/formula_6.png|Formula 6]]

or …  

[[/images/formula_7.png|Formula 7]]

Quantity bought (_QB_ ) won't always be 1 so we can add that in. _Q<sub>B<sub>_  is (was) a configurable setting within the bot, so this gives (gave) another known to work with:  

[[/images/formula_8.png|Formula 8]]

Given that the bot's COVERAGE accounts for market movements that trend downward without an intermittent up-tick large enough to trigger a sell, and given that the BDI will be constant during this down trend, then it is known that _MP<sub>AVE</sub>_  is going to equal the midpoint of _MP<sub>∆</sub>_. It is also known from earlier that:  

[[/images/formula_9.png|Formula 9]]

so _MP<sub>AVE</sub>_  can be represented as …  

[[/images/formula_10.png|Formula 10]]

and reduce …  

[[/images/formula_11.png|Formula 11]]

Substituting knowns into the original equation of:  

[[/images/formula_12.png|Formula 12]]

where …  

[[/images/formula_13.png|Formula 13]]

and …  

[[/images/formula_14.png|Formula 14]]

_Bal_ is known, and it is known that …  

[[/images/formula_15.png|Formula 15]]

and that …  

[[/images/formula_16.png|Formula 16]]

so we can put it all together with knowns:  

[[/images/formula_17.png|Formula 17]]

Which reduces to:  

[[/images/formula_18.png|Formula 18]]

<!-- Q_{B} = \frac{I\cdot2Bal}{(f + 1)\ MP^2\ {Cov\ {(2-Cov)}}} -->

### Why the Change?
BDI used to be calculated and QUANTITY per trade was a setting. For example if
desired coverage was 25%, and the price of the crypto was $100, and QUANTITY was
set at 2.0, the bot calculated a static nominal price difference between buy down
orders for 2.0 crypto that ensured their affordability down to $75.

When recalculating the BDI over a general downturn this meant it would get larger
and larger. Buying the dip means the bot has less funds to work with when recalculating
COVERAGE, which occurs whenever there is an intermittent uptick that triggers a sell.

It was observed that when such declines were followed by long-lived price troughs
instead of rebounds, a lot of market activity could and often did still occur.
With a large BDI outside the range of those price oscillations, opportunities to
trade were missed.

In the current implementation BDI is set by the operator and stays constant when
protection recalculates. QUANTITY per trade is variably figured instead, and becomes
smaller and smaller over general downturns as intermittent sell orders execute.
This was a way to trade with more frequency without having to give up COVERAGE.
The thinking was it's better to have ten flips for $0.03 than one for $0.10 over
the same time period.

An unforeseen downside of this is when quote currency balance gets low, and the
calculated QUANTITY is below the exchange's min trade amount allowed, COVERAGE
becomes inaccurate. BlueCollar currently favors trading over accurate COVERAGE in
this case, and will place the order at the exchange min trade amount allowed.
