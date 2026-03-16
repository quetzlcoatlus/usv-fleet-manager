# USV Fleet Management System

Full-stack SPA web application that resolves the need for handtracking in US Navy USV management

## Authors and Project-Wide Citations

### Authors

- Alexander Jones https://github.com/ayyjay97
- Alexander Lane https://github.com/quetzlcoatlus

### Citations

All code except for stored procedures is original. Citated in place. Unoriginal code was adapted and from Microsoft Copilot. Lessons from CS 340 OSU and their starter code informed many of the design decisions.

## Summary

We started the USV fleet manager project during Winter of 2026 to get hands-on experience with a full-stack web application and the process of designing a database. Meanwhile, this resolves a real-world administrative need to streamline hand-tracking of information that Alexander Jones recognized in the US Navy. We designed a set of components for means of documentation and implementation for this project:

- Documentation: (e.g. this document) created multiple documents as pdfs for presentation at various feedback steps. Each includes database outline, Entity Relationship diagram, Schema diagram, and sample data along with changes at each stage.
- Database: relationships, tables, and procedures for interacting with the database safely
- Data Definition Language, Data Manipulation Language and Programming Language (abbreviated) files: sourced by the database to aid replication and isolated development

### Some Key Major Design Changes:

- Developed the overview to include specific values to indicate scale and constraints as well as plain-english questions the application can answer 
- Relationships and tables were tweaked, i.e. changing the Many-to-Many relationship between Payloads and USVs to a Many-to-One relationship 
- Recognized need for an additional Priorities table for designating mission urgency 
Made usability changes on the frontend. Originally the frontend had an “add” form on the top of the page for each table. This was changed to be hidden until the user hits an “add” button to minimize screen clutter

### MERN like SPA with MySQL database implements CRUD
- Frontend: Single-Page-Application powered by React
- Backend: MySQL and MariaDB database, Express.js in controller as part of Model View Controller architecture, and Node.js for dependency management and development and deployment scripts

### Thoughts on AI Usage

From our experience, we learned that AI can be a valuable tool for reducing tedium and as a learning assistant. However, significant specification and verification steps are required to ensure correct behavior. Inputs, outputs, edge cases and constraints were defined in the prompt when used. AI was also used to write local tests to verify behavior. Citations are provided where it was used along with in the project README.md.

### Stretch WIP

- Add CrewMember edit feature to accommodate crew member data changes (e.g. rank promotions)
- Add filter to each page such that the rows in each table can be filtered logically by the data values

## Project Overview

The United States Navy currently owns an ever growing fleet of approximately 25 Unmanned Surface Vessels (USVs) ranging from small 24-foot reconnaissance craft to medium-sized autonomous vessels roughly 180 ft in length. All of these vessels are modular, meaning that they can be outfitted with one or many payloads or sensor packages. Payloads are either mounted on the back of the vessel or fixed to the mast and include sensors such as a sonar towed array, electronic warfare (EW) suites, and high definition optical sensors. 

Currently, the personnel assigned to each vessel and the payloads installed on them are all tracked by hand and usually there are many versions of the same file floating around, with minor or major differences. This database-driven website allows the commands in charge of USVs to have a centralized interface to track USV status (deployed, deployable, training, etc.), which of the 200 crew members are assigned to each vessel, and whether each crew member is qualified or not. Qualifications tracked are limited to USV Operator and USV Supervisor for this application, but could be expanded in the future with the limitless qualifications afforded to the US Navy. With 25 USVs capable of carrying anywhere from one to six payloads, commands can keep track of nearly 150 different mission packages in this database.

### Example questions that can be answered:

- Which deployable USVs currently have a sonar payload installed and a qualified operator assigned?
- Which USV is a particular crew member assigned to?
- When was a particular payload installed on its assigned USV?
- What USVs are currently deployed?
- Is the entire crew of a specified USV fully qualified to operate it?
- What is the vessel class for a USV with a given name?
- What USVs are currently assigned to a mission in a specific location (e.g., "Mediterranean Sea")?
- What is the priorityLevel and location of the mission assigned to a specific USV?

## Details of database

Additional details for project in Project-Part-6 PDF

## Screenshots of Project

![Project ERD](./images/erd.png)
![Project Schema](./images/schema.png)

![Sample Data Part 1](./images/sample-data-1.png)
![Sample Data Part 2](./images/sample-data-2.png)
![Sample Data Part 3](./images/sample-data-3.png)

### UI Screenshots

![UI Screenshots Part 1](./images/ui-screenshots-1.png)
![UI Screenshots Part 2](./images/ui-screenshots-2.png)
![UI Screenshots Part 3](./images/ui-screenshots-3.png)
![UI Screenshots Part 4](./images/ui-screenshots-4.png)
![UI Screenshots Part 5](./images/ui-screenshots-5.png)
![UI Screenshots Part 6](./images/ui-screenshots-6.png)
![UI Screenshots Part 7](./images/ui-screenshots-7.png)
![UI Screenshots Part 8](./images/ui-screenshots-8.png)
![UI Screenshots Part 9](./images/ui-screenshots-9.png)