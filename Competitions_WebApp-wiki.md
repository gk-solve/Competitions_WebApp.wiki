## Overview

This 3-tier web application developed in HTML/CSS/Javascript (Vue.js) using Node.js/Express REST APIs in the backend, displays and queries various sports competitions results: cycling, running and open-water swimming.

One of the objectives is to evaluate the different possible frontend frameworks (Vue.js vs Angular vs React.js) and backend frameworks (Node.js/Express vs Java/Spring Boot vs Python/FastAPI vs ASP.NET Core). Various evaluation criteria will be considered.

1) V0.1 is a prototype - a lightweight 3-tier monolith with:
     - a presentation layer coded in HTML, CSS, Javascript. No JS framework
     - a business logic layer, with JSON endpoints APIs written in PHP
     - a data layer made of a lightweight SQLite database
     - This version will run on a clustered server, executing SQLite and PHP.

2) V0.2 will be a shift to a more modern web app architecture (still in 3-tier):
     - a presentation layer coded in HTML, CSS, Javascript (React.js or Angular.js or Vue.js)
     - the business logic layer will include REST APIs instead of PHP JSON endpoints
     - the data layer will be migrated from SQLite to Azure SQL database
     - This more advanced version will run on a clustered server as well.

## Authors and contributors

| Topic | Sub-topic | Author/Contributor |
|---|---|---|
| Project management | JIRA | gk-solve |
| Project management | Versioning with Git | gk-solve |
| Functional design | | gk-solve |
| Technical architecture design | Pattern choice | gk-solve |
| Technical architecture design | Components and frameworks | gk-solve |
| Development | Code writing (HTML/CSS/JS + SQL DDL) | Claude Code |
| Development | Code comments | Claude Code |
| Development | Cloud services set up | - |
| Testing | Test environment set up | Claude Code |
| Testing | Tests execution | gk-solve |
| Documentation | README file | Claude Code + gk-solve |

## Screenshots

<img width="1049" height="613" alt="CompetitionsWebAppV02-Screenshot" src="https://github.com/user-attachments/assets/1c40b67b-b4a3-4b16-8004-893a51e55fec" />
