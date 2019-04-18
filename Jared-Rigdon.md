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

***

#### Dev update for 4/7/2019 to 4/18/2019

So I think we all pretty much understand what we are looking for when it comes to the output we are trying to find for the client. Previously we(I, at least) thought they were looking for the predicted value of the variables being passed in. But after discussing with one another and looking at the prediction precision excel sheet the client sent us, we came to conclude they are wanting to find the total return prediction of that eq id and using the variables passed as features to test/train against.

To confirm this, we altered the test query they sent to also return the total return. So by default, we expect to have the total return and the date to be returned along with the variables.

After modifying the query, I exported the results of that query to an application called Splunk(which i use for work, but a local free version). I did this because there is an app available for Splunk for machine learning which so happens to use Tensorflow ( I know this because I went through python scripts that came with it hehe) for its linear regression prediction. Once I ran the model it made, I saw that this was in fact the output we are looking for.

After sharing the results with the team, we had a better understanding with what we needed to find and how to present it.

There was a set back in our production as one of our team members kinda when MIA on us. Since he was responsible for the dataset portion right before we send it to Tensorflow for training and prediction, we did have to learn his part and get Tensorflow to output something at least. To this, we all agreed that we are also in part to blame for not also putting enough effort to learn more about the Tensorflow process and requirements for the datasets.

After a straight weekend of trying to learn Tensorflow, we were finally able to get the Tensorboard application to successfully display something.

Almost the same day that we had to turning out coding assignment, we found another method that allowed us to get better performance and more understandable output of the data. 

So, as of today (4/18/2019), we are going to be meeting with the client and show our results and see if this is roughly what they are looking for.

Some notes and limitations for the program itself:
* If we use an eq id that little to no results for the variables and total return, then an error will be displayed but does not crash the program.
* As of 4/18/2019, we are not able to predict any future values beyond the the test data used from the query but will plan to try and implement this after tomorrow's presentation.
* Due to the above bullet, the "duration" and the "when to predict" options are not actually used in anything until we have the future prediction working.
* We also hard coded the variables from the test query but it should be easy enough to make them dynamic.

***

#### Client Meeting 4/18/2019

After meeting with the client and showing them our current output, they seemed to be pretty impressed by it. 

We also let them know that the current output only predicts the same time frame as the chosen test data. We do plan to implement the future prediction portion of the product after tomorrow's presentation to avoid any accidental hiccups or errors we may create/run into.

***