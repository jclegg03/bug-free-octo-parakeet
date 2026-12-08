# bug-free-octo-parakeet
| Date | What|  Hours |
| ------------- | ---| ------------- |
| 11/17 | initial creation  | 0 |


I will work with my brother to deploy a website for him to market and hopefully sell his battle brick.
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

The main goal of my project is to help my brother create a website to sell his product.
We will need a couple things.
We want to keep track of reviews, and sales.

Below is the ERD for the data we will need to store:
![ERD](ERD.png)
Here is the system design sketch:

Here is what I want the UI to look like:
![UI](ui.png)

My main goals are to
1. Setup the infrastructure for the website using IAC so my brother can have it on his AWS account
2. Keep operational costs at a minimum by using Lambda functions for the backend and a free database option, and cloudformation for the frontend.

My plans for each day up until the 10th:

- [x] Dec 2: make designs and turn in initial design assignment
- [x] Dec 3: Setup supabase db free tier
- [ ] Dec 4: Start backend to query db securely
- [ ] Dec 5: Finish backend
- [ ] Dec 6: Start frontend
- [ ] Dec 7: Finish frontend
- [ ] Dec 8: Setup IAC and deploy
- [ ] Dec 9: Test app e2e
- [ ] Dec 10: Make adjustments based on feedback
