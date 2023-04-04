Software Requirements Specification Document

         ADVANCED BILLING SYSTEM 

                                      
                                        IT 426
                             DELIVERABLE 2
03-25-2023

                                          
                                           BY
                           Veeraiah Madamanchi(vmadama@ilstu.edu)
                           Jahnavi Chintalacheruvu(jchint2@ilstu.edu)
                           Rahul Dasari(rdasar1@ilstu.edu)
                           Sai Deepa Mallu(smallu@ilstu.edu)
                           Rajender Chepuri(rchepur@ilstu.edu)






                                         

                           Submitted in partial fulfillment of the requirements of
IT 426 – Advanced Software Engineering
Table of Contents
1. INTRODUCTION	3
1.1 PURPOSE	3
1.2 SCOPE	4
1.3 DEFINITIONS, ACRONYMS, AND ABBREVIATIONS	4
1.4 REFERENCES	4
1.5 OVERVIEW	4
2. GENERAL DESCRIPTION	5
2.1 PRODUCT PERSPECTIVE	5
2.2 USER CHARACTERISTICS	5
2.3 SYSTEM ENVIRONMENT	5
2.4 ASSUMPTIONS AND DEPENDENCIES	6
3. SPECIFIC REQUIREMENTS	7
3.1 FUNCTIONAL REQUIREMENTS	7
3.1.1 Signup	8
3.1.2 Login	8
3.1.3 Logout	9
3.1.4 Create Employee	9
3.1.5 Update Employee	9
3.1.6 Delete Employee	10
3.1.7 Create Customer	10
3.1.8 Delete Customer	11
3.1.9 View Employee	11
3.1.10 Search Employee	12
3.1.11 Search Customer	12
3.1.12 Add Shifts	13
3.1.13 Update Shifts	13
3.1.14 Delete Shifts	13
3.1.15 Generate Stock Report	14
3.1.16 Generate Daily Report	14
3.1.17 Make Batch Close	15
3.1.18 Add Item to Inventory	15
3.1.19 View Inventory	16
3.1.20 Update Inventory	16
3.1.21 Make Billing	17
3.1.22 View Bill	17
3.1.23 Download Bill	18
3.1.24 Search for a Bill	18
3.1.25 View Rewards	18
3.1.26 Update Profile	19
3.1.27 Delete Profile	19
3.2 NON-FUNCTIONAL REQUIREMENTS	20
3.2.1 Performance	20
3.2.2 Reliability	20
3.2.3 Availability	20
3.2.4 Security	20
3.2.5 Maintainability	20
3.2.6 Portability	21
4. DESIGN & DEVELOPMENT	21
4.1 SOFTWARE PROCESS MODEL	21
4.2 DELIVERABLE 1	21
4.2.1 Description	21
4.2.2 Design	21
4.2.2.1 Class Diagram	21
4.3 DELIVERABLE 2	25
4.3.1 Description	25
4.3.2 Design	25
4.3.2.1 Class Diagram	25


1. Introduction
This Software Requirements Specifications document contains an in-depth study of the "Advanced Billing System", from a brief synopsis to a detailed exploration of each requirement and its related development procedures. By reading this SRS, you will gain a better understanding of both the scope and complexity behind this project. In this chapter, we will provide our target audience with an elucidated purpose and extent of the project as well as a breakdown of how the SRS document is structured.
1.1 Purpose
Every business relies on its products for success, making staying organized in storage areas a must. Our mission is to develop an efficient system that helps businesses effortlessly monitor and sustain their inventories, enabling them to fulfill both customer demand and supply chain requirements. This SRS document has been created to capture, organize, and showcase the vision behind our project - "Advanced Billing System” - while extensively analyzing all the functional and non-functional requirements. Our SRS document serves as a roadmap to ensure the successful completion of this project, providing crucial information throughout each stage of software development. This SRS document is aimed at both Development and Testing teams, who can use it as a reference guide to ensure that their venture succeeds. A comprehensive SRS document is essential to ensure that all relevant parties, such as executive members and customers, comprehend and evaluate whether the product meets their expectations. Moreover, it will clarify project details to department heads so they can allocate resources effectively in terms of both time and money for optimal results.
1.2 Scope
The "Advanced Billing System" is a web-based application specifically designed to assist small to mid-sized businesses in managing their stock levels while also tracking the inventory movement from their storage. With this easy-to-use system, businesses can easily keep track of what's coming in and going out in real time. This software product allows them to effectively manage and categorize different types of products. With this system, each category will have the ability to add, delete, and update its products in an efficient manner. Furthermore, it is capable of generating stock level reports that notify users when a product's inventory reaches either the expiration or minimum stock levels. This application “notifying the users regarding products” feature allows for streamlined organizing capabilities as well as seamless monitoring of expiry dates.
1.3 Definitions, Acronyms, and Abbreviations
Acronyms SRS – Software Requirement Specifications 
ABS - Advanced Billing System 
User - Any person who is using the system
Admin - Any person in charge of the system's daily operations and who has authority over employees
Employee - Any person who has the privileges to manages the customer.
Stakeholder - Anyone who invests in the project.
1.4 References
•	Abby Jenkins, “What is Inventory Management? Benefits, Types, & Techniques” (2020). https://www.netsuite.com/portal/resource/articles/inventory-management/inventorymanagement.shtml#:~:text=The%20two%20main%20benefits%20of,use%20the%20stock%20y ou%20have.  
1.5 Overview
To guarantee the success of this project and offer a thorough understanding of its functionality, these sections in the SRS document are carefully crafted to provide an extensive overview. This exploration unearths all the key elements that contribute to a product's success, such as its compatibility with existing market solutions and an understanding of user needs. Additionally, it takes into account software engineering components, necessary hardware requirements, and project personnel assumptions which could ultimately modify the product's desired outcome. The SRS document is undeniably the most pivotal component. By collaborating with our project team, we have constructed all necessary requirements to manufacture a valuable product that satisfies user expectations. We have meticulously documented both functional and non-functional needs, in addition to a use case diagram that showcases how users can interact with this system across several scenarios.
2. General Description
This part of the document breaks down the software's features and capabilities, so you can understand how to best use it.
2.1 Product Perspective
This project seeks to build an Advanced Billing System (ABS) online program that can be used by any sized business in order to monitor their stock. While a host of inventory management systems exist, our application seeks to offer an even more effective and efficient solution. Current systems are primarily designed to coordinate warehouses and stores with no concern for customer relations. Although some products do incorporate customers into their inventory management system, these solutions are limited in scope and fail to provide a comprehensive solution for stock control across multiple sites or stores. Generate reliable reports to accurately monitor your inventory on a weekly or monthly basis with ease. Additionally, manage all suppliers without any hassle! This system grants organized control over their operations while drastically reducing the time spent on manual management.
2.2 User Characteristics
Perfectly tailored to small-to mid-sized retail businesses holding various items, this Advanced Billing System requires no complex technical training - anyone familiar with browsing the web can use it without having to learn a new skill set.
2.3 System Environment
Technologies to be used:
•	JAVA 
•	HTML 
•	CSS 
•	WINDOWS OS 10 
•	MYSQL 
Hardware Requirements: 
•	Modern Operating System: Windows 10 
•	x86 64-bit CPU (Intel / AMD architecture) 
•	4 GB RAM 
•	5 GB free disk space 
2.4 Assumptions and Dependencies
To guarantee this application functions properly, we anticipate that the retailer is equipped with a compatible desktop. Additionally, our team plans to implement an open-source database management system like MySQL for user systems since it should be perfectly suitable. Additionally, efficient internet connectivity is essential for the system to run properly.
3. Specific Requirements
3.1 Functional Requirements
 
Figure 1 Use case diagram

3.1.1 Signup
a. Description – Sign-up allows the admin to conveniently create an account in the application by inputting the details like email, password, confirm password, first name, last name, address, phone number etc. on the registration page then by clicking on the ‘Create Account’ button. The system will verify the details. If the details are valid, the system will process the registration and successfully create an account otherwise the system will display an error message. 
b. Actor(s) – Admin
c. Trigger – When the admin hits the "Sign-Up" button. 
d. Conditions 
i. 	Pre – It is necessary that the admin does not already have an account in the system and possess all of the information obligatory to sign up.
ii.	 Post – A message will be shown as “Account Created successfully” and the data will be saved.
e. Exceptions: If the user is experiencing network issues or their system will not respond, or an error occurs while they attempt to create a new account, we kindly ask them to try again.

3.1.2 Login
a. Description – This feature allows the user to login to the system by inputting the email and password on the login page and then by clicking on the ‘Login’ button. These credentials will be authenticated by the system. If credentials are valid, users will be granted access to all services available otherwise the system will display an error message. 
b. Actor(s) – User
c. Trigger – Once the user clicks on the "Login" button.
d. Conditions 
i. Pre - In order to participate in this event, all performers must have access. The user must have a registered account. 
ii. Post – Upon successful authentication, users will be seamlessly transported to their designated homepages.
e. Exceptions: In the event that an application fails to login, whether due to a system failure or disconnection, it will generate an exception and alert you with a message reading "Login Failed: System Error. Please Try Again."

3.1.3 Logout 
a. Description – This feature allows the user to logout from the system by clicking on the ‘Logout’ tab whenever the user desires. 
b. Actor(s) – User 
c. Trigger – Once a user presses the “Logout” button.
d. Conditions 
i. Pre – To access the application, users must log in with their credentials.
ii. Post – The user will be logged out from the page. 
e. Exceptions: whenever the user experiences a connection or system error during their logout process, they will remain on the same page and be presented with an exception message of "Logout Failed, Please Try Again".
 
3.1.4 Create Employee
a. Description – This requirement assists the admin in adding employees to the store by clicking on the ‘Create Employee’ button and then filling out the employee details like name, age, gender, email, address, phone, etc.   
b. Actor(s) –  Admin , Supervisor
c. Trigger – Once an admin clicks the "Create Employee" button.
d. Conditions 
i. Pre - The admin must be logged in. 
ii. Post – After a successful employee addition, they will be presented with options like “Assign Role” while an encouraging message is displayed: “Employee Added Successfully!”
e. Exceptions:  If the admin is unable to locate an employee in the system, either due to technical issues or database malfunctions, then they will be prompted with two options: "Restart Application" or "Try Again".

3.1.5 Update Employee
a. Description – This feature allows the admin to Update Employee Profile accordingly. Admin must be able to open employee profile by selecting an employee from the employees’ page and then clicking on the “Update Employee Profile” button. admin must be able to edit the profile details and click on the ‘save’ button. 
b. Actor(s) –  Admin , Supervisor
c. Trigger – When the admin clicks on “Update Employee Profile”
d. Conditions 
i. Pre - To access the system, an admin must be logged in and select an employee who has already been entered into the database.
ii. Post – A message will be shown as “Employee Updated Successfully”. 
e. Exceptions: Should an admin make an effort to adjust an employee's Profile but the system fails to update, the application will notify them with "Attempt Failed" as feedback.

3.1.6 Delete Employee
a. Description – This feature allows the admin to delete employees. The user must be able to select an employee from the list of employees and open the profile. The user will click on the ‘Delete Employee’ button.
b. Actor(s) – Admin 
c. Trigger – When the admin clicks on the “Delete Employee” button. 
d. Conditions 
i. Pre - For the admin to gain access, they must be logged into the system and an employee profile that is already part of the system must be selected.
ii. Post – A message will be shown as “Employee Deleted Successfully”. 
e. Exceptions: If an admin attempts to delete an employee but the system fails due to some unforeseen issue, then the application will advise them to “Retry Deleting the Employee”.

3.1.7 Create Customer
a. Description – The admin or Employee must be able to create a customer by clicking on the “Create Customer” button from the customers’ page. The admin or Employee will enter customer details like customer name, address, phone number, email, etc. then click on the “Create” button. 
b. Actor(s) – Admin, Employee, Supervisor
c. Trigger – When the admin or Employee clicks on the “Create Customer” button. 
d. Conditions 
i. Pre - The admin or Employee must be logged in. 
ii. Post – After a successful customer addition, an encouraging message is displayed: “Customer Created Successfully!”
e. Exceptions: When an admin attempts to create a customer but the system fails due to some  issue, then the application will advise them to “Retry Creating a Customer”.

3.1.8 Delete Customer
a. Description –This feature allows the admin or supervisor to delete customer. The user must be able to select a customer from the list of customers and open the profile. The user will click on the “Delete Customer” button. The system will prompt a dialog box to confirm if the user wants to delete the customer. Admin or supervisor will click on the ‘Confirm’ button. 
b. Actor(s) – Admin, Supervisor
c. Trigger – When the admin or supervisor clicks on the “Delete Customer” button. 
d. Conditions 
i. Pre - For the admin or supervisor to gain access, they must be logged in and a customer profile that is already part of the system must be selected.
ii. Post – A message will be shown as “Customer Deleted Successfully”. 
e. Exceptions: When an admin attempt to delete an employee but the system fails due to some  issue, then the application will advise them to “Retry Deleting the Customer”.

3.1.9 View Employee
a. Description – The admin can view employees by selecting an employee from the list of the employees then clicking on the ‘View Employee’ button. 
b. Actor(s) – Admin, Supervisor
c. Trigger – When the admin clicks on the “View Employee” button. 
d. Conditions 
i. Pre - For the admin to gain access, they must be logged in and an employee profile that is already part of the system must be selected.
ii. Post – A message will be shown as “View Employee Profile”. 
e. Exceptions: If an admin attempts to view an employee but the system fails due to some unforeseen issue, then the application will advise them to “Try Again”.
 
3.1.10 Search Employee
a. Description – This function allows the admin to search employees by inputting the employee name or email in the search bar on the employees page and then by clicking on the “Search Employee” button.
b. Actor(s) – Admin
c. Trigger – When the admin clicks on the “Search Employee” button. 
d. Conditions 
i. Pre - The admin must be logged in. 
ii. Post – A message will be shown as “Employee List”. 
e. Exceptions: If an admin attempts to search an employee but the system fails due to some unforeseen issue, then the application will advise them to “Try Again”.

3.1.11 Search Customer
a. Description – This feature allows the admin or Employee to search customer by inputting customer name or email in the search bar and then by clicking on the “Search Customer” button from the customers’ page. 
b. Actor(s) – Admin, Supervisor, Employee
c. Trigger – When the admin or Employee clicks on the “Search Customer” button. 
d. Conditions 
i. Pre - The admin or Employee must be logged in.
ii. Post – A message will be shown as “Customer List”. 
e. Exceptions: If an admin attempts to search a customer but the system fails due to some  issue, then the application will advise them to “Try Again”.

3.1.12 Add Shifts
a. Description – The admin can add new shifts for employees from the schedule page. Admin will go to a shift and then click on the “Add shifts” button. admin will select existing employees from the list and then click on the “Add” button.
b. Actor(s) – Admin, Supervisor
c. Trigger – When the admin clicks on “Add shifts”. 
d. Conditions 
i. Pre - In order to add a shift, the admin must first log in and then choose an existing employee from within the system.
ii. Post – Congratulations! You have successfully added a shift.
e. Exceptions: In the event that an admin is unsuccessful in adding an employee shift to the system due to program failure, the application will inform them to simply "Try Adding Again".

3.1.13 Update Shifts
a. Description – The admin can update shifts for employees by selecting an employee from the list of existing employees. The admin will open shift details and edit it then click on the “Update shift” button. 
b. Actor(s) – Admin, Supervisor
c. Trigger – When the admin clicks on “Update shifts” 
d. Conditions 
i. Pre - To update an employee's assigned shift, the admin must first log in to the system and select a currently existing employee.
ii. Post – A message will be shown as “Shift Updated Successfully”. 
e. Exceptions: If the shift is not updated due to any database connection loss or system failure, then a message will be displayed prompting users to "Update Again".

3.1.14 Delete Shifts
a. Description – This feature allows the admin to delete any employee's shift from the company schedule. Admin will open the schedule page and select an employee. A list of shifts will be shown to the admin. Admin will click on the “Delete Shifts” button.
b. Actor(s) – Admin, Supervisor
c. Trigger – When the admin clicks on “Delete Shifts”. 
d. Conditions 
i. Pre - As an admin, you must log in to the system and select an employee already registered with assigned shifts if you wish to delete them.
ii. Post – A message will be shown as “Shift Deleted Successfully”. 
e. Exceptions: In the event that a delete action fails due to an error, users will be kept on the same page with a prompt message of "Delete Failed - Try again" so they can attempt it once more.
  
3.1.15 Generate Stock Report
a. Description – This function is integral in keeping an eye on the inventories of our stock, as it allows us to easily identify products that are below their individual minimum balance. Keeping track of this information helps us ensure that customers always have access to what they need. The admin will go to the reports page and click on the “Generate Stock Report” button. The report will be generated and shown to the admin. 
b. Actor(s) – Admin 
c. Trigger – By tapping on the “Generate Stock Report” button, users can launch this event.
d. Conditions 
i. Pre - Before producing the report, it's essential to make sure that the inventory count is up-to-date.
ii. Post – Following the event, a report was generated successfully and was ready to be viewed.
e. Exceptions: When the connection between a database and system is lost, data retrieval may become impossible even if there are stored files. To alert users of this issue and help them resolve it, a message -- “Refresh the Application and Try again” -- should be visible onscreen.

3.1.16 Generate Daily Report
a. Description – This function is integral in keeping an eye on the inventories of our stock and sale purchase on daily basis. The admin will go to the reports page and click on the “Generate Daily Report” button. A report will be generated and shown to the admin.
b. Actor(s) – Admin, Supervisor, Employee
c. Trigger – By clicking on the “Generate Daily Report” button, users can launch this event.
d. Conditions 
i. Pre - Before producing the report, it's essential to make sure that the inventory count is up-to-date.
ii. Post – Following the event, a report was generated successfully and was ready to be viewed.
e. Exceptions: When the connection between a database and system is lost, data retrieval may become impossible even if there are stored files. To alert users of this issue and help them resolve it, a message -- “Refresh the Application and Try again” -- should be visible onscreen.

3.1.17 Make Batch Close
a. Description – This feature allows an employee to close all completed transaction records TODO: write more details about store closure.  
b. Actor(s) – Employee, Admin , Supervisor
c. Trigger – When the employee clicks on the “Make Batch Close” button. 
d. Conditions 
i. Pre - For the admins to gain access, they must be logged in.
ii. Post – A message will be shown as “Batch Close Successfully”. 
e. Exceptions: When an employee attempt to close the batch but the system fails due to some  issue, then the application will advise them to “Retry”.

3.1.18 Add Item to Inventory
a. Description – This requirement allows the admin and supervisor to add an item to the store inventory under a particular category. The admin and supervisor will go to the inventory page and select a category then click on the “Add Item” button. Admin and supervisor will enter item details then click on the ‘Save’ button. 
b. Actor(s) – Admin, Supervisor
c. Trigger – The user clicks on the “Add Item” button to trigger the event. 
d. Conditions 
i. Pre - To add items, users must designate a particular category for them to be sorted into.
ii. Post – Upon entering the requested information, a  new item is generated in that category. The user can be redirected to the Inventory/Stock Monitoring/management page where they can view the remaining inventory.
e. Exceptions: If the user attempts to add an item, yet it is unsuccessful due to a system error, this qualifies as an exception and an appropriate message will appear. The user will be notified with "Add Failed. Try again" in order to rectify the situation.

3.1.19 View Inventory
a. Description – This feature assists users to view inventory by clicking on the “View Inventory” button. All items under each category will be shown to the user, showcasing all of its information with impressive accuracy.
b. Actor(s) – Admin, Supervisor, Employee
c. Trigger – The user can trigger the event by simply clicking on the “View Inventory” button.
d. Conditions 
i. Pre - There must be items uploaded in the system prior to this event.
ii. Post – After this event is searched, the item is displayed to the user successfully. 
e. Exceptions: Though an item may be located in the system, there are cases where the view function does not work due to a technology malfunction or connection issue. In these instances, you will see a message appear saying: "Refresh and Try again".

3.1.20 Update Inventory
a. Description – The Update Inventory feature allows users to effortlessly modify details and stock levels for any item categorized in the system. The admin will open an item and click on "Update Inventory". The admin will edit the details of the item and then save it by clicking on the “Save” button.
b. Actor(s) – Admin , Supervisor
c. Trigger – Triggering the event is effortless when a user simply clicks on the "Update Inventory" button.
d. Conditions 
i. Pre - There must be an inventory added prior to this event. 
ii. Post – After this event, the inventory is updated successfully. 
e. Exceptions: If an issue with the system arises and a user's category update is not properly stored in the database, then an exception will take place. An error message will appear onscreen prompting the user to "Update Failed: Try Again."


3.1.21 Make Billing
a. Description – This feature assists the employee to create a bill for a particular item by clicking on the “Make Billing” button from the billing page and inputting billing details for items. After adding billing details, the user will click on the “Save” button to save bill details.
b. Actor(s) –  Supervisor, Employee, Admin
c. Trigger – The user can trigger the event by simply clicking on the “Make Billing” button.
d. Conditions 
i. Pre - There must be item price details uploaded in the system prior to this event.
ii. Post – After this event is searched, the bill is displayed to the user successfully. 
e. Exceptions: Though the bill may be located in the system, there are cases where the view function does not work due to a technology malfunction or connection issue. In these instances, you will see a message appear saying: "Refresh and Try again".
    
3.1.22 View Bill
a. Description – This feature allows the customer to view the bill for the items they have purchased by clicking on the “View Bill” button from the purchases page. 
b. Actor(s) – Customer
c. Trigger – The user can trigger the event by simply clicking on the “View Bill” button.
d. Conditions 
i. Pre - There must be an item purchased from the system prior to this event. 
ii. Post – After this event is searched, the bill is displayed to the user successfully. 
e. Exceptions: Though the bill may be located in the system, there are cases where the view function does not work due to a technology malfunction or connection issue. In these instances, you will see a message appear saying: "Refresh and Try again".
 
3.1.23 Download Bill
a. Description – This feature assists the customer to download the bill. The customer must be able to go to the purchases page and then open an item they have purchased. The system will display the bill for the item with download option at the bottom to download the bill. The customer then clicks on the “Download Bill” button.
b. Actor(s) – Customer
c. Trigger – The user can trigger the event by simply clicking on the “Download Bill” button.
d. Conditions 
i. Pre - There user must be logged in.
ii. Post – After this event is searched, the bill is downloaded successfully. 
e. Exceptions: In case of any error, you will see a message appear saying: "Refresh and Try again".

3.1.24 Search for a Bill
a. Description – This feature enables customers to search for a bill for a particular item by inputting the bill number in the search bar and then by clicking on the “Search” button.
b. Actor(s) – Customer
c. Trigger – The user can trigger the event by simply clicking on the “Search Bill” button.
d. Conditions 
i. Pre – The user must be logged in.
ii. Post – After this event is searched, the bill is displayed to the user successfully. 
e. Exceptions: In case of any error, you will see a message appear saying: "Refresh and Try again".

3.1.25 View Rewards
a. Description – This feature assists customers to see any discount or reward against the purchase. The customer must be able to click on the “Purchases” tab. A list of purchases made by the customer would be displayed. The customer will open a purchase and then click on the “View Rewards” button.
b. Actor(s) – Customer
c. Trigger – The user can trigger the event by clicking on the “View Rewards” button.
d. Conditions 
i. Pre - The user must be logged in.
ii. Post – After this event is searched, the rewards is displayed to the user successfully. 
e. Exceptions: In case of any error, you will see a message appear saying: "Refresh and Try again".
".
 
3.1.26 Update Profile
a. Description – This feature allows customers to update their profiles by clicking on the profile icon then by clicking on the “Update Profile” button. Profile details will be displayed to the customer. The customer must be able to edit details and then click on the ‘Save’ button.
b. Actor(s) – User
c. Trigger – The user can trigger the event by clicking on the “Update Profile” button.
d. Conditions 
i. Pre – The user must be logged in.
ii. Post – After this event, the updated profile is displayed to the user successfully. 
e. Exceptions: Though an item may be located in the system, there are cases where the view function does not work due to a technology malfunction or connection issue. In these instances, you will see a message appear saying: "Refresh and Try again".

3.1.27 Delete Profile
a. Description – This feature assists users to Delete their profile by clicking on the profile icon. The profile page will be displayed to the user. The user will click on the “Delete Profile” button.
b. Actor(s) – User
c. Trigger – The user can trigger the event by simply clicking on the “Delete Profile” button.
d. Conditions 
i. Pre – The user must be logged in.
ii. Post – After this event, the profile update is displayed to the user successfully. 
e. Exceptions: Though an item may be located in the system, there are cases where the view function does not work due to a technology malfunction or connection issue. In these instances, you will see a message appear saying: "Refresh and Try again".

3.2 Non-Functional Requirements
3.2.1 Performance
In conventional internet connection, this project is specifically designed to load within 5-7 seconds and can handle multiple user requests simultaneously. This includes support for managers, employees, and other users accessing the website at once. To prevent bottlenecks and consequently boost the system's performance, advanced caching techniques such as database caching and network caching will be utilized. Furthermore, comprehensive tests to ensure optimal performance during every stage of development are in place.
3.2.2 Reliability
During the development phase, our team will prioritize creating optimized codes with minimal errors and bugs. Additionally, we will frequently test the product to determine its potential failure rate. To measure the overall failure rate, we must take into account all critical defects. Our mission is to construct a trustworthy system by thoroughly testing our code and thus achieving an optimal low failure rate.
3.2.3 Availability
Through the RIMS application, clients are able to access our reliable and regularly tested services 24/7. In rare cases of server or connection errors, we guarantee uninterrupted availability that can be depended on. By manually testing the software regularly, our development team is making sure that system outages are a thing of the past. In any case, where we experience an issue, they will resolve it as quickly and efficiently as possible to ensure minimal disruptions in service.
3.2.4 Security
To ensure the utmost safety of our system, we have instituted various security measures such as limited user access rights, individualized credentials for each user, and a secure password policy. To guarantee a secure software system, standard web application security policies will be strictly adhered to throughout the development process and regular security tests will be conducted.
3.2.5 Maintainability
When designing the RIMS project, we always keep in mind that our client's needs may change or evolve over time. The system's framework is designed to be easily adapted and modified as those specific future requirements arise. This web application is highly adaptable to any shifting environment, and its software will be upgraded at regular intervals in order for the system to remain up-to-date. As a result, users can stay informed of the latest updates without worry or hassle.
3.2.6 Portability
Seamlessly portable across browsers and easy to deploy, this application can be accessed and managed via the internet with ease on any user's system. Thanks to its open-source technologies such as HTML, CSS, and Java which are freely available across a variety of operating systems, this program is highly portable.
4. Design & Development
4.1 Software Process Model
The process model that we have chosen for our web application development is Scrum model. The principles of scrum model best fit our requirements. We work on multiple aspects each time like planning, designing, refining, implementation, testing and evaluation. The time box of our sprint is 2 weeks. We assign each user story based on feasibility and capacity of each team member. We use GIT as Version control system to merge our tasks after each sprint. To keep up with other team members and to avoid rework we have daily standup's from 7:00PM to 7:30PM.
4.2 Deliverable 1
4.2.1 Description
For this deliverable, we decided on our initial design and process model and started working on our first software increment. Some of the features we started working on are user login, logout, signup, forgot username, forgot password, create Employee, create Customer. We started constructing the controls to route over various application components and the models that describe the application entities.
4.2.2 Design
4.2.2.1 Class Diagram

The class diagram shown below will allow the user to login into the application to access its services. Whenever the user interacts with the system, homepage will be displayed and if the user wants to access all the services of the system they can either register or login. If the user chooses to register then CommonloginController will process registration request with validating the inputs by delegating responsibility to CommonloginService class, CommonloginService then delegates the task of capturing the user to persistence which is CommonloginRepo else if the user choose to login then the CommonloginController will process login request and redirect the request based on the user type to the user specific controllers which are AdminController, EmployeeController, CustomerController after authentication, which is taken care by CommonloginService class. Incase user forgets his username or password then he can choose those services available on login page and the request will be redirected to CommonloginService for helping user for retrieving their username and recovering their password. For supporting all these services we had used an entity called UserModel. To create a new Employee, admin will login into the system and system will invoke the employeeController which will create new employee in the system. To create a Customer, admin and employee will login into the system and system will invoke any one of the EmployeeController or AdminController which will call the EmployeeService.

 


4.2.2.2 Sequence Diagram
The Sequence diagram shown below will have the Admin, commonLoginController, commonLoginService, AdminController and AdminService.
 













4.2.3 Development 
		4.2.3.1 Description

 



 
 
4.3 Deliverable 2

4.3.1 Description

For this deliverable , we decided on implementation of Admincontroller ,AdvancedBilling SystemController and EmployeeController as a part of second incrementation. Some of the features we worked on are updateEmployee , deleteEmployee , generateStockReports , addShifts and we also worked on the associated UI components.

GitHub Link: -

https://github.com/jahnaviChintalacheruvu/AdvancedBillingSystem.git

4.3.2 Design

4.3.2.1 Class Diagram

The Class diagram extends the previous functionalities that based on the login credentials given by the user, they will be routed to their particular homepage, and it is taken care by the classes which are AdminController, AdvancedBillingSystemController, EmployeeController. Consider if a user had entered an admin credentials, then will be redirected to AdminController where the user will be shown the admin home page and admin functionalities. If a user had entered an employee credentials, then will be delegated to EmployeeController where the user will be shown the employee page and employee functionalities . If Employee wants to getDailyReport, closeBatch, viewInventory or  updateProfile then the flow will be routed to EmployeeService and based on the action done the data will be delegated to respected repo which are as follows AdminRepo, EmployeeRepo, BillRepo, CustomerRepo, ReportRepo, InventoryRepo, RewardRepo. To support the storage and retrieval of data we have created the models which are AdminModel, EmployeeModel, BillModel, CustomerModel, ReportModel, InventoryModel, RewardModel.
 






