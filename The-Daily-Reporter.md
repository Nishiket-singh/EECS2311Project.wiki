Welcome to the EECS2311Project!


# Introduction
Welcome to our 2311 Project called "The Daily Reporter". In this project we will be make a desktop app with an executable file to serve the purpose of multiple applications in one. It will include latest weather updates and keep user informed on current affairs around the world, along with other features.  

Keeping in mind that not every user will have the same preference for the articles they read, it provides a space for news to be divided up into categories in which filters can be applied to search for specific genres of information.There is a calendar feature as a helpful tool for keeping track of articles being uploaded.

### Just to give an idea of how our application looks like we have shown you two of our features below.<br>
This is how our Registration form looks like: 
![image](https://user-images.githubusercontent.com/90631696/230743398-dedbb179-3fdd-46c6-92a0-ccb15df033af.png)<br>

This is how our Categories Selection page looks like:
![image](https://user-images.githubusercontent.com/90631696/230743445-2b382eb4-328b-4a6d-bd66-c1144fc812b2.png)



## Features Implemented 
1- Viewing the News <br>
2- Viewing the News on selected categories <br>
3- Displaying a calendar <br>
4- Preference between Dark and light mode <br>
5- Displaying the Current time <br> 
6- Users are able to like/dislike articles <br> 
7- Creating an account for a more personalized experience <br> 
8- Having a friendly user interface <br>
9- Having accessibility features for viewing the news. <br>

## Packages Used: 
1- Creating dataset  <br>
Adding data which is displayed as news

2- PackageGUI <br>
This package contains the GUI classes used for the visual elements.

3- SQLdatabase <br>
This package contains the class to construct the tables and gather user information.

4- User <br>
This package contains the classes to create a person object. 

5- Testing <br>

## Components Used: 

1- DataSet <br>

2- GUI with JavaFx and swing <br>

3- Database with mySql <br>

4- Backend Classes for functionality <br> 

 

## MySQL 
MySQL is a database management system used to implement tables to gather user data. It is a simple collection of data represented in tables which stores personal information and login information of the user. It allows new users to be added into the table and store the information for future logins. 

Since SQL is used to view, manage and access that data. It makes it easy for the users to navigate through your data. For our project we integrated it to form a relation between the GUI and SQL with no-code commands. We ensured that whatever information the users stored in the registration form was stored at the back-end. This implementation made sure that an account was created and for the next time the users would be able to login. 

## GUI 
A Graphical User Interface (GUI) is a visual interface that enables users to interact with digital devices or software using graphical elements such as icons, buttons, windows, and menus, instead of relying on text-based commands. GUIs allow users to perform tasks and operations more efficiently and intuitively by presenting information and options in a visual format that is easy to understand and navigate. GUIs are commonly used in operating systems, desktop applications, mobile apps, and web interfaces, and are essential for making technology accessible to users with varying levels of technical expertise. 

All the GUI pages in our project have been optimized for individuals with accessibility needs.For example, our project includes descriptive titles, labels, using standard components and layouts, using a font size that is large enough to be read easily for individuals with accessibility needs.

 These features were especially important for users with visual impairments. For our project, we have created the Login Form (so users can access their accounts and personalized news articles catered to them), Registration Form (so users can create an account to get personalized news articles) and the Home page (which directs users to reading their articles and viewing the weather). The project contains a Preferences page where the user can select the category of news articles they would like to see. Moreover, it includes the option of viewing the current time and calendar. In addition, each news category has their own frame that views can go to in order to view the news. Each news frame also has the option of viewing the news in dark mode or light mode, based on their own preference.

## Testing
The process of evaluating and verifying that the software application will be functioning, testing of the API functionality and making sure all used cases are working for our defined classes was the final task.

We created test cases to ensure that the data is displayed correctly, information is displayed according to each category. We conducted manual tests for connecting SQL and GUI.
