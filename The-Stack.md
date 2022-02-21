1. <a href="#Website frontEnd">FrontEnd</a>
1. <a href="#Middleware">Middleware</a>
1. <a href="#hardware">Hardware</a>
1. <a href="#backEnd">BackEnd</a>
1. <a href="#testing">Testing Framework</a>

<a name="Website frontEnd" />

## Website FRONT-END: CSS3, HTML5, JavaScript, & jQuery

![](https://i.pinimg.com/originals/68/38/43/683843d451f6eabfa2eb14f6d50a9b7a.jpg)

We are using the industry standard of HTML / CSS / JavaScript. HTML is our skeleton, CSS is our skin, and JavaScript is our muscle.

![](https://logoeps.com/wp-content/uploads/2011/08/jquery-logo.jpg)

We are using jQuery for HTML document traversing, event handling, animating, and Ajax interactions for rapid web development. jQuery is however not a language, but well written JavaScript code.

<a name="Middleware" />

## Middleware: MySQL, PHP, Small amount of Python

![](http://www.tangleskills.com/wp-content/uploads/pm.png)

On a raspberry pi we are hosting a MySQL database for holding all of the data on the ids for the parking lots and then with push and view PHP files. Using push.php to update the server from the backend using a python script push.py. Using view.php to pull the parking spot information from the database middleware using an ajax call in locations.js to get a json data structure from the database.

<a name="hardware" />

## HARDWARE: Raspberry Pi
![](https://www.raspberrypi.org/app/uploads/2017/06/Powered-by-Raspberry-Pi-Logo_Outline-Colour-Screen-500x153.png)

Raspberry Pi's are quite powerful hardware and supply a good base for many applications. We intend to use one Raspberry Pi's as a web server, to receive data and update our website with this new information. Also we intend to use a second raspberry pi as a platform for our camera to send data to our web server after camera subtraction has been preformed. 

<a name="backEnd"/>

## BACKEND: Python, CV2
![](http://1.bp.blogspot.com/-QSMSic3f_j8/TbwFSb4fJAI/AAAAAAAAAKk/zMNELOGe1_E/s1600/logoweblarge640_480.png)

We are using Python and Open CV as our back end for our camera. We are using OpenCV because it is a library of functions mainly aimed at real-time computer vision. We are using Canny Edge Detection to determine if a space is available or taken.

<a name="testing" />

## Testing Frameworks:
![](https://www.cypress.io/img/logo-dark.4e8064a6.png)

We Used Cypress, a Javascript End to End testing framework as our FrontEnd testing framework, for writing and automating UI tests.

![](http://coreyms.com/wp-content/uploads/2017/08/Python-Unit-Testing.png)

We are using Python's build in testing framework Unit Test. we are using it to test Coverage and unit testing for our Back End.