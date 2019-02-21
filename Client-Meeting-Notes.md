Meeting 2/7/2019
By Jared Rigdon

Mainly some requirements and notes:
* Accept any number of inputs
* No computation time limit
* Mainly price and option contract
* Time range(max/min): 3 to 4 years ---- 20 years
* Try to look at the intrinsic value or midpoint
* **Wants to be able to see what data was used to generate the predicted data at a specific time**
* Stress test would be set to 2 years

List of variable to test with in the beginning
* Borrow rate
* Historical validity
* Implied Validity
* Eq factor table

Meeting 2/21/2019

Jared Rigdon:
* spx = index of top 500 small business 
* can buy spx shares 
* can buy options:
	two types: buy and sell	
* one table with stock price
* combining multiple tables to create the prediction table 
* options are priced by a set formula
* volitility is how the priice of an option moves over time
* ivlisted, opticon listed, opticon prices, and a few others
* using the ai to calculate the best trade to chose
* given a trade straddle
* predictive stock close price and go 30 days out  as a basic test
* only deal with equity id which is the company id 
* mainly worry about the close but t0 see how something moves, use the total return call to see the difference of the price 
* split adjusted can be important
* input a ticker and return an eqid 
* output for the 30 days
* could be a sampling time fram and a testing time frame