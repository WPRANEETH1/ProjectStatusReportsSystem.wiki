# Welcome to the ProjectStatusReportsSystem wiki!

This project, **“Project Status Reports System”** is basically created for providing the Network Implementation Division of the Mobitel (Pvt.) Ltd for generating monthly, weekly progressive charts, dependency analysis breakdown charts including lists, pie charts and bar charts on real time. Our system provides views for three different identified parties: Registered Engineers, Registered Managers and Administrators. Since this is a web based application, it consists of sufficient bandwidth to provide services for several users at the same time. We have used Object Oriented Programming with component based development which makes the development much efficient. The system has developed considering **client-server architecture.** The database management system, interface and services classes are developed independently. They are merged together by using **Model View Controller Architecture**. We have used **RESTful web services** and followed the** Agile- Scrum Process** in developing the project.** MongoDB NoSQL non-Relational Database Management Systems** have been used for implementing the database. When implementing the application we have decided to use RESTful Web Services with technologies such as **JSP, CSS.** After the implementation phase we have evaluated the system by giving a questionnaire to selected users.

***

**Introduction**

Model View Controller architecture is a software design pattern for developing web applications. It consist of three main parts: Model, View and Controller. It isolates the application logic from the user interface layer. In other words, it supports for separation of concerns.
 “The MVC architecture allows for a clean separation of business-logic, data and presentation logic. This design also enables content providers and application developers to focus on what they do best.” [3]

**MVC Architecture**

**Model**

Model is the lowest level which is responsible for maintaining and managing data of the application. It responds for the requests from view and instructions from controller. “The model displays the data on which an app is based. In an EJB-centric application, enterprise beans hold the data needed by the application. Events sent to the EJB controller serves the basis for all modifications to the data.” [3]

**View**

“A view presents the data represented by the model in a way that’s targeted at a specific type of client. Most enterprise applications will support a number of different views. The same model can have a Swing view, Visual Basic Client item or a Web view. The view for a web application consists of JSP files, which have the sole responsibility for displaying the model data. The JSP files can contain custom tags, JavaBean components, or included JSP page components” [3] Views are responsible for displaying data to the user. It uses the data prepares by the controller and presents those data in a particular format. Views are script based template systems such as JSP, ASP, and PHP. They are very easy to integrate with AJAX technology.

**Controllers**

Controllers are known as the software code which controls the interaction between the Model and View. Controller receives all the requests for application and work with Model to prepare data as requested by View. It responds to user inputs, validates the input and then perform the business operation. “A central point of control is necessary to ensure that a web application runs smoothly with the MVC architecture. This is provided using a front component and some helper classes. The data in the model is maintained by this controller and it also ensures that the data presented by the view is consistent with the corresponding model.” [3]

**Java Server Pages (JSP)**

•	Regular HTML, of course, cannot contain dynamic information. JSP is so easy and convenient that it is quite feasible to augment HTML pages that only benefit marginally by the insertion of small amounts of dynamic data.
•	JSP was designed to work with Java Servlets and JavaBeans in a seamless fashion, it provides applications developers with the capability to cleanly separate content generation from content presentation.
•	This means that Web page designers can work independently from business logic developers, and the end result will work in a distributed, heterogeneous computing environment.

**SECURITY**

We have been very much successful in implementing the security features to our site as stated in our project specifications. We are enclosing the brief description of how we have carried out this feature.

**Password Encryption:	**

We have used Java Applets for the encryption of the password typed by the user. The encrypted password is sent to the back-end. The encrypted password itself is stored in the database table. This will avoid unauthorized users/malicious technical staff from accessing our database. Whenever user tries to login into our system, the password typed by the user is again encrypted and is compared with the encrypted password stored in the database.

**Httpsessions:**
	
We have implemented session tracking using HTTP sessions API provided by the servlets. New session is created each time a user logs in and all the information required is stored in the session object. The HTTP session keeps track of the user status and whenever he logs out of the system, the entire data in the session object is destroyed so that other users can’t access his information. Moreover we are not storing the entire credit card number in the session, only the last four digits are stored. So, even if the user doesn’t close the browser, others can’t access his personal details

**MongoDB**

MongoDB is an open source document-oriented database system. It is part of the NoSQL family of database systems. It provides high performance, high availability, and easy scalability.

**Features:**
•	Scalability
•	Document based queries
•	Map-Reduce
•	GridFS
•	Indexing 
•	Geospatial indexinga

MongoDB server can contain multiple databases. Each database has collections which are analogous to tables in relational databases. Each of these collections contains documents that are analogous to rows in relational databases. Each document contains fields that are relevant and actually resemble the objects of the application. Data in MongoDB is schema less. The implications of this is

•	documents in the same collection may not necessarily have the same set of fields or structure, and 
•	Common fields in a collection’s documents may hold different types of data.

**ACID Properties**
•	Atomicity: Ensured at single document level. 
•	Consistency: Eventually consistent reads, from a replica set are only possible with a write concern that permits reads from secondary members. 
•	Isolation: The multi update/write to multiple documents is not atomic and may interleave with other write operations. The isolation operator isolates the update/write operation and blocks other write operations during update. 
•	Durability: 
o	MongoDB uses write ahead logging to an on-disk journal to guarantee write operation, durability and to provide crash resiliency. 
o	Before applying a change to the data files, MongoDB writes the change operation to the journal. 
o	There is an up-to 100 millisecond window between journal commits where the write operation is not fully durable. 
o	Requiring journaled write concern in a replica set only requires a journal commit of the write operation to the primary of the set regardless of the level of replica acknowledged write concern.

![Main dashboard of current user](https://github.com/WPRANEETH1/ProjectStatusReportsSystem/blob/master/src/main/resources/projecteimage/22.png)

Main dashboard of current user

![](https://github.com/WPRANEETH1/ProjectStatusReportsSystem/blob/master/src/main/resources/projecteimage/33.png)

Pie chart


https://github.com/WPRANEETH1/ProjectStatusReportsSystem/blob/master/src/main/resources/projecteimage/44.png

functional sheet

https://github.com/WPRANEETH1/ProjectStatusReportsSystem/blob/master/src/main/resources/projecteimage/5555.png

Site List

https://github.com/WPRANEETH1/ProjectStatusReportsSystem/blob/master/src/main/resources/projecteimage/1.png

Project Root Structure.

