# Detail Design of Features
## Wireframe
![Structure Diagram](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Interface%20Actions.png)

## Site Map
![Site Map](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/LucidCharts/CS5551%20Project%20State%20Diagram.png)

## Class Diagram
There are no class diagrams at this point in time as we are uncertain about the technologies and are unable to reliably estimate a class diagram.

## User Stories & Use Case
**[User]**: Both genders all ages.  
**[Goal]**: login, register, recover password, search for food, , scan a food, take picture of custom food, look up for exercises, display graph.  
**[Reason]**: Delete food, Delete exercise, Edit food, Edit exercise, Add food, Add exercise, Review recommendations, Review summary, Edit profile, tracking food calories, Avoiding allergens.  
**The equation**: As a [User], I want to [Goal], so I can [Reason]


_Down below some of possible user stories:_
* As a male, I want to register, so I can track food calories.
* As a female, I want to login, so I can see my chart graph.
* As an old male, I want to add food, so I can reach my cap calories.
* As a young female, I want to scan food, so I can avoid allergens.
* As a 14 years old girl , I want to recover my password, so I can track food calories.
* As an 88 years old man , I want to take pictures of food, so I can add custom food.
**Note:** since the target contains all ages in both genders you can shuffle user, goal, and reason to generate more stories.

# Testing
## Test Cases
<table>
  <tr>
    <th>Test Case ID</th>
    <th>Scenario</th>
    <th>Expected Results</th>
  </tr>
    <td>TR01</td>
    <td>Register email with valid email</td>
    <td>Account should be made with the valid email</td>
  <tr>
    <td>TR02</td>
    <td>Register email with 'not_an_email'</td>
    <td>Message should appear warning of invalid email</td>
  </tr>
  <tr>
    <td>TR03</td>
    <td>Register email with 'does_not_exist@mail.umkc.edu'</td>
    <td>Message should appear warning of invalid email</td>
  </tr>
  <tr>
    <td>TR04</td>
    <td>Register password with '87654321'</td>
    <td>Account should be made with password '87654321'</td>
  </tr>
  <tr>
    <td>TR05</td>
    <td>Register password with '1'</td>
    <td>Message should appear warning of password being a minimum of 8 characters</td>
  </tr>
  <tr>
    <td>TR06</td>
    <td>Register date of birth with 01/01/1995</td>
    <td>Account should be made with date of birth 01/01/1995</td>
  </tr>
  <tr>
    <td>TR07</td>
    <td>Register date of birth with 01/01/1800</td>
    <td>Message should appear warning of invalid date of birth</td>
  </tr>
  <tr>
    <td>TR08</td>
    <td>Register date of birth with current date</td>
    <td>Message should appear warning of invalid date of birth</td>
  </tr>
  <tr>
    <td>TR09</td>
    <td>Register height with 67</td>
    <td>Account should be made with height 67</td>
  </tr>
  <tr>
    <td>TR10</td>
    <td>Register height with 125</td>
    <td>Message should appear warning of invalid height</td>
  </tr>
  <tr>
    <td>TR11</td>
    <td>Register height with 5</td>
    <td>Message should appear warning of invalid height</td>
  </tr>
  <tr>
    <td>TR12</td>
    <td>Register weight with 175</td>
    <td>Account should be created with weight 175</td>
  </tr>
  <tr>
    <td>TR13</td>
    <td>Register weight with 1500</td>
    <td>Message should appear warning of invalid weight</td>
  </tr>
  <tr>
    <td>TR14</td>
    <td>Register weight with 10</td>
    <td>Message should appear warning of invalid weight</td>
  </tr>
  <tr>
    <td>TR15</td>
    <td>Register allergies with ''</td>
    <td>Account should be created without any allergies</td>
  </tr>
  <tr>
    <td>TR16</td>
    <td>Register allergies with 'none'</td>
    <td>Account should be created without any allergies</td>
  </tr>
  <tr>
    <td>TR17</td>
    <td>Register allergies with 'None'</td>
    <td>Account should be created without any allergies</td>
  </tr>
  <tr>
    <td>TR18</td>
    <td>Register allergies with 'Null'</td>
    <td>Account should be created without any allergies</td>
  </tr>
  <tr>
    <td>TR19</td>
    <td>Register allergies with 'Clam'</td>
    <td>Account should be created with allergy 'clam'</td>
  </tr>
  <tr>
    <td>TR20</td>
    <td>Register allergies with 'Clam, Oyster'</td>
    <td>Account should be created with allergies 'clam' and 'oyster'</td>
  </tr>
  <tr>
    <td>TR21</td>
    <td>Register allergies with '  Clam  '</td>
    <td>Account should be created with allergy 'clam'</td>
  </tr>
  <tr>
    <td>TR22</td>
    <td>Register allergies with 'NA'</td>
    <td>Account should be created without any allergies</td>
  </tr>
  <tr>
    <td>TR23</td>
    <td>Register allergies with 'Not applicable'</td>
    <td>Account should be created without any allergies</td>
  </tr>
</table>

## Performance Testing
<table>
  <tr>
    <th>Performance case ID</th>
    <td>Scenario</td>
  </tr>
  <tr>
    <td>PR01</td>
    <td>Registration submission response time with 1 user is less than 1 second</td>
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
We are using Amplify and AWS Cognito to handle login services. We plan to use Nutritionix API for food querying and Clarifai for food recognition.


# Deployment
### Login Page(Left)/Registration Page(Right)
![Login Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%201%20(screenshots)/login_page.png)
![Registration Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%201%20(screenshots)/reg_page.png)
### Home Page(Left)/Food Page(Right)
![Home Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%201%20(screenshots)/HOME_page.png)
![Food Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%201%20(screenshots)/food_page.png)
### Add Food Page(Left)/Exercise Page(Right)
![Add Food Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%201%20(screenshots)/addfood_page.png)
![Exercise Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%201%20(screenshots)/exercise_page.png)
### Add Exercise Page(Left)/Forgot Password Page(Right)
![Add Exercise Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%201%20(screenshots)/addExercise_page.png)
![Forgot Password Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%201%20(screenshots)/forgotpassword_page.png)

# Project Management
Our project is being managed using [github projects](https://github.com/JAWolfe04/CS5551-Group-Project/projects/1).

## Work completed (in hours)
<table>
<thead>
  <tr>
    <th>Task</th> <th>Abbas</th> <th>Bill</th> <th>Claude</th> <th>Jonathan</th> <th>Total</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Set Up Environment</td>
    <td>1</td> <td>1</td> <td>1</td> <td>2</td> <td>5</td>
  </tr>
  <tr>
    <td>Pick APIs</td>
    <td>2</td> <td>2</td> <td>2</td> <td>2</td> <td>8</td>
  </tr>
  <tr>
    <td>Design App</td>
    <td>4</td> <td>4</td> <td>4</td> <td>4</td> <td>16</td>
  </tr>
  <tr>
    <td>Design database/tables</td>
    <td>1</td> <td></td> <td>2</td> <td></td> <td>3</td>
  </tr>
  <tr>
    <td>Create User Stories</td>
    <td>2</td> <td></td> <td></td> <td></td> <td>2</td>
  </tr>
  <tr>
    <td>Create database/tables</td>
    <td></td> <td></td> <td>4</td> <td></td> <td>4</td>
  </tr>
  <tr>
    <td>Setup AWS Authentication</td>
    <td>2</td> <td>2</td> <td>2</td> <td>30</td> <td>36</td>
  </tr>
  <tr>
    <td>Setup AWS Database</td>
    <td></td> <td>1</td> <td></td> <td></td> <td>1</td>
  </tr>
  <tr>
    <td>Setup App Server</td>
    <td></td> <td></td> <td></td> <td>3</td> <td>3</td>
  </tr>
  <tr>
    <td>Create basic exercise page</td>
    <td>1</td> <td></td> <td></td> <td></td> <td>1</td>
  </tr>
  <tr>
    <td>Create basic food page</td>
    <td>1</td> <td></td> <td></td> <td></td> <td>1</td>
  </tr>
  <tr>
    <td>Create basic add exercise routines page</td>
    <td>1</td> <td></td> <td></td> <td></td> <td>1</td>
  </tr>
  <tr>
    <td>Create Add Exercise page</td>
    <td>1</td> <td></td> <td></td> <td></td> <td>1</td>
  </tr>
  <tr>
    <td>Create Add Food page</td>
    <td>1</td> <td></td> <td></td> <td></td> <td>1</td>
  </tr>
  <tr>
    <td>Create wireframes</td>
    <td>4</td> <td></td> <td></td> <td></td> <td>4</td>
  </tr>
  <tr>
    <td>Create Site Map</td>
    <td>3</td> <td></td> <td></td> <td></td> <td>3</td>
  </tr>
  <tr>
    <td>Create User Profile page</td>
    <td></td> <td></td> <td></td> <td>1</td> <td>1</td>
  </tr>
  <tr>
    <td>Create unit testing</td>
    <td></td> <td>3</td> <td></td> <td>1</td> <td>4</td>
  </tr>
  <tr>
    <td>Create Iteration 1 Report</td>
    <td>3</td> <td>3</td> <td>3</td> <td>6</td> <td>15</td>
  </tr>
</tbody>
<tfoot>
  <tr>
    <td>Total</td>
    <td>27</td> <td>16</td> <td>18</td> <td>49</td> <td>110</td>
  </tr>
</tfoot>
<table>

## Work to be completed
<table>
  <tr>
    <th>Task</th>
    <th>Estimated Hours</th>
    <th>Responsibility</th>
  </tr>
  <tr>
    <td>Add net calories per day on Home page</td>
    <td>3</td> <td>Abbas/Jonathan/Bill</td>
  </tr>
  <tr>
    <td>Add ability to add consumed food</td>
    <td>2</td> <td>Abbas/Jonathan/Bill</td>
  </tr>
  <tr>
    <td>Add ability to remove consumed food</td>
    <td>2</td> <td>Abbas/Jonathan/Bill</td>
  </tr>
  <tr>
    <td>Add ability to add exercise</td>
    <td>2</td> <td>Abbas/Jonathan/Bill</td>
  </tr>
  <tr>
    <td>Add ability to remove exercise</td>
    <td>2</td> <td>Abbas/Jonathan/Bill</td>
  </tr>
<table>

## Issues/Concerns
* Unable to complete the project as proposed in the project plan. 
* Amplify framework is difficult to use in a team setting.
* Food recognition will be inaccurate in identifying foods.
* AWS services and APIs may cost money to implement the project.
* May not find all APIs to implement desired functionality.

# Bibliography
No references used at this point in time