# Team Members
- Ethan Wagstaff
- Matthew Felker
- Andrew Tingey
- Josh Klingonsmith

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

# Org Chart & Roles

<img width="1870" height="654" alt="CS 428 Org Chart" src="https://github.com/user-attachments/assets/341fd5c9-e20c-428d-9bd4-f3953bb39e8c" />

### Chief Architect (Tanner Reeve)
- Final word on design decisions
- Database creation and standardization
- Integration management between pages

### Project Manager (Ethan Wagstaff)
- Manage Communication between pages and group
- Responsible for QA and Status Reports submissions
- Assist chief architect on design decision

### Full Stack/Calendar View (Josh Klingonsmith)
- Month/Week/Day view creation of Calendar screen
- Summary of details from selection of calendar
- Standard communication between planning screens

### Full Stack/Meal View (Matthew Felker)
- API Calls to load meals in menu screen
- Menu Browse screen and Menu Detail screen
- Standardize calls between other screens

### Full Stack/Grocery View (Andrew Tingey)
- Food I Have/Food to buy lists and sorting
- Camera scan to API to auto load groceries 
- Standardize communication between other screens

### Research & Development/Tech Stack (Andrew Tingey)
- Decide, and create on initial repo/tech stack for mobile app
- Update and use current libraries
- Assist API call research

### Research & Development/External API (Ethan Wagstaff)
- Experiment and decide on best API call for Generative AI
- Decide best way to load menu items dynamically for users
- 