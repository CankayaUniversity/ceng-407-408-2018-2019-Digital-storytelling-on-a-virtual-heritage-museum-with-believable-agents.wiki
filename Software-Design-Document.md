
ÇANKAYA UNIVERSITY




SOFTWARE DESIGN DOCUMENT

MUSEUM CORVUS: A Virtual Heritage Museum with Believable Agents Based on Turkish Horror Folklore


Hasan Saygın Dikbayır – 201511019
Utku Mert Değirmenci – 201411017
Oğulcan Merdivanlı – 201511041

Advisor: Mural YILMAZ, Dr. Instructor
Co-advisor: Ulaş GÜLEÇ, Lecturer









1.	INTRODUCTION


1.1	Purpose
The aim of the Software Design Development Document is to detail the architectural and system design of the project called the Cultural Museum. The concept of virtual museums enables an experience based on the heritage of different cultures. Folklore, folk tales, decors, myths and motifs are part of cultural heritage [1]. The scope of this project is the treatment of the cultural elements belonging to horror stories of Turkish culture with a virtual museum concept. These characters will come to life with the help of a story set in the virtual museum, and the characters will become more believable and passed to virtual environment by using dramatic elements of a game. Consequently, we revive this rich culture from its forgotten past and to allow people to interact with unique entities from the Turkish culture. In order to realize the project, a detailed research is conducted about the concepts of virtual museums and cultural heritage. The museums were examined by using similar techniques in different areas.
[1] Weibel, R. P., Grübel, J., Zhao, H., Thrash, T., Meloni, D., Hölscher, C., Schinazi, V. R. Virtual Reality Experiments with Physiological Measures. J. Vis. Exp. (138), e58318, doi:10.3791/58318 (2018).


1.2	Project Scope
Drawing on the fields of cultural heritage, this project aims to develop a computer game by contextualizing a virtual museum that is populated with virtual believable agents taken from Turkish horror folklore within the current field of game AI. In addition, it ultimately demonstrates how selected characters from Turkish horror folklore could adequately be simulated in a virtual museum that transmits cultural heritage in a digital medium. We are planning to conduct a case-based reasoning approach to simulate virtual agents’ roles for exploring cultural heritage. Virtual agents should be able to play different museum-based roles and ultimately interact with other role-based agents and some of which need to engage into interactions with human participants. This study proposes an interactive drama (i.e. a serious game) based-on believable agent in virtual heritage museum.


















1.3	Glossary
TERMS	DEFINITONS
UML Diagram	UML diagram A diagram represents the structure of an object-oriented software design
Virtual Museum
	A collection of digitally recorded images, sound files, text documents, and other data of historical, scientific, or cultural interest that are accessed through electronic media.( Marco Sampaolo, 2017)
Virtual Reality	A high- end user interface that involves real-time simulation and interaction through multiple sensorial channels. (Virtual and Augmented Reality Applications, Lucio Tommaso De Paolis)
NPC (Non-Player Characters)	Virtual agents controlled by the game, that interact with other NPCs, or with Player Characters controlled by humans.(Sabrina Campano ; Nicolas Sabouret, 2009)
Cultural Heritage	Traditional culture and ruled out all sort of things. (R. Kurin Museum International, 2004, UNESCO)
Believable Agents
Gannt Chart

Block Diagram


	Constructions that computational models of believable interact. (Thomas and Johnston 1981)
The graphical demonstration of project schedule with the end dates, finish dates elements of the project. (Investopedia 2017)
A diagram that illustrates the relation between components of the system
with shapes and lines (BusinessDictionary.com, 2017).

Table 1: Glossary


1.4	Overview of the Document


1.5	Motivation

Literature review had showed that people interested in virtual museums to learn about forgotten culture and feel realistic ambience of a real museum. In this project, we aimed to raise awareness about rich Turkish culture elements.

With the support of Portakal Technology, long forgotten rich Turkish vocal culture will be revived with the virtual museum that created along the needs and lack of  things  within the socio-cultural area. Advantages of virtual museum experience  are listed below:
•    Pieces that are too old or restricted can be exhibited through one-to-one models of each piece,
•    Creating a fictional ambience to let people to live that moments which are not written but precious along cultural structure,
•    Providing a isolated medium for researchers for their personal interests and different research topics,
•    Lowering the cost with the help of Virtual Relaity technology, while maintaining impressive experience,
•    Give opportunities to learn about folklore and horror stories to next generations,
•    Saving from time and cost with the tools and environments that created with simulation,
•    Providing a framework to further projects, while being first in the topic.

2.	ARCHITECTURE DESIGN

2.1	Simulation Design Approach

Agile software methods are the same as their essence, but they are divided into various sub-branches that differ in their processes. A popular one of these arms is the Scrum method (M. John). Scrum is an administrative model with very simple rules at first glance [2].( [2] Cohn, M. (2017). Scrum Methodology and Project Management. Mountain Goat Software. Available at: http://www.mountaingoatsoftware.com/agile/scrum Marco Sampaolo, The Educational Technology Journal - Virtual Museums, Mar 27, 2017. (Accessed 23.11.2018)) It is implemented for the management of complex software projects whose requirements are not explicitly specific, open to change. Scrum does not specify the steps to be followed in detail in the project and instead offers a flexible management with a few simple but important rules. Scrum requires teamwork so everyone must act together. It makes the release within time and with the minimal cost. Scrum development methodology divides project development time into parcels and sub-works. In the project development process, sub-works are completed within a certain period of time. These periods are called “sprint”. At the end of each sprint, the software product must appear to be available and applicable. 
	Ideal Scrum team must include Product Owner, Scrum Master, and Development team. Each member has its own tasks. Scrum describes this as a self-organizing and cross-functional team. For large enterprise projects, ideal team size should be 7 people. For smaller projects, team size should be 4 people (Jasper van der Hoek, 2017). 
 ![sprints-of -project](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure1-sprints-of-project.png)
Figure 1: Sprints of the Project
Sprints are small, iterative, cross-functional and important development cycles of the scrum methodology. Sprints show us which jobs will be finished during the time period created. The entire project process is divided into sprints to provide a short version release. The structure of the sprints are intended to minimize errors in the continuation of the project. Unlike traditional methods, the sprint structure is flexible. Because our project is comprehensive and requires a multi-disciplinary study, sprint provides a significant benefit. We planned the sprint design as four sprints as seen in the figure. We took care to keep the tasks distributed to the sprints at an optimal level throughout the project. As the needs of the project may vary in the ongoing processes, the usage of the traditional method will increase the cost due to changing requirements, so this method is not suitable for the project.  However, due to the reasons mentioned above we preferred to use agile methodologies in the project as the agile method minimizes the cost of changing requirements.
![scrum-board](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure2-scrum-board-with-tasks.png)
Figure 2: Scrum Board with Tasks
A scrum board (Fig. 2) was also used to organize and plan tasks in existing sprints. The tasks are written to the cards. Scrum boards are divided into three stages, which can be increased or decreased according to different projects. The stages in the project are “To Do”, “In Progress” and “Done" respectively. The "To Do" phase includes the definition of tasks according to their priority and the cards of defined tasks. "In Progress" phase represents the tasks currently being worked on. In the "Done" phase, successfully completed tasks are specified. These specified tasks are mentioned below.
•	Game Components Design
•	Environment and Believable Agents
•	Believability and Behaviors of Agents 
•	Testing
The Gantt Chart represented in Appendix A shows the time schedule of the project. It consists of two parts. The first part consists of research and documentation. Documentations contains literature review and also preparation of SRS and SDD documents. In addition, the preparation of the project's website is among the works to be done in this section. All the jobs in the first section cover approximately 90 days. The second part deals with the development of the project. It consists of 4 sprints. Each sprint covers a 21-day period. In the Sprints, Scrum development was accepted as the work scheduling method, and at the end of each sprint a period of time was used for the test.



2.1.1	Class Diagram

![class-diag](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure3-class-diagram.png)
Figure 3: Class Diagram
UML diagrams are a standard method for modelling and planning the system's software. Figure 3 above shows the UML diagram for Museum Corvus. The “MainGame” class is the main class that involves all systems. It has a direct connection to all other subsystems. “MainGame” class includes “Effects”, “Objects”, “Camera”, “AI”, and “Diary Achievement System” classes. The main class provides the connection between subclasses. The “Player” class represents users who use the system and it holds FPS player object that contains player and movement related components, such as the player’s capsule collider, rigidbody, and an audio source for sound effects like walking, player voices. The “Objects” class used for water zones and climbable objects and all apply forces or affect the player’s rigidbody velocity. The “Camera” class is used for FPS Camera object and its parent to all cameras used by the scene, including the main camera and the hand camera which is used for rendering hands on 2D canvas on the top of the main scene. The ”AI” class is used for the script controls most of the NPC’s behavior including movement speed, target aquisition, waypoint path patrolling, initialization and character animation. The “Effect” class holds several scripts which includes visual effects such as fade in and fade out or even transform. The “GUI” class is used for to display certain things to player such as inventory, main menu, diary progress panel. The “Item” class contains objects that gathered through game which may need to use further encounters. The “DiaryAchievementSystem” is used for track the progress of the player and make player drive through game for unique challanges. The “Menu” class holds the all menu related components of the game and it contains both main menu aspects and options tabs. The system performs a QTE between the player and the monster. If the player succeeds, the monster diary updates and the game continues with the next stage.

2.2	Architecture Design of Simulation

2.2.1	Progress Tracking

Summary: This game system can be used to keep track of the early achieved progresses. The player can access this system using an in-game item which is a diary.
Actor: Player
Precondition: The game must be started.
Basic Sequence:
I.	Player opens the diary.
II.	Player encounters with a screen full of information about the monsters in the game.
III.	Player perceives the undergoing progress from the screen.

2.2.2	Settings Menu

Summary : This system is used to make changes about the game. Player can use this menu to see and use alternative choices about in-game settings including audio and graphics etc. 
Actor: Player
Precondition: The game must be in a running state.
Basic Sequence:
I.	Player opens the settings menu using the button or the defined hotkey.
II.	Player encounters with a settings screen with panels dividing sections and buttons to change default settings.
III.	After making the changes, player must use Apply button to carry the new settings into effect.
IV.	Player presses Confirm button to exit the settings menu. If player does not apply the new changes, player exits the menu without changing the properties.

2.2.3	Game Page

Summary: This system covers all the playable parts. Player advances while making decisions and taking actions inside the story and tries to reach to the end.
Actor: Player
Precondition: The game must be in a running state.
Basic Sequence:
I.	Player spawns in a pre-defined location.
II.	Player can walk inside the environment freely and encounter & interact with NPC’s.
III.	The game makes player to make choices.
IV.	Story differs and evolves with each given choice.
V.	Player follows the story and solves the challanges to get to the end of the story.



 ![activity-diagram](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure4-activity-diagram.jpg)
Figure 4: Activity Diagram
The activity diagram in the Figure 4 indicates working system of the overall system. First, player should answer the questions of survey. The system then adjusts the story according to the answers given by the player. The player starts the game and encounters the NPCs set by the system and tries to find a useful tip. The player makes an event by using hints, and the user accesses a checkpoint if the event is considered valuable by the system. Then the system encounters the player with monsters.

2.2.4	Flow Chart

 ![flow-chart](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure5-flow-chart.png)
Figure 5: Flow Chart
In the Figure 5, flow of the game is illustrated with flowchart according to view of the player.






3.	USE CASE REALIZATIONS

 ![components-of-museum](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure6-components-of-museum.png)
         Figure 6: Components of Museum

3.1	Components of Museum

In the figure 4, designed components of the museum is demonstrated with a block diagram. The system consists of three main components, and each component has own sub-system.

3.1.1	GUI Design

GUI design provides interaction between the player and the system. It comprises main menu, In-Game Map Panel, Inventory Panel, Diary Progress Panel and Survey(Test) Window. First of all, the player encounters with main menu which is the start page of the system. In addition, players are able to change the default settings from the options menu. At the beginning of the game player encounters with a survey. Survey need to be filled by player in order to determine player’s psychology. Game starts as player finish the survey. Inside the game, there is an in-game panel which contains the inventory, map and diary progress panels. Inventory panel holds the items that player gathered throughout the game. In-game map panel shows player the game’s map. Diary progress panel holds the information about current progress of the player.

3.1.2	Environment Design

The game will contain different environment such as main story terrain and the museum lobby section. Main story will be experienced in the main map and player will interact with narrator and statues inside the museum lobby. The environments will contain non-player characters and object such as little girl as first encounter, villages, rivers, Erkebit, Çay Ninesi, Karakoncolos, Al Karısı etc.

3.1.3	Sound Design

Sound design gives the game it’s reality closeness as player needs to experience a unique living environment. According to main story, related sounds such as wind, fire, ambiance music, voice actings etc.

4.	ENVIRONMENT

4.1	Modelling Environment

This project will be developed by using Unity3D and its tools. In order to model realistic environment we will be using Autodesk Maya 2018 and Zbrush. Also project will contain some free assets from Unity’s Asset Store in order to develop the game faster.

![pre-alpha-game-footage](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/figure-7-pre-alpha-environment-sample.jpg) 
Figure 7: Pre-alpha Enviroment Sample

In the project, plan is to design different environments for the main story and museum lobby. One map will contain different themes for each horror character (Erkebit, Çay Ninesi, Karakoncolos, Al Karısı) and these environmental aspects will give the immersive historical experience about the myth and folk tales. 

 


























5.	REFERENCES

[1] Weibel, R. P., Grübel, J., Zhao, H., Thrash, T., Meloni, D., Hölscher, C., Schinazi, V. R. Virtual Reality Experiments with Physiological Measures. J. Vis. Exp. (138), e58318, doi:10.3791/58318 (2018).

[2] Cihan Yılmaz, Scrum Nedir?, 2018.

[3] Marco Sampaolo, The Educational Technology Journal - Virtual Museums, Mar 27, 2017.

[4] Sabrina Campano, Nicolas Sabouret A Socio-Emotional Model of Impoliteness For Non-Player Characters, 2009

[5] Thomas, F. & Johnston, O. Disney Animation: The Illusion of Life, Abbeville Press, New York, 1981.


































6.	APPENDICES

Appendix A:
 ![work-plan](https://github.com/CankayaUniversity/ceng-407-408-Digital-storytelling-on-a-virtual-heritage-museum-with-believable-agents/blob/master/appendix-a-workplan.png)
