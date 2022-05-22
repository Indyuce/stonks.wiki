## Normal shares & short-buying
Shares are the most fundamental objects of the stock market. Stock prices vary with time so buying and selling shares at different time of day can make you generate money.

There are two types of shares you can buy. **Normal shares** have their value increase when stock market increases. **Short-buying** refers to selling a share you don't have: these shares have their value increase when the short price **decreases**. Using these two different share types you can bet on the future evolution of the stock market and then buy or sell shares at the right moment to earn money.

You are not limited to a whole amount of shares. You can buy half a share, 0.1 share etc. When the stock price is really high this can be used to invest a specific amount of money in a specific stock.

## Leverage
Leverage can be used by traders to multiply their share gains or losses. If the stock price increases OR decreases by $X then your share value will increase OR decrease by `leverage * $X`. Let's say you bought 10 shares with a stock price of $50 (you spent $500). If the stock price doubles/increases by $50, instead of having a benefit of $500 your benefit jumps to $1000.

This also accounts for share value loss: if you lose $X because of a stock price decrease the leverage will increase that loss to `leverage * $X`.

Leverage is a high risk-high reward mechanic.

## Open & closed shares
Open/Closed corresponds to the status of a share. When a share is open, its price will fluctuate depending on the fluctuations of the current stock price. A closed share acts as if the share was already sold. The stock fluctuations won't affect a closed share: it has a fixed final price corresponding to the price at time of closure.

A share can be closed manually or automatically. When closed manually using the portfolio GUI, you will instantly redeem the share earnings.

## Minimum/maximum price
These are options that the player specifies before ordering a share.

If the price of the stock goes below the minimum price or goes above the maximum price, the share will be automatically closed. If no min price is provided it will be 0 (the share will never close itself automatically). If no max price is provided it will be infinity (the share will never close itself automatically).

## How to buy/sell shares
- Using the [broker GUI](https://github.com/le-zoo/stonks-public/wiki/Plugin-GUIs#broker-gui) accessible with the `/quotations` command.
- Using a stock [display board](https://github.com/le-zoo/stonks-public/wiki/How-to-display-a-quotation#board) when clicking the corresponding button
- Using a stock [display sign](https://github.com/le-zoo/stonks-public/wiki/How-to-display-a-quotation#using-a-display-sign) by clicking on it. This will also prompt the share menu