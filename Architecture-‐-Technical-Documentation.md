# <u> Architecture </u> # 
In this section, we provide an overview of the architecture of our software system. We'll discuss the high-level structure, components, and technologies used in its development. Understanding the architecture is essential for grasping how the system functions and how its various parts interact. Let's dive in and explore the architecture behind our project.

## 1. Overview ##
Our software system follows a modular architecture, organized into distinct folders to manage different aspects of functionality.

<b> DAO (Database Access Objects) </b>
This folder contains classes responsible for communicating with the database. These classes handle tasks such as retrieving data from the database, updating records, and performing other database operations. They serve as the bridge between the application and the database, facilitating seamless data access.

<b> Model  </b>
The Model folder houses essential classes that define the core functionality of the application. These classes encapsulate business logic and data manipulation operations. Additionally, the ModelBuilder orchestrates the interaction between DAO classes and model classes, ensuring that data flows smoothly between the database and the application.

<b> UI (User Interface) </b>
The UI folder adopts the View-Controller architecture to manage the user interface components.

- Controller: Contains classes that handle user interactions and application logic. When users interact with the application, such as clicking buttons or submitting forms, the Controller classes respond accordingly, orchestrating the flow of data and actions within the application.

- Helper: Similar to Controllers but focused on reusable functionalities. Helper classes encapsulate common tasks or behaviors that are used across multiple parts of the application.

- Views: Represents the frontend components visible to users. These classes define the various views and interfaces that users interact with. Views are responsible for presenting data to users and capturing user input.

---

This architecture promotes separation of concerns and modularity, allowing for easier maintenance, testing, and scalability of the application. The clear organization of classes into distinct folders facilitates collaboration among developers and ensures a structured approach to software development.

---
## 2. Database ##
### Why Azure? ###
Welcome to the Database Setup section of the developer documentation. In this section, we will cover the setup and configuration of the MySQL database hosted on Microsoft Azure, which serves as the backbone of our application's data management system.

Our decision to leverage Azure for hosting our MySQL database stems from the platform's robust features and benefits, tailored to meet the specific needs of our project. Azure offers unparalleled security and compliance measures, utilizing advanced machine learning algorithms to automatically detect and mitigate potential data threats. With built-in security updates and continuous monitoring, Azure provides a secure environment for storing and managing sensitive data, alleviating concerns about data security and compliance.

Additionally, Azure provides seamless data backup and disaster recovery solutions, minimizing the risk of data loss in the event of faults or system failures. The ability to restore data quickly and efficiently ensures business continuity and reliability, crucial factors in maintaining the integrity of our application's data.

Furthermore, Azure eliminates the need for costly hardware investments and maintenance, offering a cost-effective solution for hosting our database in the cloud. By leveraging Azure's infrastructure-as-a-service (IaaS) model, we can focus on developing and enhancing our application without the overhead of managing hardware resources, reducing both upfront and ongoing operational costs.

In this section, we will provide the SQL code for creating the necessary database tables, along with an overview of the database content and structure. By following these instructions, developers can effectively set up and configure the database environment required for developing and deploying our application.

Let's dive into the details of the database setup and explore the features and capabilities of our MySQL database hosted on Microsoft Azure.

---
<b> Before delving into the details of the database table creation, this Entity Relationship Diagram might help you with a general understanding of the database structure. </b>

![Test](https://github.com/TimeLegend35/ATDIT2_Group_2/assets/111048739/fb8e7dc7-367e-427b-abf9-b275404d6861)

---
### SQL Code and Content ###
This section presents the SQL code, we used for creating the database tables, along with the explanation of unknown parts, followed by the content of the created tables.

<b> 1. Child Table </b>
This table holds details about the students attending the school. Each student is identified by a unique student_id. Additionally, the table stores information such as the student’s class_level, given_name, surname, age, and indicators for compulsory school attendance and eligibility for extracurricular Care Offers. The attribute class_level is a foreign key from the class class_level. The child entity serves as the cornerstone of the entire database structure. It maintains connections with numerous other tables, reflecting its pivotal role within the system. A child is inherently associated with various aspects such as class_level, parent, and care_offer. These interdependencies underscore the significance of the child entity, making it one of the central and indispensable components of the database.

<b> 2. Parent Table</b>
The parent table is currently needed, for creating a connection between a child and its parent. It stores information about the parents or legal guardians of the students, including the primary key, parent_id, which identifies every parent. Additionally, personal information such as given_name, surname, and city_of_residence are included. This connection between a parent and its child is important, due to the functionality care_offer. In this case, a parent can register its child to a care offer, for which it must be clear, what the children of the parent are. 

<b> 3. Employee Table </b>
The employee table contains information about the school staff, meaning teachers, administrators, and other employees. Each employee is identified by a unique employee_id as a primary key. The table also includes the given_name and surname of each employee. The employees are necessary for being assigned as supervisors at the care offers. Of course, after some time they also will be getting more and more functionalities but for now, that’s what they are used for.

<b> 4. Class Level Table </b>
This table is essential for categorizing the different children to their assigned class_level more known as class level (Klassenstufe). It includes every class level between 0 and 4 (0 is needed for unusual cases) and has the primary key class_level, as it undisputably identifies every class level. The class_size is needed for defining how many children can be assigned to one class. The whole class is very much needed for our care offers, as the care offers have different restrictions, regarding the class level.

<b> 5. Care Offer Table </b>
This table contains information about extracurricular care offers available to students. Each care offer is identified by a unique care _offer_id. Additionally, the table gets the youngest_class_level and oldest_class_level from the class class_level (foreign key). Those attributes are needed for restricting the different care offers to specific class levels. Moreover, the attribute supervisor_employee_id is pulled from the class employee. The table is essential to the one functionality that we implemented, the registration of a care offer.

<b> 6. Parent-Child Assignent Table </b>
This table manages the relationship between parents and their children who attend the school. It stores pairs of parent IDs and child IDs, indicating which children are associated with each parent.

<b> 7. Child-Care Offer Assignment Table </b>
This table manages the assignment of students to extracurricular care offers. It stores pairs of student IDs and care offer IDs, indicating which students are enrolled in each care offer.

---

## 3. DAO ##
As a reminder, a brief description of what the purpose of DAO classes is:

This folder contains classes responsible for communicating with the database. These classes handle tasks such as retrieving data from the database, updating records, and performing other database operations. They serve as the bridge between the application and the database, facilitating seamless data access.

---

#### <u> CareOfferDAO </u> ####

<b> Purpose </b>
The CareOfferDAO class is responsible for managing database interactions related to care offers within the school system. It provides methods to retrieve care offer data from the database.

<b> Attributes/Properties </b>
    - Static final Logger logger: Logger object for logging messages and exceptions.

<b> Methods </b>
1. get (int careOfferId):

    - Purpose: Retrieves a single care offer from the database based on the provided care offer ID.
    - Output: A list containing the retrieved care offer data as objects. If no care offer is found, an error message is printed 

2. write (List<Object[]> targets):
    - Purpose: Updates multiple care offers in the database with the provided data.
    - Output: Returns the number of executions performed on the database, providing feedback on the success or failure of the update operations.

3. getCareOffersIdsForStudent (int studentId):
    - Purpose: Retrieves all care offers associated with a specific student from the database. This is used in cases, where a student wants to view all his registered care offers
    - Output: A list containing the retrieved care offer data as objects.

4. getAllCareOffers ():
    - Purpose: Retrieves all care offers from the database. This is needed for displaying every care offer in our “marketplace”. 
    - Output: A list containing the retrieved care offer data as objects.

<b> Dependencies </b>
The CareOfferDAO class interacts with the DatabaseInteractions interface to execute database queries.
It also communicates with the CareOffer, Supervisor, and Teacher classes to retrieve care offer-related data from the database

---





