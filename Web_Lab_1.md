**Student Name: Floyd Liam Conner**

**Class Id: 8**

**Student Name: Koushik Katakam**

**Class Id: 13**

**Student Name: Saitejaswi Koppuravuri**

**Class Id: 15**
***




**Objective:**

The main aim of the lab assignment is to focus on the technologies helpful for the web design which include HTML, CSS, JavaScript, Bootstrap, jQuery, Responsive Web Design (RWD),  various concepts of Angular, Nodejs, MongodB, ExpressJs.  This lab assignment includes three tasks namely,

1. _Design  a Massive Open Online Course (MOOC) portal._

1. _Develop a snake game using angular._

1. _Develop a search engine related to Google Knowledge Graph Search API._

**Languages/tech stack used:**

* Angular 
* Node.JS and npm 
* MLab 
* HTML CSS Bootstrap

**Task 1: Develop a MOOC application**

**Application Description:**

* Initially, this application contains the login page where the user has to login into the application. Incase if the user uses this application for the first time they should register to access the application.
* All the details of the login and registration are stored into the database, for this we have used Mlab.
* On success register/ login the user reaches to the dashboard, where the student has access to the enrolled courses. 
* There is also an explore courses feature where the user can feel free to explore out the courses available. 
* Each course is given a description and once if the user is interested in any of the non-registered courses they can enroll in the course. 
* Once the user enrolls in any of the new courses they can be able to see the new courses in the dashboard screen.
* On an additional note, we have added the view and update feature where all the values are updated in the database.

**Steps followed to achieve:**

_**Login Component:**_  

The login component is designed in such a way that it needs the username and password of the user. It validates if the username and password mismatch happens. The following code is responsible for the validation:

<image 1>

_**Output screen**_

<image 1>
<image 2>

_**Register Component:**_ 

The register component takes in the first name, last name, email, mobile number and password of the user. The validation is done if the username already exists.

The following code is responsible for the register validation:

<image 1>

_**Output screen**_

<image 1>
<image 2>

All the details are stored in the database. Here is the screenshot of the mlab where the user details are stored.

<image 1>

_**Dashboard:**_ 

The dashboard component is empty if the user is the first time user and all their courses appear once they are enrolled.

The code responsible for getting all the enrolled courses:

<image 1>

Output dashboard screen for the first time user: 

<image 1>

Dashboard after at least one course got enrolled.

<image 1>

The mlab screenshot before the course is enrolled:

<image 1>

The mlab screenshot after the course is enrolled:

<image 1>

_**Explore courses:**_ 

The explore courses component has all the different courses where the user can explore and enroll if any course he feels interested into. At present there are 6 courses we have added.

<image 1>

When the user clicks on the button explore, then they redirect to the info of the particular course. The individual screen is as follows.

<image 1>

When the user clicks on enroll, then they are considered to be enrolled and then it appears on their dashboard.

<image 1>

_**View/update profile:**_ The view/update component is used to update the profile of the user, on a constraint that they cannot change their email instead they can add additional email.

<image 1>

_**Output screen:**_
All the changes are updated to the database.

<image 1> 


**Task 3: Develop a search engine related to Google Knowledge Graph Search API**

**Application Description:**

* Initially, this application takes to the page where it has a single search bar, the user needs to type in the search related to the Google Knowledge Search API.  
* When the user hits an enter key, then the results for the particular search are obtained.

**Steps followed to achieve:**

A HTML file is written where it consists of the UI part.

<image 1>

A javascript file where the validations are done. It also contains the API call and it returns a JSON response which is parsed back into the HTML to display.

<image 1>

For this to happen we need to get the API keys where we need to create a google developers account and create a project.

<image 1>

Enable the Google Knowledge Search API credentials for the project created.

<image 1>

The output for the application is as follows:

<image 1>

When a user types in the related search and hits enter the following result is displayed.

<image 1>

It also has the more info button where it takes to the respective web page.

<image 1>











