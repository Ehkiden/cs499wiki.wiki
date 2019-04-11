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

# ODDS Meeting Notes 3/21/19
* We decided that the program will output different math combinations of data columns.
* The example picture sent in slack is an example output of the program, and are some formulas Don knows he wants to test.
* Our method of determining if one data set is better than another will be through its correlation to the index's price behavior.
* Part of the user input will be the eqID and the desired date range. Dates will be specified in YYYY-MM-DD

# ODDS Meeting Notes 3/28/19
* We do not want to actually provide the operands for combining the data columns - this would only add bias. Tensorflow can do it on its own.
* The resultant will be the correlation across the starting and ending stock price (the Total Return).
* As for input, the config file needs to contain individual columns that will be appended (LEFT JOINed) to the main query that will be used
* The main query will reside in the program itself.
* Our main goal here to keep in mind is that we want to determine if there is any economic explanation for why Tensorflow may be coming up with these predictions.

# ODDS Meeting Notes 4/4/19
Pre-processing:
* When processing data in for Tensorflow, each data column is normalized against itself. If we want to grab more data from the same data column (increase date range, etc.) then the entire set needs to be re-normalized. This would take a long time for testing purposes. The idea we had was to just grab all of the data that we'll be using, normalize it all, and store it somewhere (locally, on the cloud, etc.).
* Is that feasible? Would we have too much data to do this?
* Their suggestion was that we could include the normalization in the query. We could then pull in the data columns along with normalized versions of them.
* In fact, it HAS to be normalized every time we get new data. Otherwise the data would be inaccurate, being normalized against data that is not included in the test.
* However, it can still be given to the database to perform the normalization, which should be faster.
* This normalization will utilize a percentile function. If the data value is in the nth percentile of the data range, it will be normalized to that value.
Config file:
* Do we need to specify the variables we need? Otherwise, we'll simply have a huge query that pulls in far too much data.
* We concluded that we will need to specify the desired variables to be used in the config file, in addition to the entire query.

# ODDS Meeting Notes 4/11/19
This was a shorter meeting. It was mainly used as a progress update, though we did get a few things answered / clarified:
* If we try to do normalization on the percentile basis (mapping from 0 to 1) we will be introducing bias. This is because it will be weighted based on date we pull it from.
* Instead, we should use the percent change of values from one day to the next.
* The main point from this discussion was that we should not weight the normalization based on the percentile basis we had previously discussed. We will instead weight it based on the daily percent change of the values being normalized. 
* We also decided that this should be done in the program, not in the query. It would be very complicated to include in the query, and should not take an immense amount of runtime.
Tensorboard
* Localhost should be accessible to us very soon (it is not yet), so we should be able to run Tensorboard on port 6006
* This should be an easy inclusion since we have a model up and running and training.