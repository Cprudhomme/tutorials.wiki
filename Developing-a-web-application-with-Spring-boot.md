# Developing a web application with Spring boot
In this tutorial, we will see how to set up the building blocks of a web application with Spring boot.
The application will be able to retrieve information from a server and will have a progress bar for long tasks such as follow:

% IMAGE

The application follows the MVC architecture and is thus composed of several files as illustrated below:
![application architecture](https://github.com/Cprudhomme/tutorials/blob/main/001_architecture.drawio.png)

The front-end application comprises an HTML web page called `home.html`, a CSS file called `home.css`, and a Javascript file called `home.js`.
The back-end of the application is composed of the main java class called `main.java`, a controller called `HomeControler.java`, a model called `HomeModel.java`, and two other models called `DataModel.java` and `Progress.java`.

Let's take a look at the application workflow illustrated below:

![workflow of the application](https://github.com/Cprudhomme/tutorials/blob/main/001_workflow.png)

The HTML page gives a home page to the user allowing him to call the server resources via a button. When the user clicks on the button, a `post` request is sent to the server via `HomeControler.java`, asking it to return data (in this case, an ID and a name). `HomeControler.java` retrieves the data from the `HomeModel.java` and sends them back to `home.html`, which displays them. 
In a second time, we simulate long computation on the server side that creates page freezing. To give better user feedback, we add a progress bar with a status message that is asynchronously updated with AJAX. 

In a second step, we simulate a long computation on the server side that creates a page freeze. To give better feedback to the user, we add a progress bar with a status message. This progress bar is updated asynchronously with AJAX. For that, a script in `home.js` send a `get` request to  `HomeControler.java` asking for the progress. Then `HomeControler.java` get the process via `Progress.java` and return it to `home.js` that updates the HTML page. 

## Initialization 
First, go to [sprint initializr](https://start.spring.io/) and set the parameters:
![grafik](https://user-images.githubusercontent.com/12232328/191058614-f85f9d4f-3c93-45c6-b147-86ea8b0c6193.png)

For dependencies, selects at least `Spring web`, and `theamleaf`:
![grafik](https://user-images.githubusercontent.com/12232328/191059398-b42c003c-202c-4df5-b91c-31252b8c28dd.png)

Then click on generate and download the zip file. We get at this step the following repository:
![grafik](https://user-images.githubusercontent.com/12232328/191059738-e1b7a7e0-8a21-4692-bb30-382d86719076.png)

The `pom.xml` is specific to maven. For more information, please take a look at [maven](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html)

What is our interest is in the folder `src` where the structure is as follows:
![001_folder_structure drawio](https://user-images.githubusercontent.com/12232328/191062924-0c33e777-4ec5-4973-8b04-c404ad7f0e5e.png)

The java folder will contain all back-end java files, and the resources folder will contain all front-end files.


Now is the time to create the web application!



### Front-end 
Let's start with the HTML file `home.html` that we create in the folder `template`.

## Back-end 

### Run the project with maven

First, compile the project with the command `maven package`. Then run the project with the command ` java -jar .\target\springTutorial-0.0.1-SNAPSHOT.jar`. It is usually easier to use IDE such as [inteliJ](https://www.jetbrains.com/idea/)
