# Student 25 - FSD-II Practical Exam

## Program 1 (E08): HttpSession Login and Logout

Folder: `Student25_P1`

Build a JSP/Servlet application with a login page, a protected welcome page and a logout function. On successful login, create an HttpSession and store the username. Display the username on the welcome page. If a user opens the welcome page without a valid session, redirect to the login page. Logout must invalidate the session and return the user to the login page.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

## Program 2 (H06): Database-Backed Student Registration Web Application

Folder: `Student25_P2`

Build a Maven-based Java web application that registers students through a JSP/HTML form and stores records in MySQL using Servlet and JDBC. Collect roll number, name, gender, course, semester, email and city. Use a separate database connection utility and PreparedStatement. Validate mandatory fields, email format and duplicate roll numbers. Use a course dropdown and RequestDispatcher to show a success dashboard or a failure page with a meaningful error and return link. Apply basic CSS and organize the application using model/DAO, servlet/controller and JSP/view layers.

Web app: open the folder in IntelliJ as a Maven project and deploy it to Tomcat 10/11 (e.g. SmartTomcat).

Database: MySQL `fsd2` (user `root`, password `root@123`, change in `DBConnection.java`). Create the tables with `src/main/resources/schema.sql` if present, otherwise the program creates them.
