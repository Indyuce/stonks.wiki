## Creating a display board
You can create a board by using `/stonks display board create <stock_id> <timescale> <width> <height>`. And by looking at the block that will be the bottom corner of your board.
![Creation of a board](https://i.imgur.com/otUviFL.gif)

## Using a board
Display boards display the historical stock data corresponding to the timescale value (see below the list of available time scales). These boards are automatically refreshed at the rate of the board-refresh-time provided in the main plugin config file. Using the `MINUTE` time scale you can see virtual stocks evolve and fluctuate in real time for micro trading!\
![stonks real time](https://user-images.githubusercontent.com/29358517/169646952-d7083abc-c878-46c1-be0d-2f5548fcb58d.gif)


Moreover, you can change the blocks on which the item frames are placed but do it kickly otherwise item frames will behave in a weird manner. Also don't forget to prevent your players from breaking item frames using plugins like WorldGuard. Permanent board data is saved inside of the `boarddata.yml` config file.

Performing `/stonks dipslay board remove` will remove the board you are looking at.

### Available time scales
These time scales can be used for both display boards and maps.
- MINUTE
- QUARTER_HOUR
- HOUR
- DAY
- MONTH
- YEAR

### Modify the board description
You can modify the description of the board using /language/board.yml description field.
```
description:
    time-scale: 'Time Scale: {time-scale}'
    stock-name: 'Name: {stock-name}'
    stock-type:  'Type: {stock-type}'
    exchange-type: 'Exchange Type: {exchange-type}'
    current-price: 'Current price: {current-price}'
    lowest-price:  'Lowest Price: {lowest-price}'
    highest-price:  'Highest Price: {highest-price}'
    evolution: 'Evolution: {evolution}'
```

### Placeholders
* {stock-id} -> the id of the stock
* {stock-name} -> the name of the stock
* {current-price} -> the current price
* {lowest-price} -> the lowest price shown on the board(e.g if time-scale is HOUR, corresponds to the lowest price in the past hour)
* {highest-price} -> the highest price shown on the board
* {evolution} -> the evolution in % since the start of the board(e.g if time-scale is HOUR, corresponds to the evolution between now and 1 hour earlier)
* {time-scale} -> the time scale of the board (HOUR,DAY,WEEK,MONTH,YEAR)
* {stock-type} -> the type of the stock ('real-stock' or 'virtual')

## Using a display sign
You can create a display sign using `/stonks display sign create <stock_id>`; you will then be asked to click on an already existing sign block. Make sure two display signs don't stack on top of each other, otherwise this will most likely glitch them out. This sign will automatically refresh at the rate of the `sign-refresh-time` field in the Stonks main config file to match with the actual stock data it reflects.\
![image](https://user-images.githubusercontent.com/29358517/167379721-6eb8becc-162a-4dc5-a412-ef1537641300.png)

You can modify the description of the signs using the `custom-sign-format` field in the main Stonks config file.

### Placeholders
* {stock-id} -> the id of the stock
* {stock-name} -> the name of the stock
* {current-price} -> the current price
* {hour-evolution} -> The evolution in % from the price the stock had one hour earlier.
* {day-evolution} -> The evolution in % from the price the stock had one day earlier.
* {week-evoluton} -> The evolution in % from the price the stock had one week earlier.
* {stock-type} -> the type of the stock ('real-stock' or 'virtual')

## Using a display map
Stock maps can be given using /stonks display map <stock_id> <timescale> *(optionnal)<player>.
If there is no name provided the map will be given to the commandSender.
They represent the stock history for a certain time scale and refresh in order to stay relevant all the time.
In config.yml you can config the refresh time of these stock maps using the map-refresh-time key expressing the refresh time in second of the map. 
These maps are configurable using the `STOCK_MAP` key in the items.yml. You can use some predefined placeholders to fully customize your map name and mape lore.

### Placeholders
* {stock-id} -> the id of the stock
* {stock-name} -> the name of the stock
* {current-price} -> the current price
* {lowest-price} -> the lowest price shown on the map (depends on the specified time scale)
* {highest-price} -> the highest price shown on the map (depends on the specified time scale)
* {evolution} -> the evolution in % since the start of the map (depends on the specified time scale)
* {time-scale} -> the time scale of the map
* {stock-type} -> the type of the stock ('real-stock' or 'virtual')