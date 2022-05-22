## Taxes
A good way of balancing your economy is setting up taxes on share benefits. Every time a player closes their share, and **only if the share gains are positive**, a specific portion of that gain is deduced from the player's earnings. Tax rates are specific to the player and can be setup using `/stonks taxrate <player> <amount>` where `amount` is anywhere between 0 and 1.

### The main issue with taxes
Taxes work slightly differently because you can easily find situations where the investor loses money when shorting and buying at the same time. For example, imagine a player both shorting $300 and buying $300 worth of shares in a stock. If the stock price evolves (taxe rate being set to 0), gains from both shares precisely compensate and the total gain is $0. In fact the two gains compensating is the expected result and we should have a similar output when adding taxes to that scenario...

Let's now set the tax rate to 10%, the investor will lose say $30 with their shorting, but only earn $27 (that is 90% of the share gain, if the tax rate were 0%) with their normal share. This issue prevents investors from keeping large amounts of shares with different types (both short and normal), as it doesn't happen if the player only invest in ONE type of share.

### Tax Deduction Pool
That issue can be fixed by giving every player a **tax deduction pool**. That pool is charged up when players make loss (negative share gains). Let's say the tax rate is set to 10%: if a player loses $30 due to one of their shares, that `10% * $30 = $3` is saved in the player's tax deduction pool and will be later deduced if he produces positive gains on another share.

This system makes sure players do NOT lose money with a trading solution which implements shorting and taxes at the same time.

## Comissions
Will be implemented later. Basically a fixed amount of money deduced when placing any order. For instance when investing $1000 in a specific stock, 1% of that $1000 will be deduced: instead of ordering 17.3 shares these $1000 will only grant the player 17.127 shares.