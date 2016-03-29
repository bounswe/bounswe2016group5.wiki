![](http://asmarterplanet.com/mobile-enterprise/files/mobile-application-project-management.png)

#Summary 
This project is an exploratory learning platform which gives the users an opportunity for interactive learning. There are no boring explanations, parrot-fashion definitions as commonplaces but a place that people can exalt and share their wisdom. 


#Background 
The aim of this document is explaining the requirements of ‘An exploratory learning platform’ with glossary part, detailed explanations of requirements and references part. There are two parts of ‘Requirements’ section; ‘Functional Requirements’ and ‘Non-Functional Requirements’.
 
Glossary part consists of keywords that are used very much in ‘Requirements’ part and their explanations.  This section is totally for giving prior knowledge about our project.

Requierements part is divided two main parts. The part of ‘Functional requirements’ covers behavior of system and services the system provides. Basically, there will be topics includes applications  features for users. _There are four subtopics in this part: User Requirements, Topic Requirements, Search Requirements and Dashboard Requirements_. The part of ‘Non-Functional requirements’ consists of information about system properties, constraints and process requirements. In other words, this part will be technical perspective of the project requirements.   

![](http://agafonovslava.com/image.axd?picture=%2F2013%2F11%2Frequirements.jpg)

#Requirements 

##1. Functional Requirements 
  * **1.1 User Requirements**
    * **1.1.1 Unregistered Users**
      * 1.1.1.1 Unregistered users shall register to the system by filling registration form to become a registered user. 
        * 1.1.1.1.1 Registration form contains mandatory fields such as username, password, email address and non mandatory fields such as real name, occupation, location and time zone selection.
      * 1.1.1.2 Unregistered users shall be able to only view topics and all comments except course materials.
      * 1.1.1.3 Unregistered users shall be able to view user profiles if user allows.
    * **1.1.2 Registered Users**
      * 1.1.2.1 Registered users shall login to the system via their registered email adress/username and password.
      *	1.1.2.2 Registered users shall have a profile page.
      *	1.1.2.3 Registered users shall be able to edit their profile page.
      *	1.1.2.5 Registered users shall be able to reset their password.
        * 1.1.2.5.1 System shall send the new password to the user's eamil address.
      * 1.1.2.3	Registered users shall be able to open a topic.
      *	1.1.2.5 Registered users shall be able to follow other registered users' channels.
      *	1.1.2.5 Registered users shall be able to rate topics.

  * **1.2 System Requirements**
    * **1.2.1 Topic Requirements**
      * 1.2.1.1 Topics shall have at least one semantic tag.
      * **1.2.1.2 Comment Requirements**
        * 1.2.1.2.1 Comments shall have at least 1 at most 10000 characters.
        * 1.2.1.2.2 Comments which have quotations shall include reference of that quotation.
        * 1.2.1.2.3 Users shall be able to tag another users in comments.
      * **1.2.1.3 Rating Requirements**
        * 1.2.1.3.1 Rating system shall have only upvote and downvote choices.
        * 1.2.1.3.2 Each registered user shall be able to rate a topic at most once.
      * 1.2.1.4 A registered user may report a topic by selecting one of the reasons.
        * 1.2.1.4.1 The reasons for reporting a content includes Sexual content, Violent or repulsive content, Hateful or abusive content, Harmful dangerous acts, child abuse, Spam or misleading, Infringes rights.
      * 1.2.1.5 An admin shall delete a topic which has reported and includes reported issues.
      * 1.2.1.6 When a registered user opens a topic system gives this user privileges.
        * 1.2.1.6.1 The privileges shall only valid for this opened topic.
        * 1.2.1.6.2 Topic opener should delete any comments on that topic.
        * 1.2.1.6.3 Topic opener shall be able to block any registered user to write comment a to his/her topic.
        * 1.2.1.6.4 Topic opener shall be able to delete his/her topic.
      * **1.2.1.7 Quiz Requirements**
        * 1.2.1.7.1 Topic opener shall be able to prepare quizes related to his/her topic.
        * 1.2.1.7.2 Quizes shall have at least 3 question at most 20 questions.
          * 1.2.1.7.2.1 Questions shall have 2 formats as multiple choices with one correct answer or more correct answers.
        
    * **1.2.2 Search Requirements**
      * 1.2.2.1 Search system shall have options to search within topic headers, usernames and tags.
      * 1.2.2.2 Search system shall show searching results with respect to their ratings or date added.

    * **1.2.3 Messaging Requirements**
      * 1.2.3.1 Messages shall have at most 10000 characters.
      * 1.2.3.2 Messages shall have only texts.
      * 1.2.3.3 Any registered user shall be able to send message to any registered user.

##2. Non-Functional Requirements
  * **2.1 Language**
    * 2.1.1 System shall have English and Turkish user interfaces.
    * 2.1.2 System shall ask to users first the language(Turkish/English).
  * **2.2 Supportability and Maintainability**
    * 2.2.1 System shall have a modular desing to integrate new features easily.
    * 2.2.2 System shall support old versions for 2(?) years.
    * 2.2.3 Clients shall be able to get wind of updates of the system in one week on Google Play Store.
  * **2.3 Usability**
    * 2.3.1 System shall provide a user manual for clients, so any literate person shall be able to use the website. 
  * **2.4 Reliability**
    * 2.4.1 System should fix the crash problem at 8 hours maximum.
    * 2.4.2 System shall be backed up every day.
  * **2.5 Security**
    * 2.5.1 System shall allow user password with min. 8 max. 16 characters.(?)
    * 2.5.2 System shall obligate user password to contain at least one number.(?)
    * 2.5.3 System shall guarantee the personal data protection by using a hashing algorithm.
  * **2.6 Portability**
    * 2.6.1 System shall be able to work on the following web browsers:
      * Google Chrome - Versions later than or equal to 41.0.2272.101
      * Mozilla Firefox - Versions later than or equal to 36.0.4
    * 2.6.2 System  shall have an Android client that should work on the versions later than or equal to 4.0
     
![](http://www.zeiss.com/content/microscopy/international/website/en_de/desktop/service-support/glossary/jcr%3Acontent/stagepar/stage/slide/stageimage/image.img.jpg/1391094697983.jpg/glossary-stage.jpg)
#Glossary

 * **Registered User:** A person who can create account and enter the system as a user.

 * **Unregistered User:** A person who can temporarily enter website and see limited things according to policies.

 * **Admin:** A person who responsible for managing   a computer or network , updating security settings, providing valuable help about  the problem etc. . Also, that person  has full access to the system because of  his/her responsibilties. Basically, instructor.

 * **Profile:** A brief written description that provides information about that user. Also, some photos and sharings may include in profile.

 * **Account:** An account is a collection of information that tells the system which information you can access, what changes you can make to the system, and your personal preferences, such as your profile page and sharings.

 * **Password:** A secret series of characters that enables a user to access his/her own account. The password helps ensure that unauthorized users do not access the that account. In addition, data files and programs may require a password.

 * **Username(email):** A unique sequence of characters used to identify a user and allow access to a his/her own  account.

 * **Database:** A database is an organized collection of data. The data is typically organized to model aspects of reality in a way that supports processes requiring information.

 * **Encryption:** Encryption is the process of encoding messages or information in such a way that only authorized parties can read it.

 * **Interface:** The visual part of website or application where user can interact with application.  

 * **Topic:** A text based content which has a header and a body. A Topic can contain comment section, resource section(can include multimedia and documents) and quiz section.

 * **Topic Owner:**  A registered user who opens a topic. Basically, instructor.

 * **Comment:** A text based content just jas a body. Comments can include multimedia reference from Topic's own resource section. 

 * **Re:** 

***