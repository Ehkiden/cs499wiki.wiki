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



***

#### Team Meeting 2/12/2019

Discussed and worked on the Project Plan Assignment. First found and the very, very broad functions that we would have to work on and then created sub-functions for each one. As we worked on this, we also types/wrote down some risks that could occur during the development of the function and possible solutions to these risks.

We are still working on a high level schedule for the project, which can be difficult to assess as there are only a few components, although major, that can be worked on separately without relying on another component to be completed.


#### Team Meeting 2/19/2019

Mainly discussed and planned who should do what parts for the project plan assignment. We divided the sections for the requirements document into what we thought as amount of work. So some people may have 1 or 2 more sections than another but may require less time complete.

***

#### Updates 2/25/2019

After finishing with the group assignment on friday and gave an update with the Instructor, we determined what our next plan of action was for the Architecture Assignment.

***

#### Group Meeting 2/27/2019

After meeting after the CS 499 class, we started to organize, plan out, and assign parts to do for the Architecture Assignment.

As we found out we are the first group to present on Monday, we made plans to schedule an appointment at presentationU(as it was required) and work on the "paper" assignment then working together before our appointment to create presentation slides.

We determined that (based on previous group examples) our program would consist of 4 main modules, the main python program file, the server, tensorflow library, and the tensorflow gui(to help visualize the data).

***

#### Periodic Development 3/11/19-3/15/19

After trying to get the connection to the clients database to work, we found out that the problem was that they opened to required port locally on their end but not globally. So we were able to work with them to get the required port open to the campus subnet (128.163.x.x/16) and our personal home networks. Once opened, I was able to get the connecting to the database working properly and pulling the data we need successfully.

***

#### Group Meeting 3/20/2019

As we didnt have to attend the CS 499 class this day(3/20/2019) the group met up to discus what parts we need to do and in what order. It was decided that we would each work on 4 main sections prior to the tensorflow portion which involve:
* The config/arguments parser - Jared - this is the code that runs when the program has just been executed and will parse the config file and the arguments passed in and performs the proper error checking.
* The query container - Conner - a class method that builds up the desired query based on the config and arguments passed in and preps it for being sent to the database.
* The server connection - Ryan - this receives the query built in the query container and sends it to the database server and receives the data. 
* The dataset manager - Eric - the function is used to prep the received data from the server to be sent to the tensorflow library for training.

***

#### Client Meeting 3/21/2019

When meeting with the clients, we showed them that we were able to recieve data from the server now.

We also got a example query of what they would potentially search for. So we now have a query to start training the AI with and see some predicted results.

***

#### Dev update for 3/21/2019 to 4/7/2019

Finally have a solid foundation for the config file. So the config file will hold the entire search query on one line and then each subsequent line will contain the variables they are looking for.

Over the course of the past client meetings we began to discuss what they want to look for and what is needed in order to get the desired results. Personally I am still confused on what they are wanting the output to be and that the initial output of the project has changed from finding the predicted option output to using tensorflow to find the predicted output on some variables from a query. 

Still waiting on the others to actually commit their portions to the git repo. I'm not sure if its just not ready for if classes have them caught up. 

We plan to meet later today and work on the project together so hopefully we can finally get the data into the tensorflow because we are running out of time.

From what I recall from the latest client meeting, we are planning to normalize the data we are going to put into tensorflow by making them a percentile based scale. This would allow use to make the data always fall into a standard rate of 100-0 rate instead of high outliers causing the data to become obstructed. 

Current config format layout will be in a standard .txt file and contain the following info:
1. query
2. variable 1
3. variable 2
4. variable 3
and so on

Completed some argument test cases ensuring that the date are inside the valid range and then checking that the config file provided can be found and read.