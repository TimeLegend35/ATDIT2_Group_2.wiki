# INHALT

1. [Introduction](#introduction)
    - a) [Goal and origin of the application](#goal-and-origin)
    - b) [Project Description](#project-description)
2. [Architecture](#architecture)
    - a) [Overview](#architecture-overview)
    - b) [Database (incl. ERD)](#database)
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



# 1. [Introduction:](#introduction)

In this introduction, you will gain a general understanding of our project's content, the initial goal behind implementing such an application, and the target audience it aims to reach. For more details, please refer to [Introduction](#introduction).

## a) Goal and origin of the application

The idea for the application originated from the city of Bad Walden, which aimed to digitize its public institutions to win a digitalization prize. For this purpose, we decided to develop an application precisely for this purpose: digitizing the daily tasks and routines of students, parents, and employees. To accomplish this goal, the functionalities range from a general timetable to the registration of extracurricular activities. The concrete functionalities will be described in the following chapters.

## b) Project Description

### Purpose:

The idea for the application originated from the city of Bad Walden, which aimed to digitize its public institutions to win a digitalization prize. For this purpose, we decided to develop an application precisely for this purpose: digitizing the daily tasks and routines of students, parents, and employees of the elementary school Bad Walden.

### Scope:

To accomplish this goal, the functionalities range from a general timetable to submitting sick notes, or the registration of extracurricular activities. With the “Bad Walden Chat”, we also implemented a form of communication and a general overview of current grades.

### Target audience:

The target audience ranges from a child and their parents to the employees of the school and city in general. This is why we have created three different personas. Child, parent, and employee. They all have different access rights, views, and functions implemented. This broad sectioning of personas guarantees covering the whole user base.

### Key features:

The main feature is the registration for extracurricular activities. The usage of this feature is connected to the access rights of our Personas. For example, an employee has a different view of the activities as a parent or child. In general, this feature is structured as follows (example for parent-view). The parent can either have an overview of all the available activities with all the needed details, like price, timeline and allowed age group. From then on, the parent can register their child into one of the activities.

### Expected Benefits:

This base solution leads to digitalized day-to-day communication between Bad-Walden citizens and their elementary school. There will be a concentrated space for all topics related to school. Followed by more direct communication, an easier flow of information, and increased efficiency.
