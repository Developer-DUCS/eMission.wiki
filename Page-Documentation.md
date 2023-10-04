## Splash Screen & Login
**Layout Description**
* The home page consists of 4 primary sections. First is the Header, which holds the Hamburger Menu for page navigation. Next is the Profile Section. This will contain a profile picture, as well as rank status. The profile picture will function as a button to the profile / setting page, and the rank will lead to the leaderboard or challenge page. Then we have the progress section. this will contain a graphic with a visual showing current progress to the next rank. This section will also have a small round button that will open the option to select the form of emission input (manual or GPS, future options of electric, flight and package tracking. Finally, we have the bottom Navigation Bar. This has 3 buttons that lead to the Settings Page, the Home Page, and the Leaderboards Page.

**Linked Connections**
* The Home Page will have the profile button to lead to a profile area, and the rank will lead to either the leaderboards or challenges page. The small round widget will link to the drive input page (or pages for additional inputs pending addition.
## Home Page

**Layout Description**
* The home page consists of 4 primary sections. First is the Header, which holds the Hamburger Menu for page navigation. Next is the Profile Section. This will contain a profile picture, as well as rank status. The profile picture will function as a button to the profile / setting page, and the rank will lead to the leaderboard or challenge page. Then we have the progress section. this will contain a graphic with a visual showing current progress to the next rank. This section will also have a small round button that will open the option to select the form of emission input (manual or GPS, future options of electric, flight and package tracking. Finally, we have the bottom Navigation Bar. This has 3 buttons that lead to the Settings Page, the Home Page, and the Leaderboards Page.

**Linked Connections**
* The Home Page will have the profile button to lead to a profile area, and the rank will lead to either the leaderboards or challenges page. The small round widget will link to the drive input page (or pages for additional inputs pending addition.

## Drive Button Page

**Layout Description**
* The Drive Button page is the feature of the app in which the user can start and stop a drive to automatically track their drive. A large button is utilized so that the user can easily hit the button and be less distracted during their drive. The goal is for the page to continue running in the background, or if they keep the app open, and that the drive stops when they hit stop. In the initial UI design, there is a timer to track how long the drive has been. However as we develop this page we may remove this feature and rely on GPS data instead, so we can accurately track how many miles they have driven. 

**Linked Connections**
* There is bottom app bar that leads to home, leaderboards, and settings, as well as a header with a hamburger menu that links to other pages stored in the menu.

## Challenges Page

**Layout Description**

* The Challenge Pages are responsible for showcasing the current challenges the user is engaged with. These challenges are organized by their duration, point values, and a description of the challenge details. Each will include a checkbox that can be marked to signify a complete challenge. Much like several of the other pages in the application, there is a FAB (floating action button) that will take the user to the _Drive Button Page_. 

**Linked Connections**

* Hamburger Menu
  * Opens a right window-pane that includes several options for the user. (located in the top navigation bar)
* Segmented Button
  * This button will take the user to a similar Challenges Page that specifically lists completed/past challenges. 
  * When challenges are checked as completed, they stay on the main challenge page until it is closed/opened again. 
* Drive Button FAB
  * takes the user to the _Drive Button Page_ where the user can start a drive. 

**Application Prototype**
|_Current Challenges Page_| _Past Challenges Page_ |
|:------------------:|:------------------------:|
|<img src="https://github.com/Developer-DUCS/eMission/assets/78006078/2659f04c-e2bc-4bee-a339-67a9b8589693" alt="current_challenges_page" width="200" height="400"/>|<img src="https://github.com/Developer-DUCS/eMission/assets/78006078/02eaccec-7681-45c0-b649-28c6c3f34cd9" alt="past_challenges_page" width="200" height="400"/>|


## Settings Page
**Layout Description**
* "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum."

**Linked Connections**
* "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. 


**Application Prototype**
|_Settings Page_|_About Page_|
|:------------------:| :----: | 
|<img src="https://github.com/Developer-DUCS/eMission/assets/78006078/fdc9181f-4872-4789-a164-119650b6393d" alt="carbon_report_page" width="200" height="400"/>|



## Carbon Report Page

**Layout Description**

* The Carbon Report page is responsible for displaying the user's drive information (miles, etc) and the carbon calculation after the drive is over. The page will be opened once the drive button is closed. It will need information from API calls to make calculations. The page structure consists of a card/container in the center of page where all the information is displayed. Beneath this container is a button that allows users to screenshot their report and possible share it with other users or members of their challenge group.

**Linked Connections**

* Hamburger Menu
  * The hamburger menu (drawer) is the primary way of getting to this page. Users need only press the section labeled _Reports_ and they will be taken to the Carbon Report Page.
* Drive button Page
  * When the user's Drive is over and their time is revealed to them, they should be prompted to view their report. 


**Application Prototype**
|_Carbon Report Page_| 
|:------------------:|
|<img src="https://github.com/Developer-DUCS/eMission/assets/78006078/fdc9181f-4872-4789-a164-119650b6393d" alt="carbon_report_page" width="200" height="400"/>|




## Leaderboard Page
**Layout Description**
* "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum."

**Linked Connections**
* "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. 


## Manual Drive Input Page
**Layout Description**
* "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum."

**Linked Connections**
* "Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. 