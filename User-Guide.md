User Guide
Github - https://github.com/jcoolbeing/G00386732

Stox

The name of this app is Stox and it is a stock trading app.
This programs is meant to track the price of 4 selected stocks Tesla, Nio, AT&T, and Delta Airlines. 
It also give you the ability to purchase shares in increments of 100s but never lets the user get 
below 0 being that this app does not support short selling.

Main screen features the 4 Stocks(name and ticker symbol) in a colorful and clickable list.
After clicking on each stock the user is redirected to the respective page. 
On this page you can view the price of the stock which I wanted to scrape from the web but
 it would always ruin the app so I decided to just hardcode the current price in using data binding js. 
You also have 2 button below the ticker and price which allow you to purchase and sell shares in 100s.

It contains a JSON file in assets folder called stocks.JSON which I attempted to use to read 
pre created prices for the ticker symbols but due to the app not working I had to take it off
and count my loses.

Cordova Plugin - Battery-status
I added a battery check to the app so that the high frequency trader may be aware of how much time he or she
has left until the device being used needs to charge.