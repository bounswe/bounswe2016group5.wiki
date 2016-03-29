## Use case 1    
### Registration

**Actor(s)**: Unregistered users

**Goal**: Register to system to write comments and follow a topic.

**Preconditions**: 

none

**Steps**:

**1)** User will click to register button.    
**2)** User will fill the registration form.     
**3)** Accepts the registration conditions.     
**4)** Recieves confirmation e-mail.      
**5)** Clicks to confirmation link.     
**6)** Account will be created.     

**Postconditions**:

* The unregistered user becomes a registered user.
* User shall be able to log in to the system.

## Use case 2    
### View Topics

**Actor(s)** : Unregistered Users,Registered Users

**Goal** : View a topic and its comments.

**Preconditions**:

none

**Steps**:

**1)** User will click to header of topic.

**Postconditions**:

* The system shall open the topic's page.
* If user is unregistered, the system doesn't allow to write topics,view course resources and quizes

## Use case 3    
### Search

**Actor(s)** : Unregistered Users,Registered Users

**Preconditions**: none.

**Steps**: 

**1)** User types a query for the content or username,tag, or topic name to search box.    
**2)** User will click to search button.

**Postconditions**:

* If the system finds any related results, it shall sort the results by the parameters (name,rank,date,relevance).
* If the system doesnt find any result, it shall tell the user that there is no related post.