
# ÇANKAYA UNIVERSITY

## Software Requirements Specification

### A Virtual Heritage Museum with Believable Agents Based on Turkish Horror Folklore

**Hasan Saygın Dikbayır – 201511019**
**Utku Mert Değirmenci – 201411017**
**Oğulcan Merdivanlı – 201511041**

**Advisor: Murat YILMAZ, Assist. Prof. Dr.**
**Co-advisor: Ulaş GÜLEÇ, Specialist**

**09.11.2018**


### Table of Contents
1.	INTRODUCTION	2

1.1	Purpose of This Document	2

1.2	Project Scope	2

2.	OVERALL DESCRIPTION	3

3.	REQUIREMENTS SPECIFICATION	6

3.1. External Interface Requirements	6

3.1.1. User Interfaces	6

3.1.2. Hardware Interface Requirements	6

3.1.3. Software Interfaces	6

3.1.4. Communications interfaces	6

3.2. Functional Requirements	6

3.2.1. Main Menu Use Cases	6

3.2.2. Settings Window Use Cases	8

3.2.3. In-game Use Cases	9

3.3. Performance Requirements	11

3.4.1. Portability	11

3.4.2. Performance	11

3.4.3. Usability	11

3.4.4. Maintainability	11

3.4.5. Security Requirement	11

4.	REFERENCES	12



## 1.	INTRODUCTION
The concept of virtual museums enables an experience based on the heritage of different cultures. Folklore, folk tales, decors, myths and motifs are part of cultural heritage [1]. The scope of this project is the treatment of the cultural elements belonging to horror stories of Turkish culture with a virtual museum concept. These characters will come to life with the help of a story set in the virtual museum, and the characters will become more believable and passed to virtual environment by using dramatic elements of a game. Consequently, we revive this rich culture from its forgotten past and to allow people to interact with unique entities from the Turkish culture. In order to realize the project, a detailed research is conducted about the concepts of virtual museums and cultural heritage. The museums were examined by using similar techniques in different areas. 

Within the context of this work, firstly, we review the concept and requirements of the virtual museum. Next, we investigate the concept of cultural heritage with the virtual museum concept.  Concurrently, the necessary information was given about the necessity of the notion of “Believable Agents” in the project and its contribution to make the museum fully alive. Last but not least, references to this information have been specified.

###  1.1	Purpose of This Document
The purpose of this document is to plan and record the processes in the operation of the project. Processes in this project are divided as sections. The functional and non-functional requirements and system features of this project are clearly specified in this document.
###  1.2	Project Scope
Drawing on the fields of cultural heritage, this project aims to develop a computer game by contextualizing a virtual museum that is populated with virtual believable agents taken from Turkish horror folklore within the current field of game AI. In addition, it ultimately demonstrates how selected characters from Turkish horror folklore could adequately be simulated in a virtual museum that transmits cultural heritage in a digital medium. We are planning to conduct a case-based reasoning approach to simulate virtual agents’ roles for exploring cultural heritage. Virtual agents should be able to play different museum-based roles and ultimately interact with other role-based agents and some of which need to engage into interactions with human participants. This study proposes an interactive drama (i.e. a serious game) based-on believable agent in virtual heritage museum.









###  1.3	Glossary

Stakeholder:    Any person who is a contibutor of this project.

Virtual Museum:    A collection of digitally recorded images, sound files, text documents, and other data of historical, scientific, or cultural interest that are accessed through electronic media.( Marco Sampaolo, 2017)

Virtual Reality: 	A high- end user interface that involves real-time simulation and interaction through multiple sensorial channels. (Virtual and Augmented Reality Applications, Lucio Tommaso De Paolis)

NPC (Non-Player Characters):	Virtual agents controlled by the game, that interact with other NPCs, or with Player Characters controlled by humans.(Sabrina Campano ; Nicolas Sabouret, 2009)

Cultural Heritage:	Traditional culture and ruled out all sort of things. (R. Kurin Museum International, 2004, UNESCO)

Believable Agents:	Constructions that computational models of believable interact. (Thomas and Johnston 1981)


## 2.	OVERALL DESCRIPTION

###  2.1	Product Perspective

The virtual museum project, which features the elements of Turkish horror culture, aims to revive the forgotten or non-written Turkish culture and teach it to the future generations. At the end of this project, this culture will be revitalized and raise awareness about the non-written Turkish culture.

###  2.1.1	Development Methodologies

Agile software methods are the same as their essence, but they are divided into various sub-branches that differ in their processes. A popular one of these arms is the Scrum method (M. John). Scrum is an administrative model with very simple rules at first glance [2]. It is implemented for the management of complex software projects whose requirements are not explicitly specific, open to change. Scrum does not specify the steps to be followed in detail in the project and instead offers a flexible management with a few simple but important rules. Scrum requires teamwork so everyone must act together. It makes the release within time and with the minimal cost. Scrum development methodology divides project development time into parcels and sub-works. In the project development process, sub-works are completed within a certain period of time. These periods are called “sprint”. At the end of each sprint, the software product must appear to be available and applicable. 

Ideal Scrum team must include Product Owner, Scrum Master, and Development team. Each member has its own tasks. Scrum describes this as a self-organizing and cross-functional team. For large enterprise projects, ideal team size should be 7 people. For smaller projects, team size should be 4 people (Jasper van der Hoek, 2017). 

 ![Figure 1: Sprints of the Project](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure1-sprints-of-project.png)
_Figure 1: Sprints of the Project_

Sprints are small, iterative, cross-functional and important development cycles of the scrum methodology. Sprints show us which jobs will be finished during the time period created. The entire project process is divided into sprints to provide a short version release. The structure of the sprints are intended to minimize errors in the continuation of the project. Unlike traditional methods, the sprint structure is flexible. Because our project is comprehensive and requires a multi-disciplinary study, sprint provides a significant benefit. We planned the sprint design as four sprints as seen in the figure. We took care to keep the tasks distributed to the sprints at an optimal level throughout the project. As the needs of the project may vary in the ongoing processes, the usage of the traditional method will increase the cost due to changing requirements, so this method is not suitable for the project.  However, due to the reasons mentioned above we preferred to use agile methodologies in the project as the agile method minimizes the cost of changing requirements.

 ![Figure 2: Scrum Board with Tasks](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure2-scrum-board-with-tasks.png)
				_Figure 2: Scrum Board with Tasks_

A scrum board (Fig. 2) was also used to organize and plan tasks in existing sprints. The tasks are written to the cards. Scrum boards are divided into three stages, which can be increased or decreased according to different projects. The stages in the project are “To Do”, “In Progress” and “Done" respectively. The "To Do" phase includes the definition of tasks according to their priority and the cards of defined tasks. "In Progress" phase represents the tasks currently being worked on. In the "Done" phase, successfully completed tasks are specified. These specified tasks are mentioned below.
•	Game Components Design
•	Environment and Believable Agents
•	Believability and Behaviours of Agents
•	Testing

###  2.2	User Characteristics

###  2.2.1	Player
•	Player must have a basic knowledge about VR and its tools’ usage.
•	Player must not have a heart condition.
•	Player should be immune to anxiety and eppilepsy problems which may be caused by loudness and screen change.
•	Player must be at least 15 years old or higher.



## 3.	REQUIREMENTS SPECIFICATION  
 
###  3.1. External Interface Requirements 
###  3.1.1. User Interfaces   

The user interface will be competible with Virtual Reality Headsets and PC(Windows OS).
###  3.1.2. Hardware Interface Requirements	
For HTC Vive;
GPU: Nvidia GeForce GTX 970, AMD Radeon R9 290 equivalent or better.
CPU: Intel i5-4590, AMD FX 8350 equivalent or better.
RAM: 4 GB or more.
Video Output: HDMI 1.4, DisplayPort 1.2 or newer.
USB Port: 1x USB 2.0 or better port.
Operating System: Windows 7 SP1, Windows 8.1 or later, Windows 10.
For Oculus;
GPU: Nvidia GeForce GTX 1070, AMD Radeon RX 580 equivalent or better.
CPU: Intel i5-6700, AMD First generation Rizen5 equivalent or better.
RAM: 8 GB or more.
Video Output: HDMI 1.4, DisplayPort 1.2 or newer.
USB Port: 1x USB 2.0 or better port.
Operating System: Windows 10. 
###  3.1.3. Software Interfaces 
  There are no external requirements for software interface. 
###  3.1.4. Communications interfaces 
   There are no external requirements for communication interfaces.
###  3.2. Functional Requirements 
###  3.2.1. Main Menu Use Cases
### Use Cases
•	Create new game
•	Load game
•	Open settings
•	View credits
•	Exit from game

Diagram:
![Figure 3: Main Menu Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure3-main-menu-use-case-diagram.png)
_Figure 3: Main Menu Use Case Diagram_

###  Brief Description

The use case diagram of main menu diagram is shown in Figure 3. Player can use the “Create new game”, “Load game”, “Open settings”, “View credits” and “Exit from game” functions in the main menu. As player opens the game, he/she will encounter with the main menu. Player can create a new game by simply pressing the “New Game” button. If a game has already created before, they can load their previous progress via “Load Game” button. Settings can be changed by pressing the “Settings” button. “Exit” button will close the game and return them to desktop.

### Exemplary Scenario
When the player first opens the game, he will encounter the main menu screen. First, the player makes the desired changes by entering the settings menu. If the player is going to play the game for the first time, it starts a new game. The player encounters the loading screen. After the loading screen, the game begins. The player interacts with various objects in the game and tries to understand the story set in the game. Player makes investigations to solve the mystery with respect to the information that player obtained. The player saves the game in order not to lose their progress. To do this, player interacts with the object specified in the game.

After some progress, player quits the game. When player wants to play the game again, player loads the game file that saved before.

As a result of the information that player has acquired, the player reveals the creatures hidden in the museum. Exposed creatures take their place in the exhibition.

###  3.2.2. Settings Window Use Cases
###  Use Cases
•	Video Settings
i)	Change shadow preferences
ii)	Change resolution preferences
iii)	Change graphics quality

•	Audio Settings
i)	Adjust master volume
ii)	Adjust environment volume
iii)	Adjust music volume

•	Apply changed settings
•	Confirm changed settings
•	Cancel changed settings
Diagram: 
![Figure 4: Settings Window Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure4-settings-window-use-case-diagram.png)
_Figure 4: Settings Window Use Case Diagram_


###  Brief Description

The use case diagram of settings window is shown in Figure 4. Player can change the “Audio Settings”, “Video Settings” in different tabs respectively. In audio settings tab users are allowed to change different volume settings. “Adjust master volume” function can be used for changing overall volume level of the game by shifting along the volume slider. “Adjust environment volume” function can be used for changing only environmental sounds. “Adjust music volume” function can be used for changing background music of the game. In video settings tab users are allowed to change video settings. “Change shadow preferences” setting is used to change the shadow quality with three options of low, medium and high, also users are able to switch off/on the shadow feature. “Change resolution preferences” setting ables players to run the game on different screen resolution sizes. There are options available gathered from worldwide statistics. In that manner, “1920x1080”, “1366x768”, “1280x800”, “1440x900”, “1280x1024”, “1600x900”, “1024x768”, “1680x1050” and “1920x1200” resolution sizes are available. “Change graphics quality” setting ables player to choose desired graphics quality among 3 options low, medium and high. Graphics quality changes scales the shaders, texture quality, particle animations, reflections automatically. There is no option to change them one by one.

###  3.2.3. In-game Use Cases
###  Use Cases
•	Move along environment
•	Interact with objects
•	Interact with NPC’s
i)	View dialogue options
ii)	Choose response
iii)	End dialogue

•	Open in-game menu
i)	Resume the game
ii)	Open settings window
iii)	Return to main menu
iv)	Exit to desktop

•	Open inventory
i)	View collected items
ii)	Use collected items
iii)	Close inventory

•	Open progress diary
•	Rotate camera

 ![Figure 5: In-game Features Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure5-ingame-features-use-case-diagram.png)
_Figure 5: In-game Features Use Case Diagram_


###  Brief Description

The use case diagram of in-game features is shown in Figure 5. Players are able to experience in-game mechanics like “Move along environment”, “Interact with objects”, “Interact with NPC’s”, “Open in-game menu”, “Open progress diary”, “Open inventory” and “Rotate camera”. “Move along environment” feature provides the walking function and ables players to move around the corridors of the museum. “Interact with objects” feature is used to make interactions with objects inside the museum. For example, reading a tablet, inspecting an exhibition and picking up items. “Interact with NPC’s” feature ables player to interact with NPC’s inside the museum, in our case, believable agents. Interacting with agents gives player the opportunity to talk with agents by “View dialogue options” feature.  They can use the “Choose a response” feature to reply in the dialogue. If players want to end the dialogue they can use the option “End Dialogue”. “Open in-game menu” feature can be accessed by pressing the pre-defined button on the VR controller. In in-game menu, there are 4 options to choose. “Resume the game” feature takes player back to game. “Open settings window” feature ables player to change settings while in-game. It simply opens up the settings window that we mentioned in part 3.3.2 Settings Window Use Cases. “Return to main menu” feature ables player to return to main menu that we mentioned in part 3.3.1 Main Menu Use Cases. “Exit to desktop” feature closes the game and takes player back to their desktop. “Open progress diary” feature is used to view progression in the game. It includes some information like unlocked monsters, their drawings, stories. Information will be blurred if player has not discovered the information in the museum. “Open inventory” feature is used for viewing collected items and using them. Items collected inside the museum will be stored in the player’s inventory. Player can close the inventory with “Close inventory” feature by pressing pre-defined controller button. “Rotate camera” feature ables player to look around to environment by rotating their head while VR headtset is on.

###  3.3. Performance Requirements
•	The virtual museum will be created by using Unity 3D. Therefore, version of Unity 3D 2018 or higher versions must be supported. Operating system must be Windows 10 for Oculus, if you are playing the game with HTC Vive, Windows 7 or higher is required.
###  3.4.1. Portability
•	The project does not need equipment other than the basic equipment. (mentioned in the document) This situation increases the portability of the project.
•	The project to be developed with Unity 3D can be transferred to different platforms. Therefore, it provides advantages for portability to different platforms.
###  3.4.2. Performance
•	In this project actions has consequences. The player can not see the consequences of that action before decide.
•	The player needs some clues to solve the mystries. These clues cannot be obtained unless specific actions occur.
•	The player needs to draw from NPC’s behavior.
###  3.4.3. Usability
•	The project does not include complex hardware components. Thus, the installation and configuration of the project is simple as long as the required system requirements (mentioned in the documentation) are met.
###  3.4.4. Maintainability
•	New features, add-ons and improvements can be made for the system with emerging technology. For this reason, object-oriented programming will be used to make changes, minimize maintenance costs and make improvements.
###  3.4.5. Security Requirement
Since the project is done on VR, it contains some requirements. These requirements for the player:
•	Should not have epilepsy, heart disease or migraine.
•	Must be at least 15 years old.
•	Should be mentally strong.



## 4.	REFERENCES
[1] Weibel, R. P., Grübel, J., Zhao, H., Thrash, T., Meloni, D., Hölscher, C., Schinazi, V. R. Virtual Reality Experiments with Physiological Measures. J. Vis. Exp. (138), e58318, doi:10.3791/58318 (2018).

[2] Cohn, M. (2017). Scrum Methodology and Project Management. Mountain Goat Software. Available at: http://www.mountaingoatsoftware.com/agile/scrum Marco Sampaolo, The Educational Technology Journal - Virtual Museums, Mar 27, 2017. (Accessed 23.11.2018)

[4] Sabrina Campano, Nicolas Sabouret A Socio-Emotional Model of Impoliteness For Non-Player Characters, 2009

[5] Thomas, F. & Johnston, O. Disney Animation: The Illusion of Life, Abbeville Press, New York, 1981.

