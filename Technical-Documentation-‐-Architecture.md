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

### <u> CareOfferDAO </u> ###

<b> Purpose: </b>
The CareOfferDAO class is responsible for managing database interactions related to care offers within the school system. It provides methods to retrieve care offer data from the database.

<b> Attributes/Properties: </b>

    - Static final Logger logger: Logger object for logging messages and exceptions.

<b> Methods: </b>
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

<b> Dependencies: </b>

The CareOfferDAO class interacts with the DatabaseInteractions interface to execute database queries.
It also communicates with the CareOffer, Supervisor, and Teacher classes to retrieve care offer-related data from the database

---

### <u> DBConnector </u> ###

<b> Purpose: </b>
The DBConnector class is responsible for establishing a connection to the database, executing SQL queries, and handling database-related errors.

<b> Attributes/Properties: </b>

    - Connection connection:  represents the database connection.

    - Static DBConnector instance: Singleton instance of the “DBConnector” class.

    - Static final Dotenv env: Dotenv instance for accessing environment variables

    - Static final Logger logger: Logger object for logging messages and exceptions.

<b> Methods: </b>
1. getInstance ():
    - Purpose: Returns a single instance of the DBConnector class, ensuring only one instance is created throughout the application. 
    - Output: Returns the single instance of the DBConnector class.

2. connect ():
    - Purpose: Establishes a connection to the database using the provided connection URL. Is used every time, a connection is to be established.
    - Output: Returns a Connection object representing the established database connection:

3. close ():
    - Purpose: Closes the database connection. Is used every time, a connection is to be closed.
    - Output: None

4. scheduleReconnection ():
    - Purpose: : Attempts to reconnect to the database in case of connection failure.
    - Output: Returns the Connection object upon successful reconnection, or null if reconnection fails.

5. executeQuery (String sql, Object[] params):
    - Purpose: Executes an SQL query with prepared statements and retrieves the results. Is used every time, information is to be gathered from the database. Then, the queries are executed and the information is retrieved
    - Output: Returns a list of object arrays containing the results of the query.

6. executeUpdate (String sql, Object[] params):
    - Purpose: Executes an SQL update statement with prepared statements. Is used every time, the database is to be updated. Then, the queries are executed and the information is updated in the database.
    - Output: Returns the number of rows affected by the update operation.

<b> Dependencies: </b>

The DBConnector class relies on external libraries like Dotenv for loading environment variables and utilizes helper classes such as DialogHelper for displaying error alerts. It interacts with other classes within the application to retrieve and manipulate data stored in the database.

---

### <u> ParentDAO </u> ###

<b> Purpose: </b>
The ParentDAO class is responsible for retrieving parent information from the database.

<b> Attributes/Properties: </b>

    - Static final Logger logger: Logger object for logging messages and exceptions.

<b> Methods: </b>
1. get (int parentId):
    - Purpose: Retrieves parent information from the database based on the provided parent ID. Literally a getter for all the information, saved in the parent object.
    - Output: Returns a list of object arrays containing the parent information.

<b> Dependencies: </b>

The ParentDAO class depends on the DBConnector class for executing SQL queries and handling database interactions. It interacts with other classes within the application to retrieve parent information from the database.

---

### <u> StudentDAO </u> ###

<b> Purpose: </b>
The StudentDAO class manages interactions with the database related to student data.

<b> Attributes/Properties: </b>

    - Static final Logger logger: Logger object for logging messages and exceptions.

<b> Methods: </b>
1. get (int parentId):
    - Purpose: Retrieves student's information from the database based on the provided parent ID. Literally a getter for all the information, saved in the student object.
    - Output: Returns a list of object arrays containing the student's information.

2. write (List<Object[]> targets):
    - Purpose: Updates student data in the database.
    - Output: Returns the number of executions performed on the database, providing feedback on the success or failure of the update operations.

3. getStudentsIdFromParent 
    - Purpose: Retrieves the IDs of students associated with a specific parent from the database. This is needed to make the connection between a student and its parent
    - Output: Returns a list of object arrays containing the student IDs.

4. removeChildFromCareOffer (int student_ID, int careOffer_ID):
    - Purpose: Removes a student from a care offer in the database. This is needed when a parent wants to remove its child from a care offer.
    - Output: None

5. addChildFromCareOffer (int student_ID, int careOffer_ID):
    - Purpose: Adds a student to a care offer in the database. This is needed when a parent wants to register its child to a care offer.
    - Output: None

<b> Dependencies: </b>

The StudentDAO class relies on the DBConnector class for executing SQL queries and managing database connections. It interacts with other classes within the application to perform operations related to student data in the database.

---

## 4. Model ##
As a reminder, a brief description of what the purpose of the model classes is: 
The Model folder houses essential classes that define the core functionality of the application. These classes encapsulate business logic and data manipulation operations. Additionally, the ModelBuilder orchestrates the interaction between DAO classes and model classes, ensuring that data flows smoothly between the database and the application.

--- 

### <u> ModleSyncRequirements </u> ###
The ModelSyncRequirements interface outlines the synchronization requirements for models within the school application: It defines a contract that models in the school application must adhere to to synchronize their data with the database.

---

### <u> ModelBuilder </u> ###

<b> Purpose: </b>
The ModelBuilder class is responsible for building data models of parents, students, and care offers based on database information.

<b> Attributes/Properties: </b>

    - Static final Session session: Session object for managing session data.

    - Static final ParentDAO parentDAO: ParentDAO object for accessing parent data from the database.

    - Static final StudentDAO studentDAO: StudentDAO object for accessing parent data from the database.

    - Static final CareOfferDAO careOfferDAO: CareOfferDAO object for accessing parent data from the database.

    - Static final Logger logger: Logger object for logging messages and exceptions.

<b> Methods: </b>
1. buildSessionData():
    - Purpose: Populates session data with care offers fetched from the database.
    - Output: None

2. buildModelFromParent (int id):
    - Purpose: Adds a student to a care offer in the database. This is needed when a parent wants to register its child to a care offer. 
    - Output: Returns a Parent instance with associated child students.

3. buildModelFromStudent (int id):
    - Purpose: Builds a data model starting from a student ID.
    - Output: Returns a Student instance with associated care offers.

4. buildParent (int parentId)
    - Purpose: Builds a Parent object based on the provided parent ID.
    - Output: Returns a Parent instance with data fetched from the database.

5. buildStudent( int studentId):
    - Purpose: Builds a Student object based on the provided student ID. 
    - Output: Returns a Student instance with data fetched from the database.

6. buildCareoffer (Object[] row):
    - Purpose: Builds a CareOffer object based on the database row.
    - Output: Returns a CareOffer instance with data fetched from the database.

7. buildServiceListForStudent (int studentId):
    - Purpose: Builds a list of Service objects associated with a student.
    - Output: Returns a list of Service instances.

<b> Dependencies: </b>

The ModelBuilder class depends on the ParentDAO, StudentDAO, and CareOfferDAO classes for accessing database information. It interacts with the Session class for managing session data and the Logger class for logging messages and exceptions.

---

### <u> User </u> ###

<b> Purpose: </b>
The User class represents a generic user in the system.

<b> Attributes/Properties: </b>
    - int id: Integer representing the user ID.

    - String first_name: String representing the first name of the user.

    - String last_name: String representing the last name of the user.

    - Calendar birthday: Calendar object representing the birthday of the user.

    - String residence: String representing the residence of the user.

    - List<Notifikations> notifications: List of Notification objects containing notifications for the user.

<b> Methods: </b>
The class User consists of a getter and setter for the attributes: id, first_name, last_name, and residence. Due to the simplicity of such methods, we will not delve deeper into their features.

<b> Dependencies: </b>

The User class depends on the Notification class to manage notifications for the user.

---

### <u> Parent </u> ###

<b> Purpose: </b>
The Parent class represents a parent entity in the school management system. It encapsulates information about parents, such as their personal details and their associated children.

<b> Attributes/Properties: </b>

None

<b> Methods: </b>
1. getChildren():
    - Purpose: Retrieves the list of children associated with the parent.
    - Output: Returns a list of Student objects representing the children.

2. setChildren(List<Student> children):
    - Purpose: Sets the list of children associated with the parent. 
    - Output: List of Student objects representing the children.

<b> Dependencies: </b>

The Parent class depends on the ParentDAO class for accessing parent-related data from the database.

--- 

### <u> Student </u> ###

<b> Purpose: </b>
The Student class represents a student entity in the school management system. It encapsulates information about students, such as their personal details, enrollment status, and service registrations.

<b> Attributes/Properties: </b>

    -boolean compulsorySchooling: Boolean indicating whether the student is subject to compulsory schooling.

    - boolean rightOfService: Boolean indicating whether the student has the right to access school services.

    - Sclass sclass: Sclass object representing the class the student belongs to.

    - int age: Integer representing the age of the student.  

    - int classYear: Integer representing the academic year the student is enrolled in.

    - List<Service> serviceList: List of Service objects representing the services the student is registered for.

    - List<Grades> grades: List of Subject objects representing the grades/subjects of the student.

    - static final Logger logger: Logger object for logging messages and exceptions.

    - static final Session session: Session object for managing session-related data.

    - static final StudentDAO studentDao: StudentDAO object for database interactions related to students.

    - static final CareOfferDAO careOfferDao: CareOfferDAO object for database interactions related to care offers.

<b> Methods: </b>
1. deregisterStudentFromService (CareOffer careOfferToRemove):
    - Purpose: Deregisters the student from a particular care offer
    - Output: None

2. registerStudentFromService (CareOffer careOfferToAdd):
    - Purpose: Registers the student for a particular care offer
    - Output: None

3. isRightOfService (CareOffer careOffer):
    - Purpose: Checks if the student has the right to access a particular care offer
    - Output: Boolean indicating whether the student has the right.

4. isRegisteredForOffer (CareOffer careOffer):
    - Purpose: Checks if the student is registered for a particular care offer
    - Output: Boolean indicating whether the student is registered.

5. update ():
    - Purpose: Updates the student's information in the database.
    - Output: None

6. updateServiceRegistrations ():
    - Purpose: Updates the student's service registrations in the database.
    - Output: None

The other methods (mostly getters and setters) are self-explanatory. 

<b> Dependencies: </b>

The Student class relies on several other classes for its functionality. It depends on the CareOfferDAO class to access care offer-related data from the database and indirectly relies on the DBConnector class, as CareOfferDAO uses it to establish database connections. Additionally, it depends on the LanguageHelper class for language-related functionalities, the Session class for managing session-related data, and the StudentDAO class for accessing student-related data from the database.

---

### <u> Teacher </u> ###

<b> Purpose: </b>
The Teacher class represents a teacher in the school management system.

<b> Attributes/Properties: </b>

    - List<Sclass> sclassList: A list of Sclass objects representing the classes assigned to the teacher.

<b> Methods: </b>
No used/needed methods available

<b> Dependencies: </b>

The Teacher class has a composition relationship with the Sclass class, as it contains a list of Sclass objects representing the classes taught by the teacher.

---

### <u> Supervisor </u> ###

<b> Purpose: </b>
The Supervisor class represents a supervisor in the school management system.

<b> Attributes/Properties: </b>

    - List<Service> offeredServices: A list of Service objects representing the services offered by the supervisor.

<b> Methods: </b>
None

<b> Dependencies: </b>

The Supervisor class has a composition relationship with the Service class, as it contains a list of Service objects representing the services offered by the supervisor.

---

### <u> CareOffer </u> ###

<b> Purpose: </b>
The CareOffer class represents a care offer within the school management system.

<b> Attributes/Properties: </b>

    - static final Logger logger: Logger object for logging messages and exceptions.
    - static final CareOfferDAO careOfferDao: CareOfferDAO object for database interactions related to care offers.


<b> Methods: </b>
1. update ():
    - Purpose: Updates the care offer’s information in the database.
    - Output: None

<b> Dependencies: </b>

The CareOffer class depends on the following classes:

- CareOfferDAO: For database operations related to care offers.
- DBConnector: For logging purposes.
- LanguageHelper: For accessing language-related functionalities


---

### <u> Service </u> ###

<b> Purpose: </b>
The Service class represents a service offered within the school management system. It encapsulates details about various services, including their name, description, supervisors, available seats, and scheduling information.

<b> Attributes/Properties: </b>
The class Service includes many new attributes/variables, which all are self-explanatory. 

<b> Methods: </b>
The methods (mostly getters and setters) are self-explanatory. 

<b> Dependencies: </b>

None

---

## 5. UI ##
As a reminder, a brief description of what the purpose of the model classes is: 
The UI folder adopts the View-Controller architecture to manage the user interface components

---
## 5.1 Controller ##
Contains classes that handle user interactions and application logic. When users interact with the application, such as clicking buttons or submitting forms, the Controller classes respond accordingly, orchestrating the flow of data and actions within the application.

---

### <u> DataController </u> ###
The DataController interface outlines a contract for controllers responsible for retrieving data within the UI of the school application. It defines a standard method for retrieving data from a specified source within the user interface components of the application.

---

### <u> CareOfferController </u> ###

<b> Purpose: </b>
The CareOfferController class manages the interactions and logic related to care offers in the user interface.

<b> Attributes/Properties: </b>

    - CareOfferView careOfferView: Instance of CareOfferView for managing the UI components related to care offers.

<b> Methods: </b>
1. getData ():
    - Purpose: Retrieves the cached care offer data from the session.
    - Output: Array containing the cached care offer object.

2. changeCareofferRegistration (CareOffer, careOffer, Student student, Button dialogRegistrationButton):
    - Purpose: Updates the registration status of a care offer for a student and updates the UI accordingly.
    - Output: None

3. isRightOfService (CareOffer careOffer, Student student):
    - Purpose: Determines if the student is right of service for the given care offer.
    - Output: Boolean indicating whether the student is right of service.

4. pauseButton (Button button, int seconds):
    - Purpose: Disables the given button for the specified number of seconds, then re-enables it.
    - Output: None

5. updatesValuesFromObjects (CareOffer careOffer):
    - Purpose: Updates the values in the care offer view based on the provided CareOffer object.
    - Output: None

<b> Dependencies: </b>

- CareOffer: For managing care offer data.
- Student: For interacting with student data.
- LanguageHelper: For language-related functionalities.
- Session: For managing session-related data.
- CareOfferView: For updating UI components related to care offers.


---

### <u> CareofferMarketplaceController </u> ###

<b> Purpose: </b>
The CareOfferMarketplaceController class manages the interactions and navigation related to care offers in the marketplace view.

<b> Attributes/Properties: </b>
None

<b> Methods: </b>
1. showObjectPage (CareOffer careOffer):
    - Purpose: Saves the given CareOffer in the session and navigates into the careOffer Object Page
    - Output: None

2. getData ():
    - Purpose: Retrieves the cached list of care offers from the session.
    - Output: Array containing the cached list of care offer objects.

<b> Dependencies: </b>

- Main: For navigation purposes.
- CareOffer: For managing care offer data.
- Session: For managing session-related data.

---

### <u> LoginController </u> ###

<b> Purpose: </b>
The LoginController class manages user interactions and navigation related to the login functionality of the application.

<b> Attributes/Properties: </b>

    - loginView loginView: LoginView object representing the view for user login.

<b> Methods: </b>
1. handleLoginButtonPressed (String username, String password):
    - Purpose: Handles the login button press event.
    - Output: None

2. showMainView ():
    - Purpose: Shows the main view by navigating to it using the navigation helper.
    - Output: None

3. handleLanguageChange (Languague language):
    - Purpose: Handles the language change event.
    - Output: None

<b> Dependencies: </b>

- LoginView: Provides access to the login view components.
- LanguageHelper: Manages language-related functionalities.
- LoginHelper: Manages login authentication.
- navigationHelper: Navigates between views in the application.
- Language: Represents the selected language

---

### <u> MainController </u> ###

<b> Purpose: </b>
The MainController class manages the main view of the application, including its sidebar buttons and navigation functionality

<b> Attributes/Properties: </b>

    - MainView mainView: MainView object representing the main view of the application.

<b> Methods: </b>
1. attachSidebarEvents ():
    - Purpose: Attaches events to the sidebar buttons to handle navigation when clicked.
    - Output: None

<b> Dependencies: </b> 

- MainView: Provides access to the main view components.
- navigationHelper: Navigates between views in the application.
- Button: Represents the sidebar buttons in the main view.

---

## 5.2 Helper ##
Similar to Controllers but focused on reusable functionalities. Helper classes encapsulate common tasks or behaviors that are used across multiple parts of the application.

---

### <u> DialogHelper </u> ###

<b> Purpose: </b>
The DialogHelper class provides utility methods for displaying alert dialogs, including timed alert dialogs that automatically close after a specified time.

<b> Attributes/Properties: </b>

None

<b> Methods: </b>
1. showAlertDialog (Alert.AlertType type, String title, String content):
    - Purpose: Displays an alert dialog with the specified type, title, and content.
    - Output: None

2. showTimedAlertDialog (Alert.AlertType type, String title, String content, int displayTimeInSeconds):
    - Purpose: Displays a timed alert dialog with the specified type, title, and content. The dialog automatically closes after the specified time.
    - Output: None

<b> Dependencies: </b>

- Alert: Represents the alert dialog in JavaFX.
- Label: Represents the text label in JavaFX.
- Region: Represents a resizable area in JavaFX.
- Timeline: Represents a timeline of KeyFrames in JavaFX.
- AtomicInteger: Provides an int value that may be updated atomically.
- LanguageHelper: Provides language-related functionalities.

---

### <u> Language </u> ###

<b> Purpose: </b>
The Language enum provides a set of supported languages with their display names, IDs, and country codes. It also allows retrieving language enums based on their IDs.

<b> Attributes/Properties: </b>

    - final String displayName: String representing the display name of the language.

    - final String id: String representing the ID of the language.

    - final String country: String representing the country code of the language.


<b> Methods: </b>
The methods (mostly getters and setters) are self-explanatory

<b> Dependencies: </b>

None

---

### <u> LanguagueHelper </u> ###

<b> Purpose: </b>
The LanguageHelper class provides methods for managing localization and retrieving localized strings from resource bundles.

<b> Attributes/Properties: </b>

    - static Locale locale: String representing the display name of the language.

    - static final Logger logger: Logger object for logging messages and exceptions.


<b> Methods: </b>
The methods (mostly getters and setters) are self-explanatory

<b> Dependencies: </b>

This class depends on the Language enum for setting the locale. It also relies on the ResourceBundle class for accessing localized strings and the Logger class for logging messages and exceptions. Additionally, it indirectly depends on the DBConnector class due to the logger's reference.

---

### <u> LoginHelper </u> ###

<b> Purpose: </b>
The LoginHelper class provides methods for authenticating users during login operations.

<b> Attributes/Properties: </b>

    - static Session session: Session object for managing session-related data.

    - static final Logger logger: Logger object for logging messages and exceptions.


<b> Methods: </b>
1. authenticate (String username, String password):
    - Purpose: Authenticates the user based on the provided username and password. If authentication is successful, it sets the current user in the session and logs the authentication-related messages using the logger. In case of authentication failure, it shows an alert dialog.
    - Output: true if authentication is successful, false otherwise

<b> Dependencies: </b>

This class depends on several other classes and components:

- It relies on the Logger class for logging messages and exceptions.
- It depends on the Session class for managing session-related data.
- It uses the ModelBuilder class to build user models based on the provided identifiers.
- It interacts with the LanguageHelper class for retrieving localized strings used in logging and dialog messages.
- It uses the Alert class for displaying dialog messages to the user.


---

### <u> NavigationHelper </u> ###

<b> Purpose: </b>
The NavigationHelper class assists in navigating between different views in the application.

<b> Attributes/Properties: </b>

    - static final Logger logger: Logger object for logging messages and exceptions.

    - Static final int WINDOW_WIDTH: Constant integer representing the width of the application window.

    - Static final int WINDOW_HEIGHT: Constant integer representing the height of the application window.

    - Final Stage primaryStage: The primary stage of the application.

    - MainView mainView: An instance of the MainView class representing the main view of the application.


<b> Methods: </b>
1. navigateTo (String viewName):
    - Purpose: Navigates to the specified view by loading the appropriate scene. Also sets the title of the primary stage based on the view being navigated to.
    - Output: None

2. setContentView (String viewId):
    - Purpose: Sets the content view of the main stage based on the given view ID. Also logs the navigation-related messages using the logger. Diplays an alert log if the view is not found.
    - Output: None

3. setContentView (Object object):
    - Purpose: Sets the content view of the main stage based on the given object page. Also logs the navigation-related messages using the logger. Diplays an alert log if the view is not found.
    - Output: None

<b> Dependencies: </b>

This class depends on several other classes and components:

- It relies on the Logger class for logging messages and exceptions.
- It uses the MainView class to represent the main view of the application.
- It interacts with the DialogHelper class for displaying alert dialogs to the user.
- It relies on specific view classes (e.g., CareOfferMarketplaceView, ImageViewMockup) to create content views based on view IDs or object types.
- It uses JavaFX classes (Scene, VBox, Text, Alert) for managing scenes, layouts, and dialogs in the user interface.

---

### <u> Session </u> ###

<b> Purpose: </b>
The Session class manages the session-related data for the application, including the current user, cached care offers, and cached lists of care offers.

<b> Attributes/Properties: </b>

    - Static Session instance: Static variable holding the singleton instance of the Session class.

    - User currentUser: Instance variable representing the current user logged into the session.

    - CareOffer cachedCareOffer: Instance variable representing the cached care offer object.

    - List<CareOffer> cachedCareOfferList: Instance variable representing the cached list of care offer objects.


<b> Methods: </b>
The methods (mostly getters and setters) are self-explanatory

<b> Dependencies: </b>

This class does not depend on any other classes or components within the application. However, it interacts with the User and CareOffer classes to manage user and care offer data.

---
## 5.3 Views ##
Represents the frontend components visible to users. These classes define the various views and interfaces that users interact with. Views are responsible for presenting data to users and capturing user input.

---
### <u> CareOfferMarketplaceView </u> ###

<b> Purpose: </b>
The CareOfferMarketplaceView class represents the user interface for displaying care offers in the marketplace. It includes functionality to display care offers with their titles, descriptions, and buttons to view details.

<b> Attributes/Properties: </b>

    - CareOfferMarketPlaceController controller: Instance variable representing the controller associated with the view.

    - VBox contentBox:. Instance variable representing the main container for the content of the view.


<b> Methods(in this case only Constructor): </b>
1. CareOfferMarketPlaceView ():
Initializes the view by creating a VBox to contain the care offers. It populates the view with care offers retrieved from the controller's data. It also checks the user type and separates registered and unregistered offers for students.: 

<b> Dependencies: </b>

This class depends on the CareOfferMarketplaceController, LanguageHelper, and Session classes to retrieve care offer data and manage session information. It also depends on JavaFX UI components for layout and display.

---

### <u> CareOfferView </u> ###

<b> Purpose: </b>
This CareOfferView class represents the user interface for viewing and editing care offers.

<b> Attributes/Properties: </b>

    - CareOffer careOffer Represents the care offer being viewed or edited.

    - CareOfferController controller: Manages interactions between the view and the data model.

    - ObservableList<ObjectPageAttributeElementsContainer> uiElements: Observable list containing containers for UI elements related to care offer attributes. 

    - …


<b> Methods: </b>
1. createTopContainer ():
    - Purpose: Creates the top navigation container with back and edit buttons and provides navigation options and editing capability.
    - Output: HBox containing navigation buttons.

2. addEditButtonIfNeeded (HBox container):
    - Purpose: Adds an edit button to the top container if the user is authorized and allows authorized users to edit care offer details.
    - Output: Edit button added to the container if user is authorized.

3. createRegisterButtonIfNeeded ():
    - Purpose: Adds an edit button to the top container if the user is authorized.
    - Output: Edit button added to the container if user is authorized.

4. openRegistrationDialog (User user):
    - Purpose: Opens a registration dialog for a care offer based on the number of children a parent has.
    - Output: Registration dialog displayed.

5. addContentForDialog (Dialog<User> dialog, Parent parent):
    - Purpose: Adds content to the registration dialog for a parent with multiple children.
    - Output: Children displayed in the dialog for registration.

6. showNoChildrenAlert ():
    - Purpose: Displays an alert dialog indicating that there are no children connected to the current user. It has the purpose of preparing UI elements for displaying care offer details.
    - Output: UI elements instantiated and configured.

7. instantiateAttributes ():
    - Purpose: Instantiates attributes for the offer and sets up UI elements for each attribute.
    - Output: HBox containing navigation buttons.

8. addAllAttributesToGridPane (GridPane gridPane):
    - Purpose: Adds all instantiated attributes to the provided GridPane.
    - Output: Attributes added to the GridPane.

9. addAttributeToGridPane (GridPane gridPane, Label label, Node initialUiNode, Node editModeUiNode):
    - Purpose: Add individual attribute to the GridPane.
    - Output: Attribute added to the GridPane.

<b> Dependencies: </b>

- CareOfferController: Manages interaction between the view and the data model.
- DialogHelper: Assists in displaying alert dialogs.
- LanguageHelper: Assists in language localization.
- Session: Manages the current user session and provides access to the current user.
- User, Parent, Student: Represent different types of users interacting with the system.
- Button, TextField, Label, VBox, HBox, GridPane: JavaFX UI elements used for constructing the view.

---

### <u> LoginView </u> ###

<b> Purpose: </b>
The LoginView class represents the UI view for the login screen of the application. It allows users to enter their credentials, select a language, and sign in to the system.

<b> Attributes/Properties: </b>

    - Static final Logger logger: Logger object for logging messages and exceptions.

    - Final LoginController loginController: Manages the interaction between the view and the login functionality.

    - ComboBox<String> lauguageComboBox: ComboBox for selecting the language.

    - …

<b> Methods: </b>
1. instantiveAttributes ():
    - Purpose: Initializes and configures the attributes for the user interface.
    - Output: UI elements instantiated and configured.

2. addLanguageBox ():
    - Purpose: Creates and configures a ComboBox for selecting a language.
    - Output: ComboBox for selecting a language.

3. updateTextsFromResourceBundle ():
    - Purpose: Updates the texts of various UI elements in the LoginView using the values from the resource bundle.
    - Output: UI elements updated with new text.

<b> Dependencies: </b>

- LoginController: Manages the interaction between the view and the login functionality.
- DialogHelper: Assists in displaying alert dialogs.
- Language: Enum representing supported languages.
- LanguageHelper: Assists in language localization.
- DBConnector: Provides database connectivity (used for logging purposes).
- TextField, PasswordField, CheckBox, Button, ComboBox, Text, VBox, HBox, BorderPane, Insets, Background, BackgroundFill, CornerRadii, Pos, Color, FontWeight, StringConverter: JavaFX UI elements used for constructing the view.

---

### <u> MainView </u> ###

<b> Purpose: </b>
The MainView class represents the main view of the application. It contains a sidebar view and a dynamic content area where different views can be displayed based on user interaction.

<b> Attributes/Properties: </b>

    - SideBarView siderbarView: Represents the sidebar view of the application.

    - SplitPane mainSplitPane: SplitPane is used to divide the main view into the sidebar and dynamic content area.

    - MainController mainController: Manages the interaction between the main view and other components.


<b> Methods: </b>
The methods (mostly getters and setters) are self-explanatory

<b> Dependencies: </b>

- SidebarView: Represents the sidebar view of the application.
- MainController: Manages the interaction between the main view and other components.
- Node, SplitPane, BorderPane, VBox: JavaFX UI elements used for constructing the view.

---

### <u> SidebarView </u> ###

<b> Purpose: </b>
The SidebarView class represents the sidebar view of the application. It provides navigation options and user information within the application's interface.

<b> Attributes/Properties: </b>

None

<b> Methods: </b>
1. SidebarView ():
    - Purpose: Initializes the sidebar view by setting up various sections, labels, buttons, and user information.
    - Output: Sidebar view displayed with navigation options and user information.

<b> Dependencies: </b>

- LanguageHelper: Assists in language localization.
- Session: Manages user session and user information.
- Admin: Represents an administrator user in the application.
- MainController: Handles navigation within the application.
- Button, Label, HBox, VBox, Separator, Insets, Pos, FontWeight, Font: JavaFX UI elements used for constructing the view.

---






