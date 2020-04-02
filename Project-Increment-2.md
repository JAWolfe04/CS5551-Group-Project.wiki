# Detail Design of Features
## Wireframe
![Structure Diagram](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Interface%20Actions.png)

## Site Map
![Site Map](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/LucidCharts/CS5551%20Project%20State%20Diagram.png)

## Class Diagram
[Class Diagram](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/classDiagram.pdf)

## User Stories & Use Case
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
#### Food Page(displays food based on date)(Left)/Add Food(now can search by name only)(Right)
![Food Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/2.png)
![Add Food](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/3.png)
#### Searching for food with 2 options (add/lookup)(Left)/Food Info (shows food info/add food)(Right)
![Search foods](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/4.png)
![Food Info](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/5.png)
#### Food page (with my eaten food)(Left)/Display eaten food by date (food history)(Right)
![Food Page with eaten foods](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/6.png)
![Food Page with History](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/7.png)
#### Home Page (Fix divider)(Left)/Exercise Page (now can add exercise)(Right)
![Home Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/13.png)
![Exercise Page](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/8.png)
#### Exercise Page(search for an exercise)(Left)/Add exercise or create one(Right)
![Exercise search](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/9.png)
![Create exercise](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/10.png)
#### Exercise Page (after creating new exercise)(Left)/ Exercise Page (deleting an exercise action) (Right)
![After create exercise](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/11.png)
![Delete Exercise](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Increment%202%20(screenshots)/12.png)

# Project Management
Our project is being managed using [github projects](https://github.com/JAWolfe04/CS5551-Group-Project/projects/1) and
[project backlogs](https://docs.google.com/spreadsheets/d/1HSmbg_EcFIgrLXhkCQ7LUk5x_tyC9yPdHi2qxxIUpEs/edit?usp=sharing).

## Work completed (in hours)
<table>
<thead>
  <tr>
    <th>Task</th> <th>Abbas</th> <th>Bill</th> <th>Claude</th> <th>Jonathan</th> <th>Total</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Create Add Food Button in My Food page</td>
    <td></td><td></td><td></td><td>0.5</td><td>0.5</td>
  </tr>
  <tr>
    <td>Create and add navigation to Search for Food page</td>
    <td></td><td></td><td></td><td>0.25</td><td>0.25</td>
  </tr>
  <tr>
    <td>Create a return button for Search for Food page</td>
    <td></td><td></td><td></td><td>0.25</td><td>0.25</td>
  </tr>
  <tr>
    <td>Add search bar and button</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Pull Food info from Food AP</td>
    <td></td><td></td><td></td><td>1.5</td><td>1.5</td>
  </tr>
  <tr>
    <td>Create List results of search</td>
    <td></td><td></td><td></td><td>2.5</td><td>2.5</td>
  </tr>
  <tr>
    <td>Create and add navigation to Food Info page</td>
    <td></td><td></td><td></td><td>0.25</td><td>0.25</td>
  </tr>
  <tr>
    <td>Create a return button for Food Info Page</td>
    <td></td><td></td><td></td><td>0.25</td><td>0.25</td>
  </tr>
  <tr>
    <td>Populate display with food item info</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Create confirmation button</td>
    <td></td><td></td><td></td><td>0.25</td><td>0.25</td>
  </tr>
  <tr>
    <td>Create handler to send food to database</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Add food item to list in My Food page</td>
    <td></td><td></td><td></td><td>0.75</td><td>0.75</td>
  </tr>
  <tr>
    <td>Create My Food Page</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Pull food items from the database</td>
    <td></td><td></td><td></td><td>3</td><td>3</td>
  </tr>
  <tr>
    <td>Create list to display food items</td>
    <td></td><td></td><td></td><td>4</td><td>4</td>
  </tr>
  <tr>
    <td>Create database food table</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Create datetime picker</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Handle requests with a specific time</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Create remove button in the food list in the My Food Page</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create remove food confirmation popup</td>
    <td></td><td></td><td></td><td>1.5</td><td>1.5</td>
  </tr>
  <tr>
    <td>Remove food item from database</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Remove food item from list</td>
    <td></td><td></td><td></td><td>0.25</td><td>0.25</td>
  </tr>
  <tr>
    <td>Create My Exercise Page</td>
    <td></td><td></td><td></td><td>0.25</td><td>0.25</td>
  </tr>
  <tr>
    <td>Create list to display exercise</td>
    <td></td><td></td><td></td><td>0.5</td><td>0.5</td>
  </tr>
  <tr>
    <td>Pull exercise data from database</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Create exercise SQL Table</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Create add exercise button in My Routine page</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create and add navigation to Add New Exercise Page</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create return button to Add New Exercise Page</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create method to send exercise data to the database</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create Add exercise form</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Add new exercise to routine list in the My Routine page</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create Add Routine Button to My Exercise page</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create and add navigation to My Routine Page</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create return button for My Routine page</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create search bar to query API for exercise info</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Query API</td>
    <td></td><td></td><td></td><td>0.25</td><td>0.25</td>
  </tr>
  <tr>
    <td>Create method to get user attributes for personal query</td>
    <td></td><td></td><td></td><td>1.5</td><td>1.5</td>
  </tr>
  <tr>
    <td>Create display exercise info with add button</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Add exercise to My Exercise list</td>
    <td></td><td></td><td></td><td>0.25</td><td>0.25</td>
  </tr>
  <tr>
    <td>Create remove button</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create removal modal</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create a methods to remove exercise</td>
    <td></td><td></td><td></td><td>0.1</td><td>0.1</td>
  </tr>
  <tr>
    <td>Create User Stories</td>
    <td></td><td></td><td></td><td>2</td><td>2</td>
  </tr>
  <tr>
    <td>Update Project Backlog</td>
    <td></td><td></td><td></td><td>1</td><td>1</td>
  </tr>
  <tr>
    <td>Create Sprint 2 Backlog</td>
    <td></td><td></td><td></td><td>4</td><td>4</td>
  </tr>
  <tr>
    <td>Food Pages Bug Fixes</td>
    <td></td><td></td><td></td><td>3</td><td>3</td>
  </tr>
  <tr>
    <td>Create Sprint 2 Report</td>
    <td>2</td><td>2</td><td></td><td></td>2<td>6</td>
  </tr>
  <tr>
    <td>Designing home page</td>
    <td>2</td><td></td><td></td><td></td><td>2</td>
  </tr>
  <tr>
    <td>Pull stores from google maps API</td>
    <td>10</td><td></td><td></td><td></td><td>10</td>
  </tr>
  <tr>
    <td>Pick & design images</td>
    <td>0.3</td><td></td><td></td><td></td><td>0.3</td>
  </tr>
</tbody>
<tfoot>
  <tr>
    <td>Total</td>
    <td>14.3</td> <td>2</td> <td>0</td> <td>42.4</td> <td>58.7</td>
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
    <td>Add Allergy Warnings</td>
    <td>3</td>
    <td>Any</td>
  </tr>
<table>

## Issues/Concerns
Unable to complete the project as proposed in the project plan.  
Amplify framework is difficult to use in a team setting.  
Food recognition will be inaccurate in identifying foods.  
AWS services and APIs may cost money to implement the project.  
May not find all APIs to implement desired functionality.  


# Bibliography
No references used at this point in time