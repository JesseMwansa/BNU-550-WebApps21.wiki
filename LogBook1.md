Welcome to the BNU-550-WebApps21 wiki!
# CO550 LogBook 1 (20%)

## Question 1 (12 marks) – Explain Git
1. What is it?
   Git is free and open source software for distributed version control, handling projects and users to share.
2. What is commit, push and pull
   Commit - a commit represents a snapshot of your repository at specific times.
   Push - used to upload local repository content to a remote repository.  
   Pull - used to fetch and download content from a remote repository and immediately update the local repository to match that content.
3. What is clone
   Clone - used to point to an existing repository and make a copy of the repository in a new directory.
4. What is branching
   Branching - branching allows one to encapsulate new changes in a seperate version of the main repository.
5. What is a pull request
   Pull Request- tells others about changes you've pushed to a branch in a repository and they can be reviewed.
6. What is an Issue
   Issue- lets you track your work where development happens

1. Git is free and open source software for distributed version control, handling projects and users to share.
2. Commit - a commit represents a snapshot of your repository at specific times.
   Push - used to upload local repository content to a remote repository.  
   Pull - used to fetch and download content from a remote repository and immediately update the local repository to match that content.
   Clone - used to point to an existing repository and make a copy of the repository in a new directory.
   Branching - branching allows one to encapsulate new changes in a seperate version of the main repository.
   Pull Request- tells others about changes you've pushed to a branch in a repository and they can be reviewed.
   Issue- lets you track your work where development happens

## Question 2 (2 marks) – Explain what code “minification” is and why it is useful. 
Removing redundant data without affecting how the resource is processed by the browser, includes removal of whitespace, comments and semi colons.
Reduces load times and bandwidth usage.
Improve site speed and accessibility.


## Question 3 (4 marks) – Explain what Bootstrap is 
Why it is useful for building web interface layouts. How many columns is the bootstrap grid system based on?

An open source front end development framework for the creation of websites and web apps. Framework built on CSS, Javascript and HTML.
Creates features using predefined classes and design templates provide by boot.

## Question 4 (2 mark) – User Registration and Login
Explain why it would not be advantageous to build your own user registration and login system from scratch within ASP.net. What system already exists for this type of functionality?

It takes a lot of time, requires setting up storage for user info in a database and paying attention to potential security issues around sensitive operations. 
Identity is an API that supports login functionality in ASP.NET core MVC web application. Login info will be saved in identity.

## Question 5 (2 marks) – What does the question mark (?) in the following method declaration mean?

```java
{
    public ActionResult Details(int? id)
}
```

It means the value can be nullified. Which means the value can be undefined.

## Question 6 (8 marks) – demonstrate your understanding of the following concepts

1. MVC design pattern and the different roles of Models, Views, and Controllers. 
2. Razor syntax, Using C# mixed with html in your Views/Pages?
3. The MVVM design pattern used by Razor Pages
4. Explain Dependancy Injection

1. MVC- Model view controller design pattern specifies that an application consists of a data model, presentation information and control information.
   Model - model code reflects real world things, this code can hold raw data or define essential components of your app.
   View- view code is made up of all functions that directly interact with the user.
   Controller - controller code acts as a connection between the model and view, receiving user input and deciding what to do with it.
2. When the server reads the page, it runs the razor code first before it stands the HTML page to the browser. The code that is executed on the server can perform tasks that cannot be done in the browser, for example accessing a database.
3. MVVM is applied to applications where the presentation and model share the same layer. A main feature is that the view is updated automatically to reflect changes to the underlying model.
4. Dependency injection is a design pattern in which an object or function receives other objects or functions that it depends on. 

