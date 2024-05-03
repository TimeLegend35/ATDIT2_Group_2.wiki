# Installation Guide #
Welcome to the Installation Guide. This guide provides easy-to-follow instructions for installing the application on your system. Let's get started!

## System requirements ##
As the application isn’t the most complex, the only requirement is a viable internet connection. Additionally it is essential to have IntelliJ installed on your laptop. If that isn’t the case, feel free to download it from with the following link: [IntelliJ - Download](https://www.jetbrains.com/idea/download/ )

We recommend using versions, more recent, than Windows 10 and IntelliJ 23.3.6 😊


## Downloading the application ##
<b> To download the application please follow these instructions: </b>

First Steps:

    1. Open IntelliJ

    2. Start a new product, by clicking on Get from VCS.

    3. Select Git as the version control system.

    4. Insert this URL: [Git - URL](https://github.com/TimeLegend35/ATDIT2_Group_2.git )

    5. Choose a fitting directory and press clone.

    a. If a pop-up appears, please click: trust project

Now, that the project should be available, we need to create the .env file on route level. 


    1. Right-click on ATDIT2_Group_2, click New and File, and name it: .env

    2. Add to the .env file: CONNECTION_URL =

    3. The value of the connection ULR should be the JDBC Connection String to your Azure database.

    4. To receive this Connection String log into your Azure Portal and select the appropriate database

    5. On the left sidebar, you can find the settings tab, which includes the Connection String tab

        a. There you can copy your JDBC Connection String

    6. When you have added the JDBC Connection String to the CONNECTION_URL variable, don’t forget to insert your database password!

To create the appropriate tables please view the DB setup on our DB setup wiki 😊

For user convenience, you can also build a jar file with the following steps:

    a. To build a jar file, we first have to wake up the database. This is done by starting the program once through IntelliJ – Launcher class.

    b. After that, you have to click on the maven symbol on the right and double-click install
When executing the jar file make sure to have the .env in the same directory!
