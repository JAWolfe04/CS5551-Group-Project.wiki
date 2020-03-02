# Detail Design of Features
## Structure Design
![Structure Diagram](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/Interface%20Actions.png)

## Site Map
![State Diagram](https://github.com/JAWolfe04/CS5551-Group-Project/blob/master/Documentation/LucidCharts/CS5551%20Project%20State%20Diagram.png)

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
## Unit Testing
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
    <td>Register date of birth with currect date</td>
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
# Existing Design/Services/REST API
# Deployment
# Project Management
# Bibliography
