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

After meeting after the CS 499 class, we started to organize, plan out, and assign parts to do for the Architecture Assignment.<br/>
As we found out we are the first group to present on Monday, we made plans to schedule an appointment at presentationU(as it was required) and work on the "paper" assignment then working together before our appointment to create presentation slides.<br/>
We determined that (based on previous group examples) our program would consist of 4 main modules, the main python program file, the server, tensorflow library, and the tensorflow gui(to help visualize the data).
