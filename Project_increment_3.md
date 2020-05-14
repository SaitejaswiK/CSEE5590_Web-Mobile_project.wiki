
## Group Information 

Team: 8 

## Team Members: 

Floyd Liam- 8

Koushik Katakam – 13

Saitejaswi Koppuravuri – 15


**Project Goals and Objective**

**_Motivation_**

Fitness and nutrition are the key factors that a human’s life is based on. In order to maintain a
healthy lifestyle every individual should take care of the food intake like no of calories they need to take
on daily basis, food intake based on age, time to be healthy. Our project aims on building an application
where the user gets the information based on the diet plan, they require.

**_Significance/Uniqueness_** 

There are many websites as of now providing the health tips for the user diet, diet to be followed
based on their BMI, but they lack in planning the user’s diet based on the number of calories, servings that
the user need to intake, provide weekly plan for their diet which would be the unique feature of the project.

_**Objective**_

The main objective of this project is to plan the diet for the user for the whole week based on
number of calories the user needs to take for the week, number of servings and all the details based on the
diet. Along with the diet plan, we would like to extend the project by calculating the BMI of the user and
displaying the nearby pharmacies.

**_System Features_** 

*  User can be able to login/ signup into the system if they are first time user. 

*  User will be provided with various login options like OAuth login, login with username and password. 

*  Suggesting the user the best diet in regular basis and even allowing the user to record his weight manually on regular basis.  
*  Navigating them to the nearest pharmacies. 

_**Architecture:**_

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/architecture.PNG)

_**Demo screens:**_

The wireframes of the increment 1 are as follows:

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/Demo_screen_1.png)

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/Demo_screen_2.png)

_**Improvement from the proposal stage**_

From the proposal we have implemented the following:
* Initially, we have implemented some of the draft about the project increment.

* For this increment we have implemented login feature for our application.

* We have implemented login using 3 methods namely social auth like Google, manual setup using email and login using phone number.

* We have also investigated on the API required for the project. So, finally we have come across 2 API’s required.

1. Spoonaccular API for diet plan

1. Places API for the doctors details


_**Login Implementation:**_

For logging in the user is given three options namely the Google sign in, manual user sign in, login using phone number.


_**Libraries Used / Dependencies:**_

*  Firebase Auth UI for social login.


When the user logs in the details are stored in Firebase hooked up to the project. And when the user opts to login to the application using phone number, an OTP is being sent to validate the mobile number. Unfortunately, this cannot be run on emulator but can be physically tested on a device.

_**Output Screens:**_

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/output_1.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/output_2.PNG)

When the user clicks on google signin, it asks the user to choose a google account and the manual setup takes the name and password and stores them in Firebase.

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/output_3.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/output_4.PNG)

When the user logs in, redirects to Home Screen which is to be designed for next increment.

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/output_5.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/output_6.PNG)

The storage in firebase is as follows:

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_1/Documentation/output_7.PNG)

_**Github link for the project:**_

https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project


_**Improvement from the increment-1 stage**_

We have worked on investigating the Better Doctor API for displaying the Doctors.

We have created a nav bar for all the features we are thinking to implement:

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_2/Documentation/Output_4.PNG)

**Diet plan:**

We have worked on providing a diet plan for the users based on number of calories they take. It's a weekly plan using spoonacular API. Here are the output screens

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_2/Documentation/Output_1.PNG)

When the user enters number of calories they wish to consume, it gives a weekly schedule of what to eat.

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_2/Documentation/Output_2.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_2/Documentation/Output_3.PNG)

**Calculating BMI**

We are also calculating the user's BMI(Body Mass Index).

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_2/Documentation/Output_5.PNG)

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_2/Documentation/Output_6.PNG)

_**Improvement from the increment-2 stage**_

We have worked on investigating the Better Doctor API for displaying the Doctors.

![](https://github.com/SaitejaswiK/CSEE5590_Web-Mobile_project/blob/master/Project_increment_3/Documentation/Output_7.PNG)


_**Contribution:**_

* Investigation about Better Doctor API and implementation: Floyd

* BMI Activity implementation and Investigation about spoonacular API: Koushik

* DIet plan implemantation: Saitejaswi.

**_Bibilography_**

https://www.healthdatamanagement.com/list/20-notable-apps-for-provider-organizations    
https://www.healthline.com/health/best-medication-reminders  
https://www.healthcare-informatics.com/article/six-toughest-policy-issues  
https://www.shape.com/weight-loss/tips-plans/7-day-diet-plan-weight-loss
https://www.womenshealthmag.com/weight-loss/a19934129/best-diet-plan-for-weight-loss/
https://developer.android.com/reference/android/support/design/widget/Snackbar
https://developer.android.com/reference
https://firebase.google.com/docs/android/setup



