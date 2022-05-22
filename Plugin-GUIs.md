## Broker GUI
The main Stonks GUI can be opened using `/portfolio` or `/stocks`. It corresponds to the list of configured stocks\
![image](https://user-images.githubusercontent.com/29358517/167366791-0d08bbc4-5f9c-459c-ac17-b8e7e9271032.png)

This GUI displays the current stock price as well as recent price extrema. By left clicking a specific stock you can open the share menu which will let you buy or short shares. More info [here](https://github.com/le-zoo/stonks-public/wiki/Buying-&-Selling-Shares).

## Share Menu
The share menu is where you can buy or short buy shares. You can also specify the amount of shares you want to buy, the share leverage as well as the price boundaries at which they will automatically close.
![share gui](https://user-images.githubusercontent.com/29358517/167372587-1d183310-4187-49df-86b4-bc04b813114f.gif)

## Your portfolio
By right click a stock, you can visualize all the shares you have bought from a specific stock.\
![image](https://user-images.githubusercontent.com/29358517/167367796-fbe243eb-191c-4516-bb35-487f48e8a0ee.png)

A share is defined by its amount, leverage, max/min price for automatic closure as well as initial share price.

## Share Papers
A share paper is the physical version of a share. You can right click any share in your portfolio which has the effect of closing the share and transfering it into a share paper. Other players can then right click that paper to claim that share and add it to their portfolio.

You cannot create a share paper if your share has a negative gain. If your share looses its value and its gain becomes negative while a share paper is active, the user claiming the share will be prompted a message to confirm that they are willing to claim a share with negative gain.\
![image](https://user-images.githubusercontent.com/29358517/167371569-5cb161e2-9be7-4a59-a3a4-699adefdf223.png)
