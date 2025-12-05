# Point and Click Escape Room Game


 # Background
There are probably thousands of point and click escape games online, but it would be fun to build a simple version as a team. For those who are unfamiliar, this type of game is a simple logic game where players are in "rooms" and need to gather items (such as keys or tools), solve logic puzzles, and figure out how to escape.

I envision the game being very simple as far as graphics go (unless anyone really wanted to go for some hard core graphics). The game would need to track a user's inventory and the state of the game (which room a user is in, what part of that room have been "solved", etc.). Ideally, the user would also be able to sign in and save their progress, as well.

I am not sure which technologies would be most useful for a project like this, so any suggestions are welcome!



# Organization Chart
<img width="1320" height="1117" alt="Blank diagram" src="https://github.com/user-attachments/assets/ff2b134e-5945-49b5-93d7-8d3c5e2acda8" />


| Role                         | Responsibilities                                  | Authority                                | Communication & Reporting                                    |
|------------------------------|--------------------------------------------------|------------------------------------------|--------------------------------------------------------------|
| **Human Experience Steward** | • Design & implement UI components <br> • Ensure smooth user experience | • Decide how to implement Chief Architect’s UI decisions | • Communicates with Chief Architect <br> • Reports to Project Manager |
| **High Priest of Data Utilization** | • Architect PostgreSQL database <br> • Provide API for frontend | • Decide database structure & query optimization | • Coordinate with Maker of Things <br> • Communicate with Chief Architect <br> • Report to Project Manager |
| **Maker of Things**          | • Backend deliverables (DB code, gameplay)        | • Deliverables approved by CTO (Merica)  | • Work with High Priest of Data Utilization (Ethan)          |
| **Chief Architect, QA**      | • Ensure bug-free software <br> • Answer design questions across teams | • Oversee design quality & implementation | • Liaison for cross-team software design                     |
| **Project Manager**          | • Coordinate backend & frontend work <br> • Produce game assets <br> • Approve completed tasks & ensure standards <br> • Provide updates to leadership | • Approve completed tasks before advancing | • Primary link between teams & leadership <br> • Provide regular updates |



# Team Members
* Nathan Lunceford
* Ethan Moreno
* Jordan Parr
* Merica Rowley
* Jonah Thurston

# Status Reports
[Status Report 1](https://docs.google.com/spreadsheets/d/1p0SnX71_FVFpNAMuyTYlVQfHFVkZXdfJ6mjc03wPu3c/edit?usp=sharing)

[Status Report 2](https://docs.google.com/spreadsheets/d/1PVWYhEBo_PbSLdntr1MT0NLfJdJLkaWf2qk5tzoggs0/edit?usp=sharing)

[Status Report 3](https://docs.google.com/spreadsheets/d/1aLTAnCqj-NV2nyrKIXjxPc6cw2wTTWbm2nvDQK8JnIk/edit?usp=sharing)

[Status Report 4](https://docs.google.com/spreadsheets/d/15mVfnPQ73EwkFRzfbA5iD30aliUhhQ_AvIBY0BYzEtc/edit?usp=sharing)

[Status Report 5](https://docs.google.com/spreadsheets/d/1SNTiDswjUY5W7zjjDnSanwKv_FAckdfy9-49Cx7LlNk/edit?gid=0#gid=0)

[Status Report 6](https://docs.google.com/spreadsheets/d/1xg07AAtiu_RxxTa02Zed-Q6gpBYn8eoalh-54k4Twag/edit?usp=sharing)

[Status Report 7](https://docs.google.com/spreadsheets/d/1uCv3o4_7qcveUU7_bYnkfvmcBhD1c14KfDk_lg-yZMs/edit?usp=sharing)

[Status Report 8](https://docs.google.com/spreadsheets/d/1_NEZsbqV6rRi3nLogkhROJLT8aWhWDPAc79vBEdgHWw/edit?usp=sharing)

[Status Report 9](https://docs.google.com/spreadsheets/d/1-thflp4S6T9a0l-BQxqi2lOjwHu_FnUH_fCeCmwbgJE/edit?usp=sharing)

[Status Report 10](https://docs.google.com/spreadsheets/d/17vi_jv18QXAr-_cMnDhLixvZWhoawodhBsvthI4JmLc/edit?usp=sharing)

# Requirements
### Prototype Demo Features (10/27):
* Screen artwork completed
* Save state table created in database
* Auth table created in database
* Screen rendering on front end is up and running

### Work-in-progress Demo Features (11/27):
* At least two screens set up and logic working
* App published to internet, deployed, and accessible by URL
* Users can save their game and reload the game by logging back in with their username and password
* Users can create an account with a username and password
* Inventory is stored in the database (as part of save state)
* World state (how screens look at certain times) is stored in the database

### Final Demo Features (12/08):
* Display a screen with interactable objects
* Each screen links to other screens
* Interactable objects affect world state and inventory
* Testing has >80% line coverage
* Game has a beginning, middle, and end (it is a working game)

### Features this app will **not** have:
* Does not work on mobile
* No sliding puzzles
* Not 3D
* No sound (unless we really want later)
* No multiplayer

# PERT Chart
[PERT Chart](https://drive.google.com/file/d/119PFloFfxUG6jnAXNPTv8lClsYSNEJo7/view?usp=sharing)

 # Gantt Chart
[Gantt Chart](https://docs.google.com/spreadsheets/d/17zfl6Ov2kzdMuItgdno5p03FKrxTtHOTYYQgjtc3h4g/edit?usp=drive_link)

# Architecture and Design Document
[Architecture and Design Document](https://docs.google.com/document/d/1biC8rqbbD9ZcWtOGXZBKyyCbSejvLJ1CKr2jpUwtnqo/edit?tab=t.0#heading=h.b27100ufgwkv)

# Testing/SQA Plan
[Testing and SQA Plan](https://docs.google.com/document/d/1-pGpZ5C-5T2dOxCIK5nWWiFHDmX9oTDU_cOVkOyqOfc/edit?tab=t.0)
