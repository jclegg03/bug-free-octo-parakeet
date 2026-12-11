# bug-free-octo-parakeet
| Date | What|  Hours |
| ------------- | ---| ------------- |
|9/6	|debug KotH|	0.9833333333
9/14	|seperate gamemodes into files |	2.15
9/19	|Plan financing	|0.65
9/22	|Debug acceleration checks	|0.7833333333
10/3	|Debug win screen conditions	|0.9166666667
10/7	|Debug Brick UI	|0.95
10/8	|More Brick UI debugging	|0.8166666667
10/18	|Review sales pitch	|0.75
10/29	|Reduce memory usage	|1.333333333
11/5	|Research customers|	0.6833333333
11/18	|In Class Coloboration	|1.25
11/19	|Initial website Setup	|0.6666666667
11/19	|AWS troubleshooting|	0.5
11/30	|In Class Coloboration	|1.25
12/1	|Web setup and AWS	|1.591666667
12/1	|Plan building a demo brick|	0.3188888889
12/1	|Project description	|0.2858333333
12/3	|In Class Coloboration	|1.25
12/3	|Design	web |0.985
12/7	|In Class Coloboration	|1.183333333
12/7	|Finish initial submission|	0.3055555556
12/7	|Draft Coloboration doc|	0.06944444444
12/7	|Payment API research/web planning|	0.4275
12/7	|Work on the webpage	|0.245
12/8	|photo for homepage|	0.2333333333
12/8	|Slideshow	|0.7783333333
12/8	|Plan remainder of project|	0.05
12/9	|In Class Coloboration	|1.316666667
12/10	|Collaboration report	|0.1066666667
12/10|	Update end report	|0.2305555556
12/10	|Final report draft|	0.4113888889
12/10|	Website frontend	|0.7069444444
12/10	|Plan time|	0.06083333333
12/10|	Attempt domain transfer	|0.1175
12/10	|Initial backend	|0.2125
12/10|	Review Claude's backend	|0.2283333333
12/10	|Look into libraries that will work on arduino	|1.214722222
12/10|	Research Terraform	|0.2241666667
12/10	|Create terraform files	|0.2211111111
12/10|	Add a way to write a review	|0.2708333333
12/10	|Start working on db	|0.5433333333
12/10|	verified the db connection	|0.1658333333
12/10	|Debuged the settings storage	|2.075555556
12/10|	made small video of website	|0.2338888889
12/10	|write final report	|0.5166666667


I will work with my brother to help him develop his battle brick.
The battle brick is an arduino board with a small display and some buttons, and a rechargable battery. 
The display shows things like what each button does and allows users to select the gamemode.
The game screen has things like point tracking, timers, and progress bars.
The battle brick was designed with tactical sports like nerf, airsoft, and paintball in mind.
It seeks to bring gamemodes from video games like Halo and Battlefront to real life.
One example of this is supremacy from Battlefront.
In the video game, each team seeks to control a zone by having no players of the other team present in their zone.
A team wins when they maintain control over the zones for a period of time.
In the battle brick, we replicate this by having multiple devices connected to the main device.
Each sattelite device has a button which flips the zone from one team to the other.
They tell the main device which team controls the zone which updates the counter.

The main goal of my project is to help him continue to develop the code and eventually make a website to sell it.
We will need a couple things.
We want to keep track of reviews, and sales.
From the final presentations, I also got the idea to keep track of suggestions like new gamemodes.
We will also need to find a way to push updates to customers.

Below is the ERD for the data we will need to store:
![ERD](ERD.png)
Here is the system design sketch:

Here is what I want the UI to look like:
![UI](ui.png)

My main goals are to
1. Refine the code and help my brother continue to build the battle brick.
1. Setup the infrastructure for the website using IAC so my brother can have it on his AWS account
1. Keep operational costs at a minimum by using Lambda functions for the backend and a free database option, and cloudformation for the frontend.
