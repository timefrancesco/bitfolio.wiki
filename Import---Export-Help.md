Starting with version 2.9.0, Bitfolio let you import or export your transaction from / to a csv file.  

To be able to import the transactions, the csv file should follow this pattern:  
`Date,Symbol,Quantity,Price,Exc_From_Crypto,Exc_To_Crypto,Exc_From_Amount,Exc_To_Amount`  

The fields starting with `Exc` only apply to exchange transactions and they can be empty.  

[Example](https://github.com/timefrancesco/bitfolio/blob/master/template.csv)  

The transactions will be imported in the current portfolio.