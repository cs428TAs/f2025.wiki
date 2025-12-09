
# Rate My Bowl

*Rest in That Room*™

<!--## Pitch

Everyone has been through the pain of having to use a subpar restroom. It always goes the same way: I walk in, have one look at the bathroom, and think "Dang, I should have gone somewhere else. But what's the point? I'm already here". But NO MORE! Now, with this app, and the help of all who contribute ratings, I will finally be able to rest in that room.-->

## Summary of features

Rate, review, and discover public restrooms on the go! Will allow you to pan around on a map and see all the available restrooms, each displaying their average rating, out of 5 stars. You will also be able to add a restroom to the map, or add a review to an existing one. You will be able to report the following information in each review:

- Overall cleanliness (out of 5 stars)
- Toilet paper quality (out of 5 stars)
- Number of toilets in the restroom (tentative name "bowl counter"?)
- Notes about the restroom (text)
- Maybe - filter map results by user-specified criteria

In addition, the following general information will be gathered about each restroom, and asked alongside the reviewing process:

- Type of sink (automatic with a sensor or manual with knobs)
- Hand-drying options (air blower, paper towel, or both)

## Team

1. **Ethan Alvey**
2. **Ryan Brinton**
3. **Preston Corless**
4. **Keaton Folsom**
5. **Jisu Song**
6. **Ethan Wait**

## Organization Chart

![OrgChart](https://i.imgur.com/cPb7gcT.png)

## Roles

For the sake of initial simplicity (and to allow team members to fill specific niches as the project progresses), we have defined three roles in our organization. In the future, as project requirements and individual interests are better understood, the roles are subject to change and further specialization.

Project Manager (Ryan Brinton)
* Breaks work into tasks, sets priorities, and manages timelines
* Oversees communication between teams
* Receives status reporting from team members
* Final word on ensuring product quality

Chief Architect (Preston Corless)
* Responsible for overall design of system
* Defines system structure, technology choices, and coding guidelines
* Provides and maintains system architecture diagrams 
* Communicates with Product Manager and development teams

Full-Stack Engineers (Ethan Alvey, Keaton Folsom, Jisu Song, Ethan Wait)
* Build end-to-end software features across front and back ends
* Design and maintain databases and APIs
* Engage in local/dev testing (unit tests, integration testing, etc.) to ensure quality of created code
* Communicate with Product Manager, Chief Architect, and amongst themselves to ensure conceptual integrity of written code and overall product

## Project Deliverables
[Project Requirements](https://docs.google.com/document/d/1Nzwp-pNC_9AKAJPyUWR06WVOGO6hs4-zt4UMhz7UPik/edit?usp=sharing)<br>
[PERT Chart](https://drive.google.com/file/d/1AtcM1isCAik8Gb4DHm88H7pnrZ60tzJy/view?usp=sharing)<br>
[Gantt Chart - PDF](https://drive.google.com/file/d/1GBJty6HDLWi-26onpJAqJtAPFe19tXQN/view?usp=sharing)<br>
[Gantt Chart - Interactive (download file, then open at https://www.onlinegantt.com/#/gantt)](https://drive.google.com/file/d/1B2leHp45X_gH2tvgb-rP4cRWtOUVgUzt/view?usp=sharing)<br>
[Architecture Design Document](https://docs.google.com/document/d/1L3bJ8pGhQPyelcij_8AozptQp-8dGKfsxh_5itKBpbw/edit?usp=sharing)<br>
[Test Plan & SQA Document](https://docs.google.com/document/d/18om4-CyDtWrDQ7X8Fgrl_0Gkbihq-eES-cb16Dn9vMo/edit?usp=sharing)<br>

## Status Reports

1. [Status Report (9/20 - 9/26)](https://docs.google.com/spreadsheets/d/1MbQhfSD61lQx29Dy6MuQkEpORndf-6p5/edit?usp=drive_link&ouid=101870812871049585462&rtpof=true&sd=true)
2. [Status Report (9/27 - 10/3)](https://docs.google.com/spreadsheets/d/1oQh0u-9dSoY0JM3qxWaMJBVM8OvJFN4X/edit?usp=drive_link&ouid=101870812871049585462&rtpof=true&sd=true)
3. [Status Report (10/4 - 10/10)](https://docs.google.com/spreadsheets/d/1eQkNWrw95C6b2hSTpIvKpwKG-Atd9yWp/edit?usp=sharing&ouid=101870812871049585462&rtpof=true&sd=true)
4. [Status Report (10/11 - 10/17)](https://docs.google.com/spreadsheets/d/1OT8a5ZTc7U48NBy6p9u2Fnq0PK6ZxzUr/edit?usp=sharing&ouid=101870812871049585462&rtpof=true&sd=true)
5. [Status Report (10/18 - 10/24)](https://docs.google.com/spreadsheets/d/1MGW_JdC854DSTwD6ucbLBgOL1ef38RvV/edit?usp=sharing&ouid=101870812871049585462&rtpof=true&sd=true)
6. [Status Report (10/25 - 10/31)](https://docs.google.com/spreadsheets/d/1kZFiW5zNVy1-d1oZmKbfKSPqyuKwR7im/edit?usp=sharing&ouid=101870812871049585462&rtpof=true&sd=true)
7. [Status Report (11/1 - 11/7)](https://docs.google.com/spreadsheets/d/1nC-DffTHcxw7djO0w_8v9PTRc6dWOJEg/edit?usp=sharing&ouid=101870812871049585462&rtpof=true&sd=true)
8. [Status Report (11/8 - 11/14)](https://docs.google.com/spreadsheets/d/1xLJnw7Yxu1KtdZhXZW1w7Zt_GsCww16s/edit?usp=sharing&ouid=101870812871049585462&rtpof=true&sd=true)
9. [Status Report (11/15 - 11/21)](https://docs.google.com/spreadsheets/d/1RylCllPC3EMrJiCWP64081nTfXuknt3s/edit?usp=sharing&ouid=101870812871049585462&rtpof=true&sd=true)
10. [Status Report (11/22 - 12/8)](https://docs.google.com/spreadsheets/d/16A5-7Tj-BLTYdRUK6wq0cHPIdjdS5Fkf/edit?usp=sharing&ouid=101870812871049585462&rtpof=true&sd=true)

## Potential Implementation

Keep it simple. Use [Flutter](https://flutter.dev) to develop the frontend, and [Firebase](https://firebase.google.com/) for the backend. This instantly unlocks mobile, web, and potentially desktop as target platforms. Flutter has amazing libraries already for displaying a map with custom widgets on it and for authenticating with Google Firebase, which I imagine would normally be the largest sources of friction in such a project.

Idea by [Preston Corless](https://github.com/pgattic)
