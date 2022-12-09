# CO550 LogBook 3 (20%)

## Task 1 Razor Pages Movies (8 Marks)

Complete Step 1-3 of the ASP.NET Core Razor Pages Movies tutorial here:

[ASP.NET Core 6.0 Razor Pages Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/razor-pages/?view=aspnetcore-6.0)     

Provide suitable evidence in the form of screenshots that you have:

1. Successfully created a Razor Pages App
2. Added a model
3. Scaffolded the model 
4. Added your 3 favourite movies

Screenshot your code and working UI where appropriate

[Code Link](https://github.com/JesseMwansa/BNU-550-WebApps21/tree/main/RazorPagesMovie)
[Screenshot](https://raw.githubusercontent.com/JesseMwansa/BNU-550-WebApps21/main/RazorPagesMovie/listOfMovies.png)
[screenshot](https://github.com/JesseMwansa/BNU-550-WebApps21/blob/main/RazorPagesMovie/RazorPagescode.png)
[screenshot](https://github.com/JesseMwansa/BNU-550-WebApps21/blob/main/RazorPagesMovie/Screenshot%202022-11-03%20083304.png)

 
## Task 2 MVC Movies (8 Marks)

Complete Step 1-2 of the ASP.NET Core MVC Movies tutorial here:

[ASP.NET Core 6.0 MVC Movies Tutorial](https://docs.microsoft.com/en-gb/aspnet/core/tutorials/first-mvc-app/start-mvc?view=aspnetcore-6.0&tabs=visual-studio)     

Provide suitable evidence in the form of screenshots that you have:
1. Created an MVC App
2. Added and model
3. Scaffolded a model
4. Added your three favourite movies

Screenshot your code and working UI where appropriate

[(https://github.com/JesseMwansa/BNU-550-WebApps21/tree/main/MvcMovie)]
[INSERT SCREENSHOTS HERE WHICH INCLUDE YOUR NAME]

## Task 3 Razor Pages Contoso (10 marks)

Complete Step 1 of the ASP.NET Core Razor Pages tutorial here:

[ASP.NET Core 6.0 Razor Pages Contoso Tutorial ](https://docs.microsoft.com/en-us/aspnet/core/data/ef-rp/intro?view=aspnetcore-6.0&tabs=visual-studio)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[INSERT A LINK TO YOUR GITHUB CODE HERE]
[INSERT SCREENSHOTS HERE WHICH INCLUDE YOUR NAME]

## Task 4 MVC Contoso (10 marks)

Complete Step 1 of the ASP.NET Core MVC Contoso tutorial here:

[ASP.NET Core 6.0 MVC Contoso Tutorial](https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/intro?view=aspnetcore-6.0)

Provide suitable evidence in the form of screenshots that you have:
5. Successfully setup the ASP.NET core web app
6. Configured a model
7. Scaffolded the model 
8. Initialised a database and seeded the database 

Use test data where the first five student names are people you know.

Screenshot your code and working UI where appropriate

[INSERT A LINK TO YOUR GITHUB CODE HERE]
[INSERT SCREENSHOTS HERE WHICH INCLUDE YOUR NAME]

## Question 5 (1 mark)

Explain one benefit of using the Entity Framework (EF) approach instead of direct database querying?

The main benefit of EF compared with direct data access is developer productivity. Very few developers write Assembly code any more, the compiler generate it.

## Question 6 (6 marks)

Research the following concepts and explain in your own words what they are and how they differ from each other 
- Database First
- Model First (creating an ERD Diagram first)
- Code First

(Reference: https://msdn.microsoft.com/en-us/library/ms178359.aspx#dbfmfcf)

The “Code First” approach refers to scaffolding out your database using C# classes, and then using entity framework to “migrate” your database.
 Database simply refers to getting your application to talk to a database that already exists.
Model was essentially a designer for building out a database schema, from inside Visual Studio.
If you are starting a new project, with a new database, use EF Core Code First.


## Question 7 (2 mark): 

Which of the approaches are we using in the ASP.NET tutorials?

Code First and Database