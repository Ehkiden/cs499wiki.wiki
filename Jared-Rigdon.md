## Intro

### Class Info
Author: Jared Rigdon
Class: CS 499 Section 002 Mr. Jeff Chartos
Word Count: 220

### Project Info
Project Name: Project 14 (AI Platform for Financial Market Behavior Using Tensorflow)
Client: ODDS/Don Fishback
Team Number: 005
Team Members: Eric Ford, Conner Hurst, Ryan Dishman, Jared Rigdon

#### Project Intro
By using Tensorflow and previous financial data from a server, allow the AI platform calculate and plot the predicted outcome based on past trends.

Meeting 2/7/2019
By Jared Rigdon

James and Grahams set up the database server which contains the data we will use to test and train the AI.
They also set up the git repo for us so we can house the source code and the results.
A "cheat sheet" will be provided on slack for how to navigate the database and the essentials needed to get the proper data needed.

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