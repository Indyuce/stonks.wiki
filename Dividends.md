## What are dividends
Dividends are a way of rewarding investors. Every X days, a specific amount of money will be given to every player who has invested money into a specific stock. Stocks may have different formulas for dividends (everything is configurable).

Since dividends can be applied at anytime, the share owner may be offline which is why every share has a **wallet** to temporarily store dividends.

## How to claim dividends
As an investor you can claim the dividends from all your active shares using the `/redeemdividends` command. This will empty all your share wallets and transfer all the money onto your account.

## Example Configuration
```
apple:
  ...
  dividends:
    formula: '{amount} * {price} * 0.01 * (1 + ({random} - 0.5) / 3)'
    period: 7 # Period of 7 days
```

Here are the placeholders you can use inside of your dividends formula:
* {amount]-> The amount of shares.
* {random}-> a random number between 0 and 1.
* {price}-> The current-price of the stock.
Classic operators can be included in this formula: +, -, *, /.
  
## Default dividends 
Default dividends are the one of new quotations where no custom dividends were specificed. These default dividends can be modified in the main plugin config file using the `default-dividends` config section.
```
# The dividends that will be applied to new quotations where no custom dividends was specified.
default-dividends:
  formula: "0.1 * {price} * {amount}"
  period: 1
```

