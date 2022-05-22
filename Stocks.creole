Stocks are super important, these are real or virtual companies players can invest money into. Quotations are savd in the {{{quotations.yml}}} config file. Do **NOT** edit the {{{quotation-data.yml}}} config file as it contains temporary plugin data you don't wanna mess with.

== Virtual Stocks
Virtual stocks are not correlated with any real stock. The price fluctuation of these depends on the offer/demand ratio and is using a math formula involving some randomness that can realistically, yet virtually, recreate a stock price. Unlike other plugins, Stonks has a special mathematical model which recreates real life stock fluctuations.

=== How to setup virtual stocks
You can change the 
offer-demand-impact and the volatility in the config.yml. Offer demand impact corresponds to how much the offer and demand are important compared to the random fluctuatons of the price. Volatilty corresponds to how fast the price can change rapidly. Both of these values must be between 0 and 1.

== How to use real life stocks
If you don't want to rely on the Stonks virtual stock model you can bind any existing stock to a real life stock market using one of the following public stock API. These will allow you to perform HTTP requests and get the real life price of any quotation. Virtual and real stocks can be bought and traded in exactly the same way from the player point of view.

Of course this gives a more realistic feeling to your stock market unlike virtual stocks. However, a drawback is that these API calls are limited if you are not willing to spend money in premium API keys. Another drawback is that unlike virtual quotations, players have NO impact whatsoever on the stock price.

=== Supported stock data APIs
The numbers given correspond for the free versions
| Name         | Max Call Frequency | Max Calls Per Day | Corresponding Call Period |
| Finnhub      | 60 calls/min       | None              | 15min                     |
| AlphaVantage | 5 calls/min        | 500 calls         | 20min                     |
| TwelveData   | 8 calls/min        | 800 calls         | 15min                     |

Sign in on one of these API (with a free or premium offer), get your **API key** and input in the main Stonks config file:
```
stock-api:
  enabled: true # Set this to true
  used: 'finnhub' # finnhub/twelvedata/alphavantage...
  key: '' # Put your API key here
```

== Stock exchange type
Using the `exchange-type` option you can allow your players to buy and sell shares with real Minecraft items instead of cash.
```
aapl:
  ...
  exchange-type:
    material: COBBLESTONE
    model-data: 0
```