### Notify Hawai'i Developers Guide
The intent of this document is to describe the process of downloading, installing, and running our application. We will also describe the structure and function of the code in an effort to aid developers who wish to explore and/or extend the function of this application.

### Dependencies
Notify Hawai'i was built on the Play for Java Web Application Framework and deployed to Heroku. As such, we will assume that you have already installed the following:
* [Java Development Kit Version 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)<br>
* [Play Framework Version 2.3.8](https://www.playframework.com/download)
* [Git](http://git-scm.com/downloads)
* [Heroku Toolbelt](https://www.heroku.com/home)

This application also utilizes 3rd party APIs to implement several functions. These dependencies are kept in the `/lib/` directory and are included in the archive file available in our repository. Current dependencies are listed below:<br>
* [Apache Commons Email](https://commons.apache.org/proper/commons-email/download_email.cgi)<br>
* [JavaMail API](http://www.oracle.com/technetwork/java/javamail/index.html)<br>
* [Jaunt Web Scraping & Automation Tool](http://jaunt-api.com/)

### Installing, Testing, and Running the Application
1. Navigate to our [repository on Github](http://robnamahoe.github.io/NotifyHawaii/). Download and extract your preferred archive file. 
2. Open a new terminal window and `cd` into the new directory.
3. Although it is not necessary, it is a good idea to run the integration tests now to ensure you're beginning with the code in a valid state. Integration tests are executed from the terminal with the `activator test` command.
4. Run the application with the `activator run` command. 
5. Open your browser and navigate to `http://localhost:9000/` to see the running application.
6. Press `Ctrl+D` in the terminal window to exit the application. 

Note: The application is not currently configured to persist data to a backend database, therefore, all information entered into the system will be lost when the application is terminated.

### Deploying to Heroku
Deploying the web application to Heroku is fairly simple. Here are the steps:<br>
1. In a terminal window `cd` into the applications root directory. Make sure that this application is located in the master branch of a local Git repository.<br>
2. Create a new Heroku application with the following command: `heroku create`<br>
3. Deploy the application by executing: `git push heroku master`<br>
4. After a few minutes, the application will be deployed to Heroku and the url will be printed to the console.

### Application Code
The Notify Hawai'i application code is divided into three main packages: controllers, models, and views. 

#### Views
The views package contains the code that generates the HTML for each page in the application. Since this is its only purpose  and specific to the function you are building, we won't discuss it here.

#### Models
As can be guessed by its name, the models package holds the application's Model data or, in other words, the internal representation of the data. Currently there are two main classes implemented in this package, User and NewsArticle, as well as their supporting in-memory database classes. We will describe each of the main classes here:

**User Class:** The user class is the internal representation of each user of the application. Each user instance is associated with a first name, last name, email address, cellphone number and service provider. Currently, users can only be added to the database of users on application start up as the new user registration function has not yet been implemented. 

**UserDB Class:** An in-memory database to store registered users of the application. This class allows for the adding, removing and editing of user information.

**NewsArticle:** The NewsArticle class is the internal representation of a single news article/story. Each instance of this class is associated with the url, title, and summary of the article. This class provides methods for retrieving the article data formatted for delivery in HTML or simple text.

**NewsServicesSubscription:** A simple class to keep track of News Subscription data. Each user is associated with a single instance of this class.

**NewsServiceSubscriptionDB:** An in-memory database that associates users with their News Service subscriptions.

#### Controllers
Controllers are classes which implement the actions that can be performed on the data model. There are currently two separate packages that fall into this category: Communication and NewsServices. 

In the **Communication** package we've implemented the classes and methods used to send email and text messages to a user. To use this function, simply call the send method of either the Email or TextMessage class and pass it the users email address or cellphone number, the subject line, and the message content. The rest is taken care of through the use of Apache Commons Email and JavaMail API calls.

The **NewsServices** package contains the classes that implement the functions specific to the scraping of news articles from newspaper websites. There are currently three sites from which we pull data; the Honolulu Star Advertiser, the Maui News, and Civil Beat; and each is associated with its own class. The reason for this is because the method of scraping data varies from one site to the next and must be built to accommodate the specific structure of each page. 

This package also contains a NewsServices class. This class provides a single `execute` method that accepts a user object and that users subscriptions as parameters. It then generates and sends HTML and simple text messages based on that users subscriptions.

### How it all fits together
Each user is associated with a list of News Service subscriptions. Each subscription corresponds to the retrieval of specific types of articles from a set of newspaper websites. Classes in the NewsServices package implement the retrieval of news articles from these sites by using the Jaunt Webscraping Automation Tool. As pages are scraped, we identify the url, title, and summary of each article and create a corresponding NewsArticle object. These objects are used to generate the content of notifications. Sending of notifications are managed by the classes in the Communication package. 

### Summary
Thank you for your interest in the Notify Hawai'i web application!<br><br>
Source code can be accessed at our Github Page [here](http://robnamahoe.github.io/NotifyHawaii/).<br>
A running instance of the application on Heroku can be found [here](http://www.notifyhawaii.com/).<br>
And if you have any questions or comments, our contact information is [here](https://github.com/RobNamahoe/NotifyHawaii/wiki/Contact-Us).