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
      * 1.1.1.1 System shall detect unregistered users.
      * 1.1.1.2 System shall show topics/comment(?) to unregistered users.
      * 1.1.1.3 System shall prevent unregistered users to write comments on a topic.
      *	1.1.1.4 System shall prevent unregistered users to follow a topic(course?).
      * 1.1.1.5 Unregistered users shall view first comment of each topic to get general information. 
    * **1.1.2 Registered Users**
      * 1.1.2.1 Registered users shall have an id(name/surname ? email ? etc.).
      *	1.1.2.2 Registered users shall have a profile page.
      *	1.1.2.3 System shall inform registered users about the topic they writed comment(s) on.
      *	1.1.2.4 System shall provide to edit a profile page for registered users.
      *	1.1.2.5 Registered users shall login to the system via their registered email adress and password.
      *	1.1.2.6 Registered users may reset their password.
        * 1.1.2.6.1 System shall send the new password to the user's eamil address.
      *	1.1.2.7 Registered users may edit their profile pages.
  * **1.2 System Requirements**
    * **1.2.1 Topic Requirements**
      * 1.2.1.1 System shall follow the topics.(burda kastedileni anlayamadim)
      * 1.2.1.2	System shall detect the inappropriate topics. (bu system tarafindan degil de raporlamayla olabilecek bisi)
      * 1.2.1.3	Registered users may open a topic.
      * 1.2.1.4	Registered users may follow a topic.
      * **1.2.1.5 Comment Requirements**
        * 1.2.1.5.1 System shall allow to registered users to write comment(s) on topics.
      * **1.2.1.6 Rating Requirements**
        * 1.2.1.6.1 System shall allow to registered users to rate topics. (bunun yerine Registered users may rate topics)
        * 1.2.1.6.2 Each registered user shall only rate a topic once.
      * 1.2.1.7 A registered user may report a topic by selecting one of the reasons.
        * 1.2.1.7.1 Sexual content, Violent or repulsive content, Hateful or abusive content, Harmful dangerous acts, Child abuse, Spam or misleading, Infringes rights. 
      * 1.2.1.8 An admin shall delete a topic which has reported and includes reported issues.
      * 1.2.1.9 When a registered user opens a topic system gives this user privileges.
        * 1.2.1.9.1 The privileges shall only valid for the opened topic.
        * 1.2.1.9.2 Topic opener may delete any comments on that topic.
        * 1.2.1.9.3 Topic opener may block any registered user to follow and write comment to his/her topic.
        * 1.2.1.9.4 Topic opener may delete his/her topic.
    * **1.2.2 Search Requirements**
      * 1.2.2.1 System shall have a searching algorithm(?).
      * 1.2.2.2 System shall show topics/comments according to their semantic tags.
      * 1.2.2.3 System shall show searching results in the order according to their rating.
    * **1.2.3 Messaging Requirements**
      * 1.2.3.1 System shall have a messaging system(email ? chat ? etc.).
    

##2. Non-Functional Requirements 

  * **2.1 Language**
    * 2.1.1 System shall have English and Turkish user interfaces.
    * 2.1.2 System shall ask to users first the language(Turkish/English).
  * **2.2 Analytics**
  * **2.3 Supportability and Maintainability**
    * 2.3.1 System shall have a modular desing to integrate new features easily.
    * 2.3.2 System shall support old versions for 2(?) years.
    * 2.3.3 Clients shall be able to get wind of updates of the system in one week on Google Play Store.
  * **2.4 Usability**
    * 2.5.1 System shall provide a user manual(?) for clients, so any literate person shall be able to use the website. 
  * **2.5 Reliability**
    * 2.5.1 System shall break down once for a month at most.
    * 2.5.2 System should fix the crash problem at 8 hours maximum.
    * 2.5.3 System should shall save the last state just before it is crashed.
  * **2.6 Effectiveness**
  * **2.7 Scalability**
  * **2.8 Security**
    * 2.8.1 Every registered users shall have min. 8 max. 16 characters password.
    * 2.8.2 System shall guarantee the personal data protection by using a hashing(?) algorithm.
  * **2.9 Portability**
    * 2.9.1 System shall be able to work on the following web browsers:
      * Google Chrome - Versions later than or equal to 41.0.2272.101
      * Mozilla Firefox - Versions later than or equal to 36.0.4
    * 2.9.2 System  shall have an Android client that should work on the versions later than or equal to 2.7 (5.0 cok yuksekti, kullanan sayisi az)
     
![](http://www.zeiss.com/content/microscopy/international/website/en_de/desktop/service-support/glossary/jcr%3Acontent/stagepar/stage/slide/stageimage/image.img.jpg/1391094697983.jpg/glossary-stage.jpg)
#Glossary

 * **Member:** A person who can create account and enter the system as a user.

 * **Guest:** A person who can temporarily enter website and see limited things according to policies.

 * **Admin:** A person who responsible for managing   a computer or network , updating security settings, providing valuable help about  the problem etc. . Also, that person  has full access to the system because of  his/her responsibilties.

 * **Profile:** A brief written description that provides information about that user. Also, some photos and sharings may include in profile.

 * **Account:** An account is a collection of information that tells the system which information you can access, what changes you can make to the system, and your personal preferences, such as your profile page and sharings.

 * **Password:** A secret series of characters that enables a user to access his/her own account. The password helps ensure that unauthorized users do not access the that account. In addition, data files and programs may require a password.

 * **Username(email):** A unique sequence of characters used to identify a user and allow access to a his/her own  account.

 * **Database:** A database is an organized collection of data. The data is typically organized to model aspects of reality in a way that supports processes requiring information.

 * **Encryption:** Encryption is the process of encoding messages or information in such a way that only authorized parties can read it.

 * **Interface:** The visual part of website or application where user can interact with application.  

 * **Creator:** The creator of a group is the member who creates the group. The creator is the only member who can set/change the privacy options of a group and delete a group.

 * **Moderator:** A member of a group who is responsible of moderating the group by accepting new members, banning ill-behaving members etc.

 * **Group member:** A group member is a member who has joined a group and can share content on the group page.

 * **Event:** Something that occurs in a certain place during a particular interval of time.

 * **Group:** A number of persons or things ranged or considered together as being related in some way.
***