## SPRINT GOALS
### SPRINT 1: 20/11 - 08/12
* Capture statistics on current perform
* Design evaluation criteria/dashboard for enhanced performance
* Configure environments to build and implement correctly
* Create store at data/store.json
* Create business logic for baseline config via init action e.g which instance of SS, how often data is cached (unless overwritten) 
* Stretched target: enhance init actions to dispatch schema actions

### SPRINT 2: 11/12 - 22/12
* Implement schema actions, read actions, getPost actions and error handling (draft)

### SPRINT 3: 25/12 - 05/01 (draft)
* Complete data layer build 
* Review UI / UX feedback 

### SPRINT 4: 08/01 - 19/01 (draft)
* Start integration of UI / UX components with data layer 

### SPRINT 5: 22/-01 - 02/02 (draft)
* Complete inegration of UI / UX component with data layer

### UAT and Handover: 05/02 - 09/02


## RACI 

Workstream | Company | Person | Dependancy 
--| -- | --| --|
Build | 27partners | Chris Lloyd | N/A 
Delivery | 27partners | Jess Robinson | N/A
UI / UX  business logic | 27partners | Jess Robinson | consult SG 
UI / UX wording | SG | Paul Hutchinson | in line with agreed logic 
Testing | SG | TBC | Based on agreed dates 
Client communications | SG | Paul Hutchinson | Regular updates from 27p 


## PROJECT DECISIONS

|  | Decisions | Agreed by / next step | Agreed on | Impact |
| -- | -- | -- |  -- | -- | 
|1 | Test resource to be provided by SG | Test script written by John Ely to be used | 20/11| high | 
|2 | All new code have a unit test coverage. Test-driven development so that all code runs through the library of tests every time. | All| 20/11 | high | 
|3 | Need a single point of contact within SG | Paul Hutching | 04/12 | low | 
|4 | How do we capture the definition of done and sign off based on no PM / PO resource | Jess to discuss internally | pending | medium | 
| 5 | Bi-monthly catch-up to 1) review progress (not shiny demo) 2) Recap /  close any product decisions 3) Agree goals for the next sprint 4) identify complex tasks 5) hold roles to account 6) Agree messages to client | All | In diary / ongoing | low |
| 6 | Use jest to create mocks & test sagas. | Ivan and Chris | 22/11 | Low |
| 7| No Web-Pac because no CSS or images | Ivan and Chris | 22/11 | Low |
| 8 | What is the trigger for offline? low bandwidth? | Chris / Leigh \ Adam | 20/12 | High & Pending | 
| 9 | Experience needs to be the same for mobile data and low wi-fi | Jess, Mark and James | 20/12 | Medium |
| 10 | UI / UX business logic has been defined as per separate wiki. Needs to be consistent flow and messaging. Copy will be defined by SG in new year | Jess, Mark, James | 20/12 | Medium | 






