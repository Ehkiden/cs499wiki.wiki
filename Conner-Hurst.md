# ODDS Meeting Notes 1/24/19
* In this project, we'll be utilizing a large number of indicators with only one index (SPX)
* Indicators are kept in a spreadsheet
* These indicators include economic data, recession data, sales data, employment data, industrial production data, and more.
* We'll use Tensorflow to predict behavior of the index price over a span of 20 years
* The data used will differ by time frame (data from 2008 should be used while taking into consideration that that's when a major recession occurred)
* No matter what formula ends up being used to produce predictive data, we will need to be able to see the subset of data that was used in the computation

# ODDS Meeting notes 2/7/19
* We will do everything in Python3
* Linear Regression will be the baseline for predictive output
* There are not any time constraints - the application can run however long it needs to as long as it can produce an accurate result. Obviously, if it affects our productivity (it takes 3 days to test the app and we can not work until it's done) then something needs to be changed
* The minimum time range we will test over is 3 to 4 years, while the maximum will be 20 years
* Some data and tables that will be very helpful starting out are Implied Bar Rate from the IVRate table, EQ Factor, and Implied and Historical Volatility

# ODDS Meeting Notes 2/21/19
Initial questions I had:
* How important is our understanding of options and how they work?
* When can we get access to the previous semester's group's code?
* What exactly was their project and how was it different from ours?
Answers:
* It's not vitally important that we understand every aspect of options. A good amount of abstraction can be used here. A baseline amount of knowledge would be helpful, but if we need help understanding the different tables and data, we can ask them
* They just gave us access to the previous semester's code base
* They also used Tensorflow
* They only pulled data from one table, we will pull from many
* They used pre-defined trades, we will not
* Previously, the goal was to discover what combination of initial values could predict resulting performance
* Now, the goal is to discover initial values when making a trade have predictive value for the end of the trade
* A good place to start for us would be to try and see if we can find a correlation between initial values and the index price itself
They also gave us some helpful info for the database:
* The EQMaster table holds the eqID for every company, which is the main key for the database. SPX's eqID is 20341
* A good performance metric is TotalReturn, which includes price increases as well as dividends, etc. 
* When using JOINs, always use left JOIN
Finally, they defined the inputs for the program:
* eqID (or a ticker that will pull an eqID)
* Number of days to look over (initially 30)
* Sample and testing time frames