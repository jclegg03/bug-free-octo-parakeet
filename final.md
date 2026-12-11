## Summary
I helped my brother build the code for his Battle Brick, a small box with buttons and a display that people can use to simulate video games during nerf wars.
I also started working on a website to help sell the Battle Brick.
I was able to get through setting up supabase and configuring a backend to store reviews.
The frontend isn't deployed yet due to some issues with setting up a new AWS account for my brother.
We did buy the domain we want and have a cdn setup.
Github pages isn't free for private repos, so we can't host it there.

## Diagrams
Here is a final image of the database I made to store data:
![schema](schema.png)
It is currently only storing reviews and doesn't keep track of users.
In the future, I will add the users table so users are linked to their review and can only review once/product.

The Brick also stores data like user settings, but it does so very simply using a struct and the arduino's limited persistent memory.

## Demo
Here is a demo:
[video](video.mov)

## What I learned
### Terraform
I used terraform to manage the AWS API gateway and Lambda provisioning.
I became curious how large teams manage terrafrom since I always used --profile project so that things got deployed to the AWS account for this project, not my work one.
I learned that big teams usually end up configuring terraform so that individual devs have read access to AWS.
They usually will also have 2 CI roles.
One with read-only access to run terraform plan so the output can be reviewed.
Another with full access to create the resources once a pr gets merged in.
They will also usually lock the state so no one can modify it while the deployment is happening.
This prevents a race condition where 2 states overwrite each other and both deployments fail.

### Arduino
Although Arduino boards run on c++, they don't have full support for everything you might expect.
For example, simpler boards don't support vectors making it more difficult to manage lists.
What we do for the gamemode that requires a list of random numbers is just save each one individually.
This means we just create the 3 random numbers initially.

### Supabase edge vs AWS lambda
I was also interested in the difference between supabase's edge functions compared to lambdas.
I found that AWS has much higher limits.
They allow up to a million requests/month which is double supabase.
They also don't appear to cap you in how many functions you can create which allows for more endpoints.
AWS also allows much more time running your process.
Supabase is nice because it allows everything to be on the same stack, but AWS has the advantage of a higher free limit.
After a million requests, the cost is about the same.
Supabase also caps you at 10 edge functions.
AWS doesn't have a cap I could find.

### Credit Card handling
I looked into various options and landed on helcim.
I haven't wired this up yet because we aren't ready to sell quite yet, but I found their rates quite good and I also liked their model the most.
They take .5% and add the credit card company fee on top.
They also add $0.25/transaction.
Stripe also looks promising with their flat 2.9% + 30 cents.

## AI integration
My project doesn't integrate with AI yet.
If this gained a ton of traction, having AI summaries of reviews would be helpful so we know what people like/dislike.

## How I used AI to build
I used AI to help me build my front-end and backend faster.
I also used it to help me setup my infrastructure and guide me through deploying my db.
It was also super helpful for debugging some of the more difficult bugs with the Arduino code.
I also used it to grow my understanding of the technologies.
It helped me research APIs to bill customers and find free ways to host a website.


## Why this project is interesting to me
This project continues to be interesting because I want to help my brother, and I also really enjoy using the Battle Brick when we do nerf wars.
It is a ton of fun trying to defend teammates as they hold the button to keep the count down going.


Explanation of failover strategy, scaling, performance, authentication, concurrency (if applicable)
## Architechture
Currently, there is not much failover strategy.
I just assume all the APIs will work.
Scaling works just fine.
Lambdas provision more compute as requests increase.
The database I use will handle concurency just fine since it follows ACID.
The main performance concern is spinup time for lambdas.
It takes a few seconds for the first user after the lambdas are cleared from the cache.
This is something I could research more and try to find ways around.
Authentication doesn't exist yet.
If we end up doing credit card transactions, we will need to add it.
It will also be needed to ensure that each user can only review once.
We will need to consider when we make users log in and if a user has to enter credit card info to make an account.
We will aso want to decide if only confirmed buyers can review a product.
