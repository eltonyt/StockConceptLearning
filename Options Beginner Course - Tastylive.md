Beginner Options Course - Tastylive
### Options Basic

https://learn.tastylive.com/courses/beginner-options-course

### Options Basic

- Buy Stock
    - The money you pay is called a “debit” - money leaving your account
    - The money you collect when selling it is called a “credit” - money entering your account
- Short the stock
    - You borrow money from the broker and sell it to **collect the credit**
    - Cover the short position later at higher/lower level. Money is taken from your account in the form of a debit and at the same time, the stock goes back to the broker.
        - Debit
- Sell Put
    - Option value is known as premium
    - Buy the stock at that put strike value
    - Cash Account - You have to own the cash that can purchase 100 shares of that stock
    - Margin Account - You may need to keep 20%-30% the ability to purchase 100 shares of that stock
- Kinds of Options
    - Call Options
        - allows you to *buy* 100 shares of stock at the contract's expiration and strike price chosen if the stock price is *above* the strike price you choose.
        - Own a Call (**Long Call - Basic Option 1**)
            - Price over the Strike Price - Exercise or Close it for profit
            - Price below the Strike Price - Call value diminished because of losing more extrinsic value (i.e. time)
        - Sell a Call(**Short Call - Basic Option 2**)
            - Price over the Strike Price - You have to provide 100 shares of stock at expiration
            - Price below the Strike Price - Call value diminished because of losing more intrinsic value
        - Selling a put - 可以提前平仓的
            - gives me the obligation to buy 100 shares of stock at the strike price I've chosen
- Values - `Option Premium = Intrinsic Value + Extrinsic Value`
    - Intrinsic
        - Real Value at Expiration
    - Extrinsic
        - extra value associated with a contract based on time left to expiration, **or the market’s assumption of where the stock might go(IV)**
- ITM, OTM, ATM
    - ITM - In the money - with intrinsic value
    - OTM - Out of the money - with only extrinsic value
    - ATM - At the money (ATM) options are the strikes that are closest to the current stock price.
- Purpose of buying the option
    - **Speculation - 单纯推测股价的上涨或者下跌**
    - **Protection**
        - If I have 100 shares → I can purchase a put option that allows me to sell 100 shares of stock at the strike price chosen
        - If I short 100 shares → I can purchase a call option which allows me to buy 100 shares of stock at the strike price chosen
- Purpose of selling the option
    - **Hedging**
        - If I own 100 shares of stock, I am able to sell a call option against my shares to hedge the cost of the stock **(Covered Call - 卖call)**
        - If I short 100 shares of stock, I can sell a put option against the shares
    - **Trading the Probabilities**
        - bet the stock price will stay in a range
- Expiration & Strike Price
    - 3rd Friday of every month
    - Big Names - Weekly Expiring Options
- Bid-Ask Spread
    - the difference between how much it costs to buy an option or stock, and how much I would receive from selling an option or stock
        - ask → lowest price willing to sell
        - bid → highest price willing to buy
        - Better the liquidity, more fair the price it will be
- Debit Trades → Buy and then sell for a profit
    - natural price → Ask price
- Credit Trades → Selling and collecting cash upfront, and buy back later
    - natural price → Bid price
- **if the bid-ask spread is more narrow than 0.10% of the stock’s price, that indicates a pretty fair market**
- Volume and Open Interest
    - The more volume & open interest a contract has, the safer it is for me to assume that the bid-ask spread is nice and narrow
    - Volume → The number of options or stock shares traded in that particular underlying
    - Open Interest → Open interest is the number of *pending contracts* that are open at a given strike price and expiration
        - 一个开仓行为和一个平仓行为配对 → OI stay the same
            
            ![image.png](1.png)
            
- Probability Of Profit (POP)
    - Probability of profit is the probability that a trade will have **at least $0.01** in profit at expiration
    - Probability ITM
        - As options slide OTM, their extrinsic value decreases along with the probability of expiring ITM!
        - Generally speaking, options that are OTM have ITM percentages between 0-50%. ATM options have a probability of expiring ITM around 50%. Options that are already ITM generally have a 50-100% chance of expiring ITM.
    - Probability OTM → 1 - Probability of ITM
- Intro To Implied Volatility (IV) → annual potential movement of a stock's price
    - Buying Options → IV Increases
    - Selling Options → IV Decreases
    - with one standard deviation (68.2%) probability of accuracy
    - **Always meaning an uncertainty - where investors are buying options to speculate or hedge their long/short stock positions**
    - Example
        
        ![image.png](2.png)
        
        - If XYZ stock is trading at $100 and has an implied volatility of 20%, the annual one standard deviation range is between $80-120. This sounds complicated, but all this means is that based on the option prices, the stock has a 68.2% chance of landing within the range IV is presenting, which is 20% above or below the current stock price, or a 40 point range in this case (In one year). The fact that this accounts for most, but not all occurrences mean that there is still a chance the stock price exceeds this range, which is why this is imperfect information.
        - 所以作为期权卖家，最好是卖在iv高的时候，当iv低了，再sell to close，赚取中间的extrinsic value
    - 如果你想通过IV来计算一个固定周期内的股票价格可能区间，可以用iv/365*周期来做
        - Example - If XYZ stock is trading at $100 and has an implied volatility of 20%, the 30-day one standard deviation range is between $100 * (1 - (20% / 365 * 30))  = $**98.3561644** and $100 * (1 + (20% / 365 * 30)) = $**101.643836.**
    - Historical IV vs Implied IV - 83% of the time, implied volatility overstated realized volatility → 所以卖期权划算
- Intro To Implied Volatility Rank & Percentile
    - IV Rank & IV Percentile - comparing current IV to some previous time-frame (usually one year)
    - IV Rank is a very simple equation - it is just a measurement of the current IV level on a scale from 0-100
        
        ![image.png](3.png)
        
        - 所以大多选IV Rank高的时候卖期权比较划算。但是也不能完全这么看，因为有可能一个股票的iv一直都低，这样的话卖期权也不会有太大收益 （Rank > 50 比较划算）
    - IV Percentile - tells where high or low IV opportunities may lie
        
        ![image.png](4.png)
        
- Intro To Notional Value & Buying Power Reduction (BPR)
    - Notional Value - the real value or monetary exposure(货币风险敞口) that a trade has
        - i.e. Stock Price * Shares Total
    - Buying Power Reduction - the amount of capital reduced(or needed) from your account to place & hold a trade
        - Cash/IRA Account - equal to the buying power required to place and hold the trade
        - Margin Account - typically 2:1 leverage with stock trades, and around 5:1 leverage with naked option trades
- Naked Put Options
    - Naked Long Put - Buy Put
        - Setup: Buy OTM/ITM/ATM Put
        - Ideal Implied Volatility Environment: Low
        - Max Profit: Unlimited to $0.00
        - How to Calculate Breakeven(s): Strike price - debit paid
    - Naked Short Put - Sell Put
        - Because our focus is maximizing extrinsic value relative to the risk we’re taking, we’re usually selling ATM or OTM options.
        - Ideal Implied Volatility Environment: High
        - Max Profit: Credit received from opening trade
        - How to Calculate Breakeven(s): Strike price - credit received

### Strategies

- **Strategy 1 - Vertical Debit Spreads (Buy Call/Put Spread) 垂直价差**
    - Buy C/P 为ASSET，ASSET的方向即为策略的方向
    
    ![image.png](5.png)
    
    ![image.png](6.png)
    
    - a defined risk
    - long option purchased is more expensive than the short option that is sold - long option is asset.
    - same expiration cycle
    - Call/Put Spread
    - Purpose - Reduce the debit paid for the trade
    - Example:
        - Buy a Call, Sell a Call (removed or reduced extrinsic value)
        - Buy a Put, Sell a Put (removed or reduced extrinsic value)
- **Strategy 2 - Vertical Credit Spreads (Sell Call/Put Spread)**
    - Sell C/P 为ASSET，ASSET的方向即为策略的方向
    
    ![image.png](7.png)
    
    ![image.png](8.png)
    
    - a defined risk
    - short option is the asset, long option is the insurance contract we purchase to protect our potential losses on the short option
    - A vertical credit spread is constructed by selling an option that is ATM or OTM, and buying an option that is further OTM than the short option to define our risk.
    - Purpose - Lock Maximum Loss
- **Strategy 3 - Strangle (勒式期权或绞杀期权)**
    - Sell P + Sell C → 期待股价在范围内移动
    - A short strangle is a neutral, premium selling strategy that takes advantage of premium on both sides of the market
        
        ![image.png](9.png)
        
    - selling an out of the money put and out of the money call together, we create a range for the stock price to move
    - **Directional Assumption: Neutral**
- **Strategy 4 - Iron Condor (像鹰？无语)**
    - Strangle + Credit Spread → 有最大亏损限度的Strangle
    
    ![image.png](10.png)
    
    - directionally neutral
    - defined risk strategy
    - a short vertical put spread and a short vertical call spread in a single transaction
    - 其实就是Strangle Strategy ，配合vertical credit spread，降低风险外加define profit
- Strategy 5 - Straddle
    - Sell Put + Sell Call at the same strike
    
    ![image.png](11.png)
    
    - A short straddle is a neutral, premium selling strategy that takes advantage of premium on both sides of the market, just like a strangle
    - selling a put and call on the same exact strike, closest to the stock price
- Strategy 6 - Iron Fly
    - Sell Put + Sell Call at the same strike + Credit Spread → 有最大亏损限度
    
    ![image.png](12.png)
    
    - Defined Risk of Straddle Strategy
        - Tradeoff - lost part of the profit

### Greeks

- Delta (期权对冲值) - the rate of change of an option price given a $1.00 move in the underlying(潜在的) price
    - Delta cannot go above 1 or below -1 for options contracts.
        - Call - Delta → 0 ~ 1
        - Put - Delta → -1 ~ 0
    - Stock Price → 1 delta → When delta of the call is closing to 1, the action of the option price is similar to the action of the stock price
    - Four main usages
        - Direction
            - 股价每变动$1.00，期权价格对应的变化
            - Long → Positive Number
            - Short → Negative Number
        - Traction (牵引力)
            - Benefit to option buyers → Delta 变大, 期权变贵，所以对于option seller来说吃亏
        - Delta Hedging
            - i.e. Have 200 shares of XYZ, Hedge 30% → Selling two of the -0.3 delta calls would reduce the long delta of the overall position by 0.6 deltas, or 30%.
                - Calculation
                    - 200 shares = 200 delta
                    - One call option has 0.3 delta
                    - If want to hedge 30% → 200 * 0.3 = 60 delta
                    - 60 delta / (0.3 * 100) = 2 options (Sell 2 call options at this strike price)
            - i.e. Fully Hedge - Have 200 shares of XYZ, Hedge 100% → Selling four of the -0.5 delta calls would reduce the long delta of the overall position by 2 deltas, or 100%.
                - Calculation
                    - 200 shares = 200 delta
                    - One call option has 0.5 delta
                    - Fully hedge → hedge 200 delta
                    - 200 / (0.5 * 100) = 4 options
            - usually sell 30 delta call, sell 50 delta call would have minimal upside profit potential in the shares
        - ITM % Proxy (Delta ≈ Probability ITM)
            - -30% Short Call → 30% probability ITM
            - 30% Long Call → 30% probability ITM
- Theta - extrinsic value decay of an option, all else being equal
    - Example
        
        ![image.png](13.png)
        
    - Theta is a non-linear number that increases as expiration nears (45 DTE cycle is typically where theta numbers start to increase dramatically)
    - the more extrinsic value we have, the higher our theta number is
    - if an option has intrinsic value, it will maintain that intrinsic value as long as the stock price stays the same.
- Vega - the rate of change of an option’s extrinsic value given a 1% change in implied volatility (Vega是指当隐含波动率（IV）变化1%时，期权外在价值的变化率)
    - Option Buyer - Positive Number
    - Option Seller - Negative Number
    - Example
        - IV 1% + ⇒ Option Price +$0.43
        
        ![image.png](14.png)
        
    - near-term expirations will have much lower vega exposure than longer-term expirations
    - OTM options are less sensitive to vega
    - **ATM options or options with strike price closest to ATM are most sensitive to vega**