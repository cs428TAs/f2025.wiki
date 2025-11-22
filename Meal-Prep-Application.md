# Team Members
- Matthew Felker
- Josh Klingonsmith
- Tanner Reeve
- Andrew Tingey
- Ethan Wagstaff

# Status Reports
- [Status Report 1](https://byu-my.sharepoint.com/:x:/g/personal/jgklingo_byu_edu/EXe8UvMA63tEn2A6o33wJtcB7JTEItTq07e9Aa0cSPB1Bg?e=VozzFd)
- [Status Report 2](https://1drv.ms/x/c/de4f5fd052a4d0d2/EZk61lV01r1Mp7atLgCU9vgB9ZSGVHnQSgVZXICrpGCVkA)
- [Status Report 3](https://byu-my.sharepoint.com/:x:/g/personal/jgklingo_byu_edu/ETn3kRKgeqZDtoe3tskEztABVsO23YMp8zYKg0Jg8flAoA?e=PpwOk8)
- [Status Report 4](https://byu.box.com/s/nnflmr11vc3tg3f953aourm49s5rve7b)
- [Status Report 5](https://byu-my.sharepoint.com/:x:/g/personal/jgklingo_byu_edu/EVI_0FbdN8ZPvKYWSvU-uIUBD_v9tG8PhlTKq2rpwlKdAg?e=aP0XNV)
- [Status Report 6](https://byu-my.sharepoint.com/:x:/g/personal/jgklingo_byu_edu/EZZPE342BhhJoBvgT9-d9nsBL8Lcr3v2lsRaswjjMvvd1A?e=SERNB5)
- [Status Report 7](https://byu-my.sharepoint.com/:x:/g/personal/jgklingo_byu_edu/EaL8OK-SCwRHjdTD6WCNAnEBaRYosyl2l8BNLUTikLuVnA?e=3rCwzP)
- [Status Report 8](https://byu-my.sharepoint.com/:x:/g/personal/jgklingo_byu_edu/Efqnx86CLWFOnsaRFGayQ5MBi3FU7KQMFHHsNj9mXxmgig?e=qb0A2d)
- [Status Report 9](https://byu-my.sharepoint.com/:x:/g/personal/jgklingo_byu_edu/Ecdocu4GpNpAr0DiwKdKM3wB9sR3aDs1wWqewdxsUBMyrg?e=uxbgaq)

# Pitch
The idea is to build a Meal Prep Creator application that helps users discover recipes based on the ingredients they already have at home. Users would enter their available ingredients, and the app would suggest quality recipes that incorporate them.

# Features
For each recommendation, the app would:
* Display the full recipe
* Show all required ingredients, highlighting which ones the user already owns and which ones they still need to buy
* Provide a link to the original recipe source

## Other Proposed Features
Depending on timeline and scope of project these ideas could be included:
* Use AI to scan fridge/pantry to automatically load ingredients/groceries that the user already has
* Generate a list of cookable recipes based on what ingredients the user currently has
* Suggest a list of cookable recipes based on minimal new ingredients purchased
* Show macros and nutrition facts of the meal

This project would be fun, open-ended, and practical, offering users a way to reduce food waste, save money, and explore new meals.

# Implementation
Implementation deals are up to the creators of the project but I imagine it being built on a traditional stack (Linux, Apache, MySQL) with a React/JavaScript frontend and a Python backend. Recommendations could come from Pinterest API, AI or another tools I may not be thinking of.

# Deliverable 2: Org Chart & Roles

<img width="935" height="327" alt="CS 428 Org Chart" src="https://github.com/user-attachments/assets/341fd5c9-e20c-428d-9bd4-f3953bb39e8c" />

### Chief Architect (Tanner Reeve)
- Final word on design decisions
- Local database creation and standardization
- Manage main display framework and integration of pages

### Project Manager (Ethan Wagstaff)
- Manage communication between page developers and group
- Responsible for QA and Status Reports submissions
- Assist Chief Architect on design decision

### Full Stack/Calendar View (Josh Klingonsmith)
- Month/Week/Day view on Calendar screen
- Summary view of recipes on a selected day 
- Standard communication between planning screens

### Full Stack/Meal View (Matthew Felker)
- API Calls to load meals in menu screen
- Menu Browser screen and Menu Detail screen
- Standardize calls between other screens

### Full Stack/Grocery View (Andrew Tingey)
- Food I Have/Food To Buy lists and sorting
- Camera scan to API to auto load groceries 
- Standardize communication between other screens

### Research & Development/Tech Stack (Andrew Tingey)
- Decide, and create on initial repo/tech stack for mobile app
- Update and use current libraries
- Assist API call research

### Research & Development/External API (Ethan Wagstaff)
- Experiment and decide on best API for Generative AI features
- Decide best way to create menu items dynamically for users

# Deliverable 3: Requirements

### First demo (all with demo data)
- Home screen
- Grocery list screen
   - List of ingredients that you’ll need for your recipes
   - List of ingredients you currently have
- Calendar screen
   - Calendar with all of the recipes you’ve assigned dates
   - Contextual view at the bottom to show more info about the day you’ve selected
- Find Meals screen
   - Search for meals
   - Scrolling feature
   - Button to send ingredients to grocery list

### Second Demo:
- Replace demo data with local database access to persist data
   - Calendar displays the meals input on other pages
   - Grocery list saves the items you add and remembers if they are checked off or not
   - Find Meals screen saves past recipes you've added and allows you to make them again

### Final Demo:
- Call external APIs, especially for generative AI features
- Ability to favorite meals
- Feature to scan ingredients you have by uploading a photo of your pantry or fridge to generative AI
- Save nutrition facts of your recipes

### Out of Scope (Not Doing):
- Search/add recipes from the web
- Centralized backend (all data will be stored locally)
- User profiles/accounts

# Deliverable 4: Gantt and PERT Charts

- [Gantt Chart](https://docs.google.com/spreadsheets/d/16Quaj8VqcA0nt9qh4PZJ8xLNrBnHspo7wPGjt6feZMY/edit?usp=sharing)
- [PERT Chart](https://byu-my.sharepoint.com/:i:/g/personal/jgklingo_byu_edu/EUX_kQNHbJNKocrMge5yyPIBcmuc_ejOsukJCo0tN6T6kQ?e=oxOJlS)

# Deliverable 5: Architecture and Design Document
- [Architecture and Design Document](https://byu-my.sharepoint.com/:w:/g/personal/jgklingo_byu_edu/EV_q465Rn0pOoFQB7rFbdwgBv1te71EEBLhaB9dNoOlDQw?e=sixpHz)

# Deliverable 6: SQA Testing
- [SQA Testing](https://byu.box.com/s/vdbqrflqc7szr9rouit6er17jseg3ph3)