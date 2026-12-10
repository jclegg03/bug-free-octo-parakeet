## Summary
I helped my brother build the code for his Battle Brick, a small box with buttons and a display that people can use to simulate video games during nerf wars.
I also started working on a website to help sell the Battle Brick.
![!TODO] Add more about what I did on the website

## Diagrams
Here is a final diagram of the database I made to store data:
![diagram](link)

The Brick also stores data like user settings, but it does so very simply using a struct and the arduino's limited persistent memory.

## Demo
Here is a demo:
[video](video.link)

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

## AI integration
My project doesn't integrate with AI yet.
If this gained a ton of traction, having AI summaries of reviews would be helpful so we know what people like/dislike.

## How I used AI to build
I used AI to help me build my front-end and backend faster.
I also used it to help me setup my infrastructure and guide me through deploying my db.


## Why this project is interesting to me
This project continues to be interesting because I want to help my brother, and I also really enjoy using the Battle Brick when we do nerf wars.
It is a ton of fun trying to defend teammates as they hold the button to keep the count down going.


Explanation of failover strategy, scaling, performance, authentication, concurrency (if applicable)
