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
The Notify Hawai'i application code is divided into three main packages: controllers, models, and views. The views package contains the code that generates the HTML for each page in the application. Since this is its only purpose  and specific to the function you are building, we won't discuss it here.








