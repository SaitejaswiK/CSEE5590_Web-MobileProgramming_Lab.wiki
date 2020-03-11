**Student Name: Liam Floyd**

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

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/login_component.PNG)

_**Output screen**_

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/login.PNG)

Validation:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/login_validation.PNG)

_**Register Component:**_ 

The register component takes in the first name, last name, email, mobile number and password of the user. The validation is done if the username already exists.

The following code is responsible for the register validation:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/register_component.PNG)

_**Output screen**_

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/register.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/register_validation.PNG)

All the details are stored in the database. Here is the screenshot of the mlab where the user details are stored.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/mlab.PNG)

_**Dashboard:**_ 

The dashboard component is empty if the user is the first time user and all their courses appear once they are enrolled.

The code responsible for getting all the enrolled courses:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/home_component.PNG)

Output dashboard screen for the first time user: 

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/dashboard.PNG)

Dashboard after at least one course got enrolled.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/dashboard_after.PNG)

The mlab screenshot before the course is enrolled:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/before_courses_mlab.PNG)

The mlab screenshot after the course is enrolled:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/after_courses_mlab.PNG)

_**Explore courses:**_ 

The explore courses component has all the different courses where the user can explore and enroll if any course he feels interested into. At present there are 6 courses we have added.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/Explore_courses.PNG)

When the user clicks on the button explore, then they redirect to the info of the particular course. The individual screen is as follows.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/about_course.PNG)

When the user clicks on enroll, then they are considered to be enrolled and then it appears on their dashboard.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/web_component.PNG)

_**View/update profile:**_ The view/update component is used to update the profile of the user, on a constraint that they cannot change their email instead they can add additional email.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/profile_component.PNG)

_**Output screen:**_
All the changes are updated to the database.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/MOOC/profileupdate.PNG)

**Task 2: Snake Game in Angular**

**Application Description:**
Create a basic Snake game in Angular
*The snake is made of a head and body, the player controls the head and the body follows
*A piece of food randomly spawns on the board 
*When the Snake head passes over the food, it “eats” it, growing one block longer
*If the snake collides with the wall the game is over
*If the snake collides with itself the game is over
*The game continues until the snake collides with itself or the wall


**Steps followed to achieve:**

A HTML file to house the divs creating the grid and start button

![](https://i.imgur.com/nRZ3o0b.png)

Styling to render the game space

![](https://i.imgur.com/zvmtuuY.png)

Initial variable setups, laying out the controls to map keyCodes to WASD and colors to reflect game items

![](https://i.imgur.com/tsSnMDU.png)

Code to record keyboard input and move the snake head based on WASD

![](https://i.imgur.com/d5NsdJj.png)

Code to update colors on the game board to reflect the snake and the snake’s logical location

![](https://i.imgur.com/UjPGwlq.png)

Functions to handle food interaction and collision 

![](https://i.imgur.com/vq16La1.png)

Functions to handle game over and when the game is running

![](https://i.imgur.com/Wjyv6rs.png)


**Task 3: Develop a search engine related to Google Knowledge Graph Search API**

**Application Description:**

* Initially, this application takes to the page where it has a single search bar, the user needs to type in the search related to the Google Knowledge Search API.  
* When the user hits an enter key, then the results for the particular search are obtained.

**Steps followed to achieve:**

A HTML file is written where it consists of the UI part.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/Knowledge_search_api/api_html.PNG)

A javascript file where the validations are done. It also contains the API call and it returns a JSON response which is parsed back into the HTML to display.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/Knowledge_search_api/api_js.PNG)

For this to happen we need to get the API keys where we need to create a google developers account and create a project.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/Knowledge_search_api/project_creation.PNG)

Enable the Google Knowledge Search API credentials for the project created.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/Knowledge_search_api/project_credentials.PNG)

The output for the application is as follows:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/Knowledge_search_api/output_1.PNG)

When a user types in the related search and hits enter the following result is displayed.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/Knowledge_search_api/output_2.PNG)

It also has the more info button where it takes to the respective web page.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Documentation/Knowledge_search_api/output_3.PNG)

[Video Link](https://drive.google.com/open?id=1XFqXo6lWUiyT2XKVAylBEkMMk0zF5rpQ)











