# INHALT

1. [Introduction](#Introduction)
    - a) [Goal and origin of the application](#goal-and-origin-of-the-application)
    - b) [Project Description](#project-description)
2. [Architecture](#architecture)
    - a) [Overview](#architecture-overview)
    - b) [Database (incl. ERD)](#database)
        - i. [Introduction Database](#introduction-database)
        - ii. [SQL Code and Content](#sql-code-and-content)
            - [1. Class Level Table](#class-level-table)
            - [2. Employee Table](#employee-table)
            - [3. Child Table](#child-table)
            - [4. Parent Table](#parent-table)
            - [5. Care Offer Table](#care-offer-table)
            - [6. Parent-Child Assignment Table](#parent-child-assignment-table)
            - [7. Child-Care Offer Assignment Table](#child-care-offer-assignment-table)
    - c) [DAO (incl. Klassendiagramm specified on DAO)](#dao)
    - d) [Model](#model)
        - i. [ModelBuilder](#modelbuilder)
    - e) [UI (incl. UI-Mocks)](#ui)
        - i. [Controller](#controller)
        - ii. [Helper](#helper)
        - iii. [Views](#views)
    - f) [Conclusion](#architecture-conclusion)
3. [Installation guide](#installation-guide)
    - a) [System requirements](#system-requirements)
    - b) [Downloading the application](#downloading)
    - c) [Testing/Troubleshooting](#testing)
4. [User manual](#user-manual)
    - a) [Getting started](#getting-started)
    - b) [Use Interface overview](#interface-overview)
    - c) [Using the application](#using-application)
    - d) [Go-through of functionalities](#functionalities)
5. [Developer documentation](#developer-documentation)
6. [Testing documentation](#testing-documentation)
7. [Glossar](#glossar)

# 1. Introduction

In this introduction, you will gain a general understanding of our project's content, the initial goal behind implementing such an application, and the target audience it aims to reach.

## a) Goal and origin of the application

The idea for the application originated from the city of Bad Walden, which aimed to digitize its public institutions to win a digitalization prize. For this purpose, we decided to develop an application precisely for this purpose: digitizing the daily tasks and routines of students, parents, and employees. To accomplish this goal, the functionalities range from a general timetable to the registration of extracurricular activities. The concrete functionalities will be described in the following chapters.

## b) Project Description

### ``` Purpose: ```

The idea for the application originated from the city of Bad Walden, which aimed to digitize its public institutions to win a digitalization prize. For this purpose, we decided to develop an application precisely for this purpose: digitizing the daily tasks and routines of students, parents, and employees of the elementary school Bad Walden.

### ``` Scope: ```

To accomplish this goal, the functionalities range from a general timetable to submitting sick notes, or the registration of extracurricular activities. With the “Bad Walden Chat”, we also implemented a form of communication and a general overview of current grades.

### ``` Target audience: ```

The target audience ranges from a child and their parents to the employees of the school and city in general. This is why we have created three different personas. Child, parent, and employee. They all have different access rights, views, and functions implemented. This broad sectioning of personas guarantees covering the whole user base.

### ``` Key features: ```

The main feature is the registration for extracurricular activities. The usage of this feature is connected to the access rights of our Personas. For example, an employee has a different view of the activities as a parent or child. In general, this feature is structured as follows (example for parent-view). The parent can either have an overview of all the available activities with all the needed details, like price, timeline and allowed age group. From then on, the parent can register their child into one of the activities.

### ``` Expected Benefits: ```

This base solution leads to digitalized day-to-day communication between Bad-Walden citizens and their elementary school. There will be a concentrated space for all topics related to school. Followed by more direct communication, an easier flow of information, and increased efficiency.

# 2. Architecture

In this section, we provide an overview of the architecture of our software system. We'll discuss the high-level structure, components, and technologies used in its development. Understanding the architecture is essential for grasping how the system functions and how its various parts interact. Let's dive in and explore the architecture behind our project.

## a) Overview

Our software system follows a modular architecture, organized into distinct folders to manage different aspects of functionality.

### DAO (Database Access Objects)

This folder contains classes responsible for communicating with the database. These classes handle tasks such as retrieving data from the database, updating records, and performing other database operations. They serve as the bridge between the application and the database, facilitating seamless data access.

### Model

The Model folder houses essential classes that define the core functionality of the application. These classes encapsulate business logic and data manipulation operations. Additionally, the ModelBuilder orchestrates the interaction between DAO classes and model classes, ensuring that data flows smoothly between the database and the application.

### UI (User Interface)

The UI folder adopts the View-Controller architecture to manage the user interface components.

 > Controller

Contains classes that handle user interactions and application logic. When users interact with the application, such as clicking buttons or submitting forms, the Controller classes respond accordingly, orchestrating the flow of data and actions within the application.

 > Helper

Similar to Controllers but focused on reusable functionalities. Helper classes encapsulate common tasks or behaviors that are used across multiple parts of the application.

 > Views

Represents the frontend components visible to users. These classes define the various views and interfaces that users interact with. Views are responsible for presenting data to users and capturing user input.

---
This architecture promotes separation of concerns and modularity, allowing for easier maintenance, testing, and scalability of the application. The clear organization of classes into distinct folders facilitates collaboration among developers and ensures a structured approach to software development.

## b) Database (incl. ERD)

### Introduction Database

Welcome to the Database Setup section of the developer documentation for [Your Application Name]. In this section, we will cover the setup and configuration of the MySQL database hosted on Microsoft Azure, which serves as the backbone of our application's data management system.

Our decision to leverage Azure for hosting our MySQL database stems from the platform's robust features and benefits, tailored to meet the specific needs of our project. Azure offers unparalleled security and compliance measures, utilizing advanced machine learning algorithms to automatically detect and mitigate potential data threats. With built-in security updates and continuous monitoring, Azure provides a secure environment for storing and managing sensitive data, alleviating concerns about data security and compliance.

Additionally, Azure provides seamless data backup and disaster recovery solutions, minimizing the risk of data loss in the event of faults or system failures. The ability to restore data quickly and efficiently ensures business continuity and reliability, crucial factors in maintaining the integrity of our application's data.

Furthermore, Azure eliminates the need for costly hardware investments and maintenance, offering a cost-effective solution for hosting our database in the cloud. By leveraging Azure's infrastructure-as-a-service (IaaS) model, we can focus on developing and enhancing our application without the overhead of managing hardware resources, reducing both upfront and ongoing operational costs.

In this section, we will provide the SQL code for creating the necessary database tables, along with an overview of the database content and structure. By following these instructions, developers can effectively set up and configure the database environment required for developing and deploying our application.

Let's dive into the details of the database setup and explore the features and capabilities of our MySQL database hosted on Microsoft Azure.

---
### Before going into the details of the database table creation, this Entity Relationship Diagram might help you with a general understanding of the database structure. 
![ERD - 03 04](https://github.com/TimeLegend35/ATDIT2_Group_2/assets/111048739/91e0895a-7711-4164-bc2d-471a4899f4cd)

---
### SQL Code and Content

This section presents the SQL code, we used for creating the database tables, along with the explanation of unknown parts, followed by the content of the created tables.

#### ``` 1. Class Level Table ```
This table stores information about different class levels (Klassenstufe) and their corresponding class sizes. Each level is uniquely identified by the “class_level” column. 

#### ``` 2. Employee Table ```
The employee table contains information about the school staff, including teachers, administrators, and other employees. Each employee is identified by a unique employee number. The table also includes the given name and surname of each employee.

#### ``` 3. Child Table ```
This table holds details about the students attending the school. Each student is identified by a unique student ID. Additionally, the table stores information such as the student’s class year, given name, surname, age, and indicators for compulsory school attendance and eligibility for extracurricular Care Offers.

#### ``` 4. Parent Table ```
The parent table stores information about the parents or guardians of the students. Each parent is identified by a unique parent ID. The table includes fields for the given name, surname, and city of residence of each parent.

#### ``` 5. Care Offer Table ```
This table contains information about extracurricular care offers available to students. Each care offer is identified by a unique care offer ID. The table includes details such as the supervisor-employee number, the age range of students eligible for the care offer, the name and description of the care offer, and the number of available places.

#### ``` 6. Parent-Child Assignment Table ```
This table manages the relationship between parents and their children who attend the school. It stores pairs of parent IDs and child IDs, indicating which children are associated with each parent.

#### ``` 7. Child-Care Offer Assignment Table ```
This table manages the assignment of students to extracurricular care offers. It stores pairs of student IDs and care offer IDs, indicating which students are enrolled in each care offer.

