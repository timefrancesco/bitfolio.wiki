**What does `Use coin price` do? What is it?**  
It is used to calculate the values for Exchange transactions.  
If the switch is ON: the price paid and percentage gain for the asset are calculated using the value inserted into the `Coin price` field when adding an Exchange transaction.  
If the switch in OFF: the price paid and percentage gain for the asset are calculated using the average price paid for the source coin.  
  
Example with Switch ON:  
```
BUY transaction 1 ETH, Paid 500  
EXCHANGE transaction 0.5 ETH to 1 DASH, coin price inserted is 250  
Price paid for DASH = 250 (inserted by the user)  
If 1 DASH is now still 250 the percentage gain is 0%  
```

Example with Switch OFF:  
```
BUY transaction 1 ETH, Paid 500  
EXCHANGE transaction 0.8 ETH to 1 DASH  
Price paid for 1 DASH = 400 (calculated using the price paid for ETH, while currently it's 500)  
Percentage gain is now +27%  
```

**I can’t choose the currency when adding a transaction**  
Transactions use the default currency, you can set it in _Settings_, tap the cob icon on the tab bar and choose you default currency. 


**The value displayed in Bitfolio doesn’t reflect what I see on the exchange**  
Bitfolio uses the exchange APIs to get the current value of the coin, but there might be few cases where they differ such as:  
* If the selected an exchange doesn’t support all the coins in your portfolio, Bitfolio gets the current price from Coinmarketcap.com  
* Exchanges display bid and ask value, usually Bitfolio tries to get the value of the last transaction made, which could be either buy or sell.


**How does sale and sell transactions impact calculations?**  
When adding a sale/sell transaction, the percentage gain calculate would be based on the total average price paid for the coin.  
Example: Bought 1 BTC for 100 (I wish…), sold 0.50 when value of 1 BTC was 200 with a sale price of 100, total price paid calculated will be 50.  
This will not be the correct total price paid but based on the average paid for the amount of crypto bought. 


**Why I cannot delete a buy transaction, it says something about being linked?**  
If you added an exchange transaction, it is not possible to remove the buy transaction from which the coins where then subsequentially exchanged.  
You have to first remove the exchange transaction and then you will be able to remove the buy transaction. 


**The total percentage in the Portoflio screen doesn’t add up to the single coin percentage in the Assets screen**  
Exchange and sell transactions can impact calculations of percentage. 


**How many ticker and transactions can I add?**  
Int64: more than you can imagine. 


**What’s iCloud Sync?**  
If enabled, it synchronize your tickers and transactions among your iOS devices. 


**Is it safe? Can others see my transaction?**  
It’s very safe and nobody except you can see your transactions in iCloud.  
Safety and privacy are guaranteed by Apple, nobody not even the developers can access your private database, ever. 


**My question is not here**  
Head to settings inside Bitfolio and tap the “Feedback” button, you will be able to send us an email. 