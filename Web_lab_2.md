**Student Name: Liam Floyd**

**Class Id: 8**

**Student Name: Koushik Katakam**

**Class Id: 13**

**Student Name: Saitejaswi Koppuravuri**

**Class Id: 15**
***




**Objective:**

The main aim of the lab assignment is to focus on the technologies helpful for android programming which include android architecture, understanding the basics of android programming, RESTful services, different components of Android, integrating databases to android. This lab assignment includes two tasks namely,

1. _Design  a Student  portal using Android programming._

1. _Develop a chat application using Android programming._


**Languages/tech stack used:**

* Android Studio
* Firebase
* SQLite

**Task 1: Develop a Student Portal**

**Application Description:**

* The application begins on the login screen, where the user has the option to either input their username and password then follow the login button to login or to register if they don’t have an account.
* On the register page the user will input their username, password, first name, last name, favorite movie, and favorite book (used as example user data to display back to the user)
* All of the information is stored in a user database with SQLite. Each row represents a user and all of the above registration data corresponds to the columns of the database
* Upon successful sign-in the user is redirected to a page that displays back their first name, last name, favorite movie, and favorite book.

Output Screens:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/LoginApp/Output_1.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/LoginApp/Output_2.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/LoginApp/Output_3.PNG)



**Task 2: Develop a Chat Application**

**Application Description:**

* Initially, this application contains the login page where the user has to login into the application. Incase if the user uses this application for the first time they should register to access the application.
* All the details of the login and registration are stored into the database, for this we have used Firebase..
* On success register/ login the user reaches the main application, where it has three tabs, where the user can access their contacts in one tab, make a call from the application and also have a group chat.
* As a part of the requirements given in the lab, we have also used a speech to text API for sending a chat by the user.
* We have also implemented the profile information where the information related to the user has been displayed. 
* Along with the normal sign-in, we have also implemented the google sign-in option where in case if the user would like to sign-in using this method, the profile information is taken from the google account.
* We have also implemented the call feature where the user can make a call from the application itself.
* Two hardware features used in this application are Camera, Microphone.


**Steps followed to achieve:**

Login component:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/LoginActivity_Code.PNG)

Output Screens:

The Welcome Screen, sign-up and sign-in pages are as follows:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/Output_1.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/Output_2.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/Output_3.PNG)

**Tabs:**

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/tabs_code.PNG)

Output:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/Output_4.PNG)

**Chat Tab:**

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/chat_code.PNG)

**Contacts Tab:**

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/contacts_code.PNG)

Calls Tab:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/calls_code.PNG)

Output:

The output screens of the main application are:

As there are no calls that are made from the emulator, it showed an empty screen.

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/Output_5.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/Output_6.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/Output_7.PNG)

**Profile:**

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/profile_code.PNG)

Output Screen:

![](https://github.com/SaitejaswiK/CSEE5590_Web-MobileProgramming_Lab/blob/master/Lab%202/Documntation/ChatApp/Output_8.PNG)










