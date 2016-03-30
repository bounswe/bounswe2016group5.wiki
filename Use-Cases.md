## Use Case Diagram    
![](https://raw.githubusercontent.com/bounswe/bounswe2016group5/master/images/Standard.jpg)    
## Use case 1    
### Registration

**Actor(s)**: Unregistered users

**Goal**: Register to system to write comments and follow a topic.

**Preconditions**: 

none

**Steps**:

1. User will click to register button.    
2. User will fill the registration form.    
3. Accepts the registration conditions.     
4. Recieves confirmation e-mail.      
5. Clicks to confirmation link.     
6. Account will be created.     

**Postconditions**:

* The unregistered user becomes a registered user.
* User shall be able to log in to the system.

## Use case 2    
### View Topics

**Actor(s)** : Unregistered Users,Registered Users

**Goal** : View a topic and its comments.

**Preconditions**: none

**Steps**:

1. User will click to header of topic.

**Postconditions**:

* The system shall open the topic's page.
* If user is unregistered, the system doesn't allow to write topics,view course resources and quizes

## Use case 3    
### Search

**Actor(s)** : Unregistered Users,Registered Users

**Goal** : To find and list users or topics.

**Preconditions**: none.

**Steps**: 

1. User types a query for the content or username,tag, or topic name to search box.    
2. User will click to search button.

**Postconditions**:

* If the system finds any related results, it shall sort the results by the parameters (name,rank,date,relevance).
* If the system doesnt find any result, it shall tell the user that there is no related post.

## Use case 4   
### Log In (Sign In)

**Actor(s)** :  Registered Users

**Goal** : User to Access his/her account 

**Preconditions** : The user must have a registered account.

**Steps** :

1. Registered User enters the login page.    
2. Registered User provides his/her username (or email address) and password.    
3. Registered User clicks on 'Log In' button.    
4. The system checks the member's information.    

**Post-conditions** :
* If the information is valid, the system shall enable the user into the system.    
* If the information is invalid, the system shall not let the user in and shall warn the user about the invalid information.    

## Use case 5  
### Edit Profile

**Actor** :  Registered Users

**Goal** : User to change his/her profile information

**Preconditions** : The user must have a registered account.

**Steps** :

1. Registered User clicks on Profile Page button.    
2. Registered User clicks on edit profile page button.    
3. Registered User changes any information and click “Update” button.    

**Post-conditions**:
* If the new information is valid, System updates the profile page with the given information.    
* If the new information is invalid, the system warn the user about the invalid information and doesn’t update.

## Use Case 6
### Follow a Topic

**Actor** :  Registered Users

**Goal** : User to follow a topic and gets notified when there is an update in this topic.

**Preconditions** : The user must have a registered account.

**Steps** :

1. Registered User clicks on topic header to enter to topic
2. Registered User clicks “Follow” button.

**Post-conditions**:
* Followed topic owner gets a notification which states who followed him/her.
* Followed topic is added to followed topic list
* Following user is added to following users list of followed topic.
* Following user gets notification when there is an update in this topic.

## Use Cases 7
### View Users Profiles

**Actor** :  Unregistered Users, Registered Users

**Action** : User to view profiles of other users

**Preconditions** : none

**Steps** :

1. User clicks on the name of a registered user’s name.

**Post-conditions** :

* If viewed user doesn’t allow unregistered users to view his/her profile page, then unregistered users can’t enter to the profile page.
* If viewer user had been blocked by the viewed, then system doesn’t allow viewer user to view the page.

## Use Cases 8
### Create a topic 

**Actor** :  Registered Users

**Goal** : To add a new topic to platform.

**Preconditions** : 
* User shall login to system.

**Steps** :

1. User will click on the topic create button on the home page.
2. User will add a header to topic.
3. User will add a description.
4. User will add at least one semantic tag.

**Post-conditions** :

* System will keep the topic information.
* System will give priority to topic owner to edit topic description, ban unappropriate comments.

## Use Cases 9
### Follow a user

**Actor** :  Registered Users

**Action** : To add a following relation. 

**Preconditions** : 
* User shall log into system. 

**Steps** :

1. User will view the profile page of the related user.
2. User will click the follow button.

**Post-conditions** :

* System will check if the user is banned by the user who will be followed.
* System will keep this relation. 
* System will notify the user who will be followed.

## Use Cases 10
### Report a topic

**Actor** :  Registered Users

**Action** :  To inform the moderation about the unappropriate contents of the topic.

**Preconditions** : 
* User shall log into system.

**Steps** :

1. User will click on the report button next to the topic name.
2. User will explain that why s/he reports the topic. 

**Post-conditions** :

* System will notify the moderation about the report.
* System will keep the report. 

## Use Cases 11
### Send a message to a user

**Actor** :  Registered Users

**Action** : To provide communication for registered users.

**Preconditions** : 
* Users shall log into system.

**Steps** :

1. User will view the user profile who will get a message.
2. User will click the “send a message” button.
3. User will type at least one at most 10000 character. 
4. User will click to send button.

**Post-conditions** :

* System will check if the user is banned by the user who will get the message.
* System will send the message to other user.
* System will notify the user when s/he get the message.