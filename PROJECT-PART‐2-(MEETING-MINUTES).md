### **MEETING MINUTES :**   
Date: February 4, 2025, and February 11, 2025  
Time: 5:00 pm – 8:00 pm  
Location: NRE 2-001  
Topic: Project Part 2  
  
### **Attendees**
* 	Vaibhav Jain
* 	Divit Batra
* 	Jimi Lin
* 	Gurkaranvir Kaur
* 	Mekha George
* 	Songrao Fang
* 	Teaching Assistant (TA)

### Purpose:   
The purpose of these combined meetings was to plan and execute the tasks required for Project Part 2. This primarily included refining the product backlog, creating user interface mockups and storyboards, and performing initial object-oriented analysis through CRC cards.
  
### **TASK ALLOCATION:**  

For this part of the project our team was divided into two groups   
_Team A (Frontend, Storyboards, UI)_  
* 	Members: Mekha, Songrao, Jimi
* 	Focus:
    * 	Designing and prototyping the user interface.
    * 	Creating storyboards to illustrate user flows (e.g., login, mood recording, viewing mood history).
    * 	Mapping UI elements to corresponding user stories.
_Team B (Backlog, CRC, Wiki)_
* 	Members: Vaibhav, Divit, Gurkaranvir
* 	Focus:
    * 	Refining and finalizing the product backlog.
    * 	Estimating story points and assigning risk levels to each user story.
    * 	Building initial CRC (Class-Responsibility-Collaborator) cards for key classes.
    * 	Updating the GitHub Wiki with new information and meeting notes.
  
### DISCUSSION:  
  
Firstly the team went through the project details and then decided to divide the group into two parts where the discussion topics were :  
  
_Backlog Preparation_
* 	The partial user stories provided were converted into a refined product backlog.
* 	Each story was given a story point estimate and a risk level (Low, Medium, or High).
* 	The team agreed to prioritize approximately 40% of the backlog for completion by the Part 3 milestone.
_CRC Cards & Object-Oriented Analysis_
* 	Brainstormed key classes: User, MoodEvent, AuthManager, DataManager, UIController, etc.
* 	Discussed responsibilities and distributed the sub tasks 
* 	Decided to refine and finalize the CRC cards once the UI flow is locked in.
_Offline Functionality & Data Sync_
* 	A major area of complexity is offline add/edit/delete for mood events.
* 	Proposed a local cache (SQLite or local DB) that syncs with the server when the device reconnects.


### FRONT END MOCKUPS AND STORYBOARDS:
Team A (Mekha, Songrao, and Jimi) presented a draft of the core user interface using Figma:
* 	Login & Profile: Screens for creating or entering a unique username and optionally setting additional profile details.
* 	Mood Recording: A form for selecting an emotional state (e.g., anger, happiness), adding an optional reason (text or photo), specifying a social situation, and attaching an optional location.
* 	Mood History: A list of recorded moods displayed in reverse chronological order, with filtering options by time, emotion, or keyword.
* 	Following Feed: Displays mood events from participants that the user follows, subject to permission settings.
* 	Maps: Shows pinned mood events (either from the user’s own history or from followed users) if they have a location associated.
### ACTIONS:

_Backlog_
* 	Finalize user stories with acceptance criteria.
* 	Break down any large, complex stories into smaller tasks if necessary.
* 	Assign the appropriate GitHub Milestones (Part 3 vs. Part 4/Final).  
  
_UI Mockups_
* 	Incorporate feedback from the TA regarding simplicity and clarity.
* 	Ensure each interactive element in the mockups clearly corresponds to one or more user stories.  
  
_CRC Cards_
* 	Post an initial set of CRC cards on the Wiki, detailing the responsibilities and collaborators of each core class.
* 	Revisit and refine them after finalizing the UI flow.  
  
_Milestone Planning_
* 	Mark at least 40% of the backlog for completion by Part 3.
* 	Plan to show a working prototype of key features (e.g., mood recording, mood history) by that checkpoint.  
  
_Documentation & Wiki Updates_
* 	Team B (Vaibhav, Divit, Gurkaranvir) will keep the GitHub Wiki up to date.
* 	Consolidate these meeting minutes, the backlog, and the CRC information in one central location.

