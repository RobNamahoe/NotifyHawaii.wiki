Welcome to the **Notify Hawai'i Developer Guide**. This guide will walk you through the process of installing, running, and understanding the basic functions of the application. 

We will assume that you already have the following installed:

* [Java Development Kit Version 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)<br>
* [Play Framework Version 2.3.8](https://www.playframework.com/download)
* [Git](http://git-scm.com/downloads)
* [Heroku Toolbelt](https://www.heroku.com/home)

### Installing, Testing, and Running the Application
1. Navigate to our [repository on Github](http://robnamahoe.github.io/NotifyHawaii/) and download and extract your preferred archive file. 
2. Open a new terminal window and `cd` into the new directory.
3. Although it is not necessary, it is a good idea to run the integration tests now to ensure you're beginning with the code in a valid state. Integration tests are executed from the terminal with the `activator test` command.
4. Run the application with the `activator run` command.
5. Open your browser and navigate to http://localhost:9000/ to see the running application.
6. Press `Ctrl+D` in the terminal window to exit the application.

### Dependencies
This application utilizes 3rd party APIs to implement several functions. These dependencies are included in the /lib/ directory and are included with the archive file available in our repository. Current dependencies are listed below:<br><br>
1. [Apache Commons Email](https://commons.apache.org/proper/commons-email/download_email.cgi)<br>
2. [JavaMail API](http://www.oracle.com/technetwork/java/javamail/index.html)<br>
3. [Jaunt Web Scraping & Automation](http://jaunt-api.com/)

### Deploying to Heroku
Deploying the web application to Heroku is fairly easy. Here are the steps:<br>
1. In a terminal window `cd` into the applications root directory. <br>
2. Execute the following command: `heroku create`<br>
3. Then execute: `git push heroku master`<br>
4. After a few minutes, the application will be deployed to Heroku and the url will be printed to the console.