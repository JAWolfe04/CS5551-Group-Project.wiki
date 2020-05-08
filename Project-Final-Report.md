## Motivation 
With about 2/3 of Americans being overweight or obese, obesity is a major health concern in the US.1 Obesity leads to many other health complications that account for most deaths in the US.1 A good diet is the basis of a healthy life and weight reduction.2 Maintaining a good diet can be difficult and tracking the nutritional data of the foods consumed can be a large task. 
 
## Significance of Project 
This application simplifies the process of tracking your consumed foods by keeping the data of the calories consumed through a mobile device or web browser. Users will be able to use voice recognition technology to input the information about the consumed foods. The application then retrieves the nutritional information of those foods and stores it in a cloud server. 
 
## Scope of Project 
·   	The project will utilize existing food databases to interpret the input meals 
·   	The project will utilize a voice recognition API to interpret input 
·   	Data will be stored to each individual account on a cloud database 
·   	Personal identifying information will not be collected 
·   	Users will not be able to access another user’s information 
·   	Each user will have a unique account 
·   	Recommendations will not be provided 
·   	The system will not support adding new food items 
 
## Objectives of Project 
Calorie control is not so much about restricting your diet as it is about considering your food options and keep up with your health meter. However here is a list of project objectives: 
1- Watch your calorie consumption. 
2- You are making better choices with this app. 
3- Simply, it's a free app. 
 
## Features 
·   	Individual account to store nutritional data 
·   	Input a food name and amount then retrieve its nutritional info 
·   	Display amount of usage (daily/monthly/annul). 
·   	Input information by voice (voice recognition) 
·   	Display nutritional information of an account in an easy to understand graph 

## Stretch Goals
·   	Determine user BMI and caloric requirement
·   	Compare recommended daily allowance for the individual to their consumption 
·   	Provide support for pediatric accounts 
·   	Ability to add custom food information 

## Target Audience
NutriApp is usable for all genders, all ages and every nationality users and supports only English language. Also it’s Hybrid app (web app + phone app).

## Implementation
here is a list of used tech and platforms;
* MySQL.
* ExpressJS.
* Angular 8.
* NodeJS.
* Ionic.
* WebStorm.
* Adobe Photoshop


### Detail Design of Features
## Wireframe
![Structure Diagram](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Interface%20Actions.png)

## State Diagram
![Site Map](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/LucidCharts/CS5551%20Project%20State%20Diagram.png)

## Class Diagram
![Class diagram](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/ClassDiagram.JPG)

##User Functions: 
* Login Page;
* Register
* Recover password
* Login
* Logout
* Remember me

##Home Page;
* Update user info
* Get a summary
* Get recommendations
* Find restaurant nearby

##Food Page;
* Search for food
* Add food
* Create food 'manually'
* Add food by picture
* Delete food
* Scan a barcode

##Exercise Page;
* Search for an exercise
* Add exercise
* Create exercise
* Delete exercise


### User Stories & Use Case
<table>
  <tr>
    <th>Story ID</th>
    <th>Theme</th>
    <th>As a/an</th>
    <th>I want to...</th>
    <th>so that...</th>
    <th>Priority</th>
  </tr>
  <tr>
    <td>1</td>
    <td>Login</td>
    <td>Unregistered User</td>
    <td>create an account</td>
    <td>I can access user content</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>2</td>
    <td>Login</td>
    <td>Unregistered User</td>
    <td>create an account through Facebook</td>
    <td>I can let facebook handle my login</td>
    <td>Low</td>
  </tr>
  <tr>
    <td>3</td>
    <td>Login</td>
    <td>Registered User</td>
    <td>reset my password</td>
    <td>I can  access my account</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>4</td>
    <td>Login</td>
    <td>Registered User</td>
    <td>set my account to remember my login </td>
    <td>I do not need to login everytime</td>
    <td>Medium</td>
  </tr>
  <tr>
    <td>5</td>
    <td>Profile</td>
    <td>Registered User</td>
    <td>review my personal information</td>
    <td>I can verify correctness</td>
    <td>High</td>
  </tr>
  <tr>
    <td>6</td>
    <td>Profile</td>
    <td>Registered User</td>
    <td>change my allergies</td>
    <td>I can avoid foods I am allergic</td>
    <td>High</td>
  </tr>
  <tr>
    <td>7</td>
    <td>Profile</td>
    <td>Registered User</td>
    <td>change my weight</td>
    <td>I can get correct estimates</td>
    <td>High</td>
  </tr>
  <tr>
    <td>8</td>
    <td>Profile</td>
    <td>Registered User</td>
    <td>change my height</td>
    <td>I can get correct estimates</td>
    <td>Medium</td>
  </tr>
  <tr>
    <td>9</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>scan a barcode</td>
    <td>I can add a food</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>10</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>take a picture of my food</td>
    <td>I can identify the food so I can add it</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>11</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>manually enter the food I ate</td>
    <td>I can add a food</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>12</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>review the foods I ate today</td>
    <td>I can verify correctness</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>13</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>review the foods I ate on a specific date</td>
    <td>I can verify correctness</td>
    <td>Medium</td>
  </tr>
  <tr>
    <td>14</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>remove a food I ate today</td>
    <td>I can correct the foods I ate</td>
    <td>High</td>
  </tr>
  <tr>
    <td>15</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>add a food to a specific day</td>
    <td>I can fill the system with info I have</td>
    <td>Medium</td>
  </tr>
  <tr>
    <td>16</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>create a new food item</td>
    <td>I can add a custom food</td>
    <td>Low</td>
  </tr>
  <tr>
    <td>17</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>remove a food to a specific day</td>
    <td>I can fill the system with info I have</td>
    <td>Low</td>
  </tr>
  <tr>
    <td>18</td>
    <td>Food</td>
    <td>Registered User</td>
    <td>get a warning about allergies</td>
    <td>I can avoid the food</td>
    <td>High</td>
  </tr>
  <tr>
    <td>19</td>
    <td>Exercise</td>
    <td>Registered User</td>
    <td>review exercise I did today</td>
    <td>I can verify correctness</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>20</td>
    <td>Exercise</td>
    <td>Registered User</td>
    <td>review exercise I did on a specific date</td>
    <td>I can fill the system with info I have</td>
    <td>Medium</td>
  </tr>
  <tr>
    <td>21</td>
    <td>Exercise</td>
    <td>Registered User</td>
    <td>create an exercise routine</td>
    <td>I can save and use the routine</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>22</td>
    <td>Exercise</td>
    <td>Registered User</td>
    <td>add a routine for today</td>
    <td>I can track my exercise</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>23</td>
    <td>Exercise</td>
    <td>Registered User</td>
    <td>remove a routine for today</td>
    <td>I can track my exercise</td>
    <td>High</td>
  </tr>
  <tr>
    <td>25</td>
    <td>Exercise</td>
    <td>Registered User</td>
    <td>add a routine for a specific date</td>
    <td>I can fill the system with info I have</td>
    <td>Medium</td>
  </tr>
  <tr>
    <td>26</td>
    <td>Exercise</td>
    <td>Registered User</td>
    <td>remove a routine for a specific date</td>
    <td>I can verify correctness</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>27</td>
    <td>Home</td>
    <td>Registered User</td>
    <td>get my net calorie loss for today</td>
    <td>I can learn how to improve my weight</td>
    <td>Very High</td>
  </tr>
  <tr>
    <td>28</td>
    <td>Home</td>
    <td>Registered User</td>
    <td>get my net calorie loss for a specific date</td>
    <td>I can learn about my progress</td>
    <td>Low</td>
  </tr>
  <tr>
    <td>29</td>
    <td>Home</td>
    <td>Registered User</td>
    <td>get a recommended food</td>
    <td>I can improve my diet</td>
    <td>High</td>
  </tr>
  <tr>
    <td>30</td>
    <td>Home</td>
    <td>Registered User</td>
    <td>get a recommended exercise</td>
    <td>I can improve my exercise</td>
    <td>High</td>
  </tr>
  <tr>
    <td>31</td>
    <td>Home</td>
    <td>Registered User</td>
    <td>find a restaurant serving a food item</td>
    <td>I can get the food</td>
    <td>Medium</td>
  </tr>
  <tr>
    <td>32</td>
    <td>Home</td>
    <td>Registered User</td>
    <td>get a summary of my food stats for today</td>
    <td>I can learn more about my diet</td>
    <td>Medium</td>
  </tr>
</table>

# Testing
## Test Cases
<table>
  <tr>
    <th>Test Case ID</th>
    <th>Scenario</th>
    <th>Expected Results</th>
  </tr>
  <tr>
    <td>TF01</td>
    <td>Empty field in the search food box</td>
    <td>Warn of improper input</td>
  </tr>
  <tr>
    <td>TF02</td>
    <td>Spaces only in  the search food box</td>
    <td>Warn of improper input</td>
  </tr>
  <tr>
    <td>TF03</td>
    <td>Food not found</td>
    <td>Warn of food not found</td>
  </tr>
  <tr>
    <td>TE01</td>
    <td>Empty field in the search exercise box</td>
    <td>Warn of improper input</td>
  </tr>
  <tr>
    <td>TE02</td>
    <td>Spaces only in the search exercise box</td>
    <td>Warn of improper input</td>
  </tr>
  <tr>
    <td>TE03</td>
    <td>Exercise not found</td>
    <td>Warn of improper input</td>
  </tr>
</table>

[Test Case Document](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/TestCases.ods)

## Performance Testing
<table>
  <tr>
    <th>Performance case ID</th>
    <td>Scenario</td>
  </tr>
  <tr>
    <td>PF01</td>
    <td>Loading My Food page response time with 1 user is less than 1 second</td>
  </tr>
  <tr>
    <td>PF02</td>
    <td>Searching Food response time with 1 user is less than 1 second</td>
  </tr>
  <tr>
    <td>PF03</td>
    <td>Adding Food response time with 1 user is less than 1 second</td>
  </tr>
  <tr>
    <td>PE01</td>
    <td>Loading My Exercise page response time with 1 user is less than 1 second</td>
  </tr>
  <tr>
    <td>PE02</td>
    <td>Searching Exercise response time with 1 user is less than 1 second</td>
  </tr>
  <tr>
    <td>PE03</td>
    <td>Adding Exercise response time with 1 user is less than 1 second</td>
  </tr>
</table>

# Implementation
We will be using the following technologies:
* MySQL
* ExpressJS
* Angular 8
* NodeJS
* Ionic

# Existing Design/Services/REST API
We are using Amplify and AWS Cognito to handle login services, Nutritionix API for food querying and exercise calculations and we plan to use Clarifai for food recognition.

# Deployment
## Here is list of changes ( These are only changes are made for Iteration 3)
### Login Page (UI changed)
![Login Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/login.jpg)

### Register Page (UI changed)
![Register Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/register.jpg)

### Profile Page (to edit & save user info)
![Profile Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/profile.jpg)

### Reset password Page (to edit & save user info)
![Reset Password](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/forgotpw.jpg)

### Home Page (Fix divider)    
![Home Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/home.jpg)

### Home Page (add more sections
![Home Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/home2.jpg)

### Exercise Page (if no exercise added)
![Exercise](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/exercise1.jpg) 

### Exercise Page (if exercise added) 
![Exercise](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/exercise2.jpg)

### Exercise Page (creating new exercise)
![Exercise](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/exercise3.jpg)

### Exercise Page (deleting an exercise action) 
![Exercise](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/exercise4.jpg)

### Exercise Page (search for an exercise)
![Exercise](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/exercise5.jpg)

### Exercise Page (displays exercise based on date)
![Exercise](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/exercise6.jpg)

### Food Page (if no food added) 
![Food](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/food1.JPG)

### Food Page (if food added)
![Food](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/food2.JPG)

### Food Page (search for food)
![Food](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/food3.JPG)

### Food Page (deleting food action)
![Food](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/food4.JPG) 

### Food Page(displays food based on date) 
![Food](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/food5.JPG)

### Add Food(displays food info to add) 
![Food](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/food6.JPG)



# Project Management
Our project is being managed using [github projects](https://github.com/JAWolfe04/CS5551-Group-Project/projects/1) and
[project backlogs](https://docs.google.com/spreadsheets/d/1HSmbg_EcFIgrLXhkCQ7LUk5x_tyC9yPdHi2qxxIUpEs/edit?usp=sharing).

## Work completed (in hours)
<table>
<thead>
<tr>
<th>Task</th>
<th>Abbas</th>
<th>Bill</th>
<th>Claude</th>
<th>Jonathan</th>
<th>Total</th>
</tr>
</thead>
<tbody>
<tr>
<td>UI Designing</td>
<td>30</td>
<td></td>
<td></td>
<td></td>
<td>30</td>
</tr>
<tr>
<td>Google Maps API</td>
<td>14</td>
<td></td>
<td></td>
<td></td>
<td>14</td>
</tr>
<tr>
<td>Pie-chart Graph Summary</td>
<td>9</td>
<td></td>
<td></td>
<td></td>
<td>9</td>
</tr>
<tr>
<td>Create Profile Page</td>
<td>2</td>
<td></td>
<td></td>
<td></td>
<td>2</td>
</tr>
<tr>
<td>Created Increment 3 Report</td>
<td>2</td>
<td>2</td>
<td>2</td>
<td>2</td>
<td>8</td>
</tr>
<tr>
<td>Linked Home Page to Nutrition Data</td>
<td></td>
<td></td>
<td></td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>Barcode Reader</td>
<td></td>
<td>10</td>
<td></td>
<td></td>
<td>10</td>
</tr>

</tbody>
<tfoot>
<tr>
<td>Total</td>
<td>57</td>
<td>12</td>
<td>2</td>
<td>3</td>
<td>74</td>
</tr>
</tfoot>
</table>

## Work to be completed
<table>
  <tr>
    <th>Task</th>
    <th>Estimated Hours</th>
    <th>Responsibility</th>
  </tr>
  <tr>
    <td>Add Barcode Scanning</td>
    <td>10</td>
    <td>Bill</td>
  </tr>
  <tr>
    <td>Add ClearifyAI</td>
    <td>10</td>
    <td>Jonathan</td>
  </tr>
  <tr>
    <td>Add Homepage stats by user</td>
    <td>10</td>
    <td>Claude</td>
  </tr>
  <tr>
    <td>Add Suggested Restaurants</td>
    <td>10</td>
    <td>Abbas</td>
  </tr>
<table>

## Issues/Concerns
* Unable to complete the project as proposed in the project plan.  
* Amplify framework is difficult to use in a team setting.  
* Food recognition will be inaccurate in identifying foods.  
* AWS services and APIs may cost money to implement the project. 

## Future work
* Complete Barcode Scanning.
* Add Clarify AI.
* Add Homepage stats by user.
* Add Suggested Restaurants.
* Add Food recognition.

## Conclusions
The application is almost ready, 98% of the plan is done but it needs final touch such as extracting the application as .apk or .ipa extensions and launching it on app stores. Also, it needs a host to upload the project on the server in order to browse it via PC browser.

## References
1.  Hurt RT, Kulisek C, Buchanan LA, McClave SA. The obesity epidemic: challenges, health initiatives, and implications for gastroenterologists. Gastroenterol Hepatol (N Y). 2010;6(12):780–792. 
2.  Strychar I. Diet in the management of weight loss. CMAJ. 2006;174(1):56–63. doi:10.1503/cmaj.045037 


## Used APIs
Food Database API: https://developer.edamam.com/food-database-api 


## Github
https://github.com/JAWolfe04/CS5551-Group-Project
## Github Wiki
https://github.com/JAWolfe04/CS5551-Group-Project/wiki
## Proposal & Plan Report 
https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/ASE%20-%20Project%20Proposal.docx
## Iteration 1 Report
https://docs.google.com/document/d/14yDBMsxUxv15iAzryIxjxfX5DgJQHZorXQJZgu5DOjc/edit?usp=sharing
## Iteration 2 Report
https://docs.google.com/document/d/1-UAkeV0U-K2epvHMWvbDzq-T8C94Cs6AYqFaT3fWGvc/view
## Iteration 3 Report
https://docs.google.com/document/d/1-uj6aKaq9dsOS2bx5jM7D0amj8hl9R9owSbXno8KZJk/view



