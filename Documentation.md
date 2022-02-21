1. <a href="#introduction">Introduction</a>
1. <a href="#characteristics">Software characteristics</a>
3. <a href="#requirements">Software requirements</a>
4. <a href="#uml">UML Diagrams</a>
5. <a href="#test">Testing</a>


<a name="introduction"/>

## 1 Introduction
Found in this section is an overview and description of the document along with a table of terms used in throughout the document along with their definitions.

### 1.1 Purpose
This document provides a thorough description of the Parking Detection System (PDS). Below, sections 2 and 3, provide a more in-depth description of the system.

### 1.2 Terms Used

![](https://s9.postimg.cc/rd5d0pkyn/table_Pi.png)

<a name="characteristics"/>

## 2 System characteristics

### 2.1 System Overview
The Parking Simulation System is intended to allow for easy management of large parking lots and provide users with a visual representation of them in order to simplify and expedite the parking process.

### 2.3 System Functionality
The PDS uses an Arducam (OV5647) to detect available and unavailable parking spaces. Images obtained from the camera along with specific information about the location of each parking space will be processed by a Raspberry Pi 3 to determine if a parking space is available or unavailable. This information will then be forwarded to a web application which, in turn, will graphically display the parking lot to the user by utilizing a Google API.

![](https://s31.postimg.cc/ljqwxbd4b/Screen_Shot_2018-05-07_at_12.13.11_PM.png)
###### Figure 1-Communication Flow 

### 2.4 System Constraints
Following are constraints to which the system is limited:
* The camera must be positioned in the right location with respect to the vehicles to ensure proper readings.
* Objects, other than vehicles, that are inside a parking space may give an incorrect 'isOpen' status.
* Coordinates for all parking spaces must be predefined.
* The list of parking spaces must be provided in a .json file.
* Internet connection must be available to the Pi.
* Users must have internet connection when accessing the application.

<a name="requirements"/>

## 3 System requirements
This section lists all of the system's functional and non functional requirements including a description, rational, and dependency (if applicable).

#### 3.1.1 Functional requirement 1

**FID: FR1**<br/>
Name: Take an Image<br/>
DESC: The system must continuously take an image of the parking lot.<br/>
RAT: To use the image as reference.
#### 3.1.2 Functional requirement 2

**FID: FR2**<br/>
Name: Load image<br/>
DESC: In order too be able to detect the parking space, an image of the parking lot must be loaded.<br/>
RAT: In order to use the system.<br/>
DEP: FR1
#### 3.1.3 Functional requirement 3

**FID: FR3**<br/>
Name: Resize Image<br/>
DESC: The image must be resized in order to be displayed properly. Default resizing size is 720 X 540.<br/>
RAT: In order to properly view the show image window.<br/>
DEP: FR2
#### 3.1.4 Functional requirement 4

**FID: FR4**<br/>
Name: Extract parking space list<br/>
DESC: The file containing the parking spaces (.json file) must be opened and its contents must be extracted.<br/>
#### 3.1.5 Functional requirement 5

**FID: FR5**<br/>
Name: Create parking spaces<br/>
DESC: Using the parking space list, the system must generate instances of a parking space with its appropriate coordinates, space number, lot number, general ID, and taken status.<br/>
RAT: In order to accurately determine where each parking space is located.<br/>
DEP: FR4
#### 3.1.6 Functional requirement 6

**FID: FR6**<br/>
Name: Create polygons<br/>
DESC: Polygons must be created based on coordinates provided for each parking space.<br/>
RAT: In order to display polygons over each parking space.<br/>
DEP: FR5
#### 3.1.7 Functional requirement 7

**FID: FR7**<br/>
Name: Detect edges<br/>
DESC: For each parking space in parking list, the edges must be detected.<br/>
RAT: In order to determine the area that must be examined for each parking space.<br/>
DEP: FR5
#### 3.1.8 Functional requirement 8

**FID: FR8**<br/>
Name: Set parking<br/>
DESC: Each parking space's isOpen attribute must be set to either true or false (open or taken).<br/>
DEP: FR7
#### 3.1.9 Functional requirement 9

**FID: FR9**<br/>
Name: Check parking<br/>
DESC: For all parking spaces in the parking list, the system must determine if a parking space is available or unavailable.
RAT: In order to determine if a parking space is empty or in use.<br/>
DEP: FR8
#### 3.1.10 Functional requirement 10

**FID: FR10**<br/>
Name: Push to front-end.<br/>
DESC: Parking spaces space, lot, genId, and isOpen attributes must be pushed to the front-end.
RAT: In order to determine if a parking space is empty or in use.<br/>
DEP: FR9

<a name="uml"/>

## 4 UML Diagrams
#### 4.1 Sequence Diagram

![](https://s31.postimg.cc/dvtux77az/cs152_seq.png)

#### 4.1 Class Diagram

![](https://s31.postimg.cc/nx49aq7cb/Screen_Shot_2018-05-07_at_10.37.23_AM.png)

<a name="test"/>

## 1 Tests
![](https://s31.postimg.cc/ezjjdb20r/tests_cs152_project.png)