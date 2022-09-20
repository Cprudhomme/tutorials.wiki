# Developing a web application with Spring boot
In this tutorial, we will see how to set up the building blocks of a web application with Spring boot.
The application will be able to retrieve information from a server and will have a progress bar for long tasks such as follow:

![grafik](https://user-images.githubusercontent.com/12232328/191271671-37fbfd24-241f-48b2-85be-2a1bd7112c1e.png)

The application follows the MVC architecture and is thus composed of several files as illustrated below:
![application architecture](https://github.com/Cprudhomme/tutorials/blob/main/001_architecture.drawio.png)

The front-end application comprises an HTML web page called `home.html`, a CSS file called `home.css`, and a Javascript file called `home.js`.
The application's back-end is composed of the main java class called `main.java`, a controller called `HomeController.java`, a model called `HomeModel.java`, and two other models called `DataModel.java` and `Progress.java`.

Let's take a look at the application workflow illustrated below:

![workflow of the application](https://github.com/Cprudhomme/tutorials/blob/main/001_workflow.png)

The HTML page gives a home page to the user allowing him to call the server resources via a button. When the user clicks on the button, a `post` request is sent to the server via `HomeController.java`, asking it to return data (in this case, an ID and a name). `HomeController.java` retrieves the data from the `HomeModel.java` and sends them back to `home.html`, which displays them. 
In a second time, we simulate long computation on the server side that creates page freezing. To give better user feedback, we add a progress bar with a status message that is asynchronously updated with AJAX. 

In a second step, we simulate a long computation on the server side that creates a page freeze. To give better feedback to the user, we add a progress bar with a status message. This progress bar is updated asynchronously with AJAX. For that, a script in `home.js` send a `get` request to  `HomeController.java` asking for the progress. Then `HomeController.java` get the process via `Progress.java` and return it to `home.js` that updates the HTML page. 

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

The front-end part is divided into  HTML, CSS, and Javascript files.

#### HTML
Let's start with the HTML file `home.html` that we create in the folder `template`.

First, we import the `home.css` that will be located in the static folder, another stylesheet for the progress bar, the JQuery and AJAX library and the `home.js` file that will also be located in the static folder.

```html
<head>
    <meta charset="UTF-8">
    <title> Developing a web application with Spring boot</title>
    <link rel="stylesheet" href="home.css" />
    <link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css">
    <script src="https://code.jquery.com/jquery-latest.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
    <script  src="home.js" ></script>
</head>
```

Then we create the body and a first section containing the form that request data from the server
```html
<body>
    <h1> Developing a web application with Spring boot</h1>
    <section>
        <form th:action="@{/data}" method="post">
            <input type="submit" value="Get data from the server" />
        </form>
    </section>
```
The URI called by the post method is `/data`. On the back-end side, we will see how listening and answering such requests on the server side.

Next, we create a section containing the progress bar and an upper message corresponding to the status of the back-end processing:

```html
    <section>
        <div id="progressbarDiv">
            <p id="progress-content">progress message</p>
            <div class="w3-light-grey w3-round">
                <div id="progressbar" class="w3-container w3-round w3-blue" style="width:0%">0%</div>
            </div>
        </div>
    </section>
```
We assign to the progress bar some style that come from `w3` API, previously linked in the header.

Then we add the last section used to display a message from the server (such as an error message), and the information retrieved ( ID and name)
```html
 <section>
        <p th:if="${message}" th:text="${message}"/>
        <p th:if="${id}" th:text="'ID:'+${id}+ ' Name:'+${name}"/>
    </section>
```
Thus we obtain the following file:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title> Developing a web application with Spring boot</title>
    <link rel="stylesheet" href="home.css" />
    <link rel="stylesheet" href="https://www.w3schools.com/w3css/4/w3.css">
    <script src="https://code.jquery.com/jquery-latest.js"></script>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.10.2/jquery.min.js"></script>
    <script  src="home.js" ></script>
</head>
<body>
    <h1> Developing a web application with Spring boot</h1>


    <section>
        <form th:action="@{/data}" method="post">
            <input type="submit" value="Get data from the server" />
        </form>
    </section>

    <section>
        <div id="progressbarDiv">
            <p id="progress-content">progress message</p>
            <div class="w3-light-grey w3-round">
                <div id="progressbar" class="w3-container w3-round w3-blue" style="width:0%">0%</div>
            </div>
        </div>
    </section>

    <section>
        <p th:if="${message}" th:text="${message}"/>
        <p th:if="${id}" th:text="'ID:'+${id}+ ' Name:'+${name}"/>
    </section>
</body>
</html>
```

#### CSS
For the CSS, we create the file `home.css` with the following basic style:
```css
* {
  -webkit-box-sizing: border-box;
  box-sizing: border-box;
  text-rendering: optimizeLegibility;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  font-kerning: auto;
}
html {
  font-size: 12pt;
  line-height: 1.4;
  font-weight: 400;
  font-family: 'Helvetica Neue', 'Myriad Pro', 'Segoe UI', Myriad, Helvetica, 'Lucida Grande', 'DejaVu Sans Condensed', 'Liberation Sans', 'Nimbus Sans L', Tahoma, Geneva, Arial, sans-serif;
}
body {
  padding: 1em;
  margin: 0 auto;
  max-width: 800px;
}
code,
pre,
blockquote {
  padding: .2em;
  background: rgba(0,0,0,.1);
}
code,
pre {
  font-family: Consolas, "Andale Mono WT", "Andale Mono", "Lucida Console", "Lucida Sans Typewriter", "DejaVu Sans Mono", "Bitstream Vera Sans Mono", "Liberation Mono", "Nimbus Mono L", Monaco, "Courier New", Courier, monospace;
}
h1, h2, h3, h4, h5, h6 {
  margin: 0 0 .5em 0;
  line-height: 1.2;
  letter-spacing: -.02em;
}
[class*=float-] {
  margin: 0 auto 1em auto;
  display: block;
  width: auto;
  max-width: 100%;
  clear: both;
}
@media (min-width: 600px) {
  h1 { font-size: 300%; }
  h2 { font-size: 200%; }
  h3 { font-size: 180%; }
  h4 { font-size: 160%; }
  h5 { font-size: 140%; }
  h6 { font-size: 120%; }
  [class*=float-] {
    max-width: 40%;
  }
  .float-left {
    float: left;
    margin: 0 1em .5em 0;
  }
  .float-right {
    float: right;
    margin: 0 0 .5em 1em;
  }
}
```
#### JS

The javascript part aims to ask the server for the process states and update the view `home.html` accordingly.` Such process is carry out by the `frame` function such as follows:
```js
 var width = 0;
     function frame() {

          if (width >= 100) {
                     console.log("task is completed"+width);
                     clearInterval(id);
                    // Process to do when the progress bar is 100% window.location.href = "completed_url";
          } else {
                     console.log(width);
                     $.ajax({
                            url: "http://localhost:8080/progress"//local URI that should be adapt to the SERVER URI
                             }).then(function(data) {//retrieves the data provided by the server 
                                    $('#progressbar').css('width', data.value + '%');
                                    document.getElementById("progressbar").innerHTML = data.value * 1 + '%';
                                    width = data.value;
                                     document.getElementById("progress-content").innerHTML =data.message;
                                 });
          }
      }
});
```
A variable `width` is used to know when the progress bar is full to apply other processes if necessary.
In the `frame` function, the progress bar value and width are dynamically changed according to the data retrieved by AJAX in the `data` variable.
It is important to note that the fields `data.value` and `data.message` must have the same name as the fields in the class where they come from the server (`Process.java`).
This function request the data at the URI `http://localhost:8080/progress` that should be adapted to the server URI. We will see in the back-end process how to listen to the get request `/process` and answer it.

To obtain a dynamic update, the server will be called every 500ms by using the function `setInterval(frame, 500);
```js
    var id = setInterval(frame, 500);
```
Thus we obtain the following code for `home.js`:
```js
 $(document).ready(function () {
    var width = 0;

    var id = setInterval(frame, 500);
    function frame() {

          if (width >= 100) {
                     console.log("task is completed"+width);
                     clearInterval(id);
                    // Process to do when the progress bar is 100% window.location.href = "completed_url";
          } else {
                     console.log(width);
                     $.ajax({
                            url: "http://localhost:8080/progress"//local URI that should be adapt to the SERVER URI
                             }).then(function(data) {//retrieves the data provided by the server
                                    $('#progressbar').css('width', data.value + '%');
                                    document.getElementById("progressbar").innerHTML = data.value * 1 + '%';
                                    width = data.value;
                                     document.getElementById("progress-content").innerHTML =data.message;
                                 });
          }
      }
});
```
Now it is time to write the back-end side!

## Back-end 

### Run the project with maven
The backend is composed of 5 java classes. The first class is the main class that we just ignore for this tutorial, the second is the controller `HomeController.java`, the third is the main model `HomeModel.java`, the fourth is the sub-model `DataModel.java` used to provide the value requested by the view, and the last is the `Progress.java` used to give feedback about the process stages to retrieve the data.


### Models
Let's start with models. `DataModel.java` and  `Progress.java` are very straightforward. However, the fields are parsed by Spring for answering data request, so we have to carefully consider their field names.

We have the following code for `DataModel.java`:
 ```java
package info.ponciano.Springtutorial001;
public class DataModel {
    private int id;
    private String name;

    public DataModel(int id, String name) {
        this.id = id;
        this.name = name;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }
}

```
Same wise, we have the following code for `Progress.java`:
 ```java
package info.ponciano.Springtutorial001;
public class Progress {
    private int value;
    private String message;

    public Progress(int value, String message) {
        this.value = value;
        this.message = message;
    }

    public int getValue() {
        return value;
    }

    public void setValue(int value) {
        this.value = value;
    }

    public String getMessage() {
        return message;
    }

    public void setMessage(String message) {
        this.message = message;
    }
    @Override
    public String toString() {
        return "Progress{" +
                "value=" + value +
                ", message='" + message + '\'' +
                '}';
    }
}
```
The most important model part is in `HomeModel.java`, which coordinates the other models. 
In this model, the run function is added to simulate the data retrieving process and update the progress status defined as a field.
Thus, we get the following code:
```java 
package info.ponciano.Springtutorial001;

public class HomeModel implements Runnable {
    private Progress progress;
    private DataModel data;

    public HomeModel() {
        this.progress = new Progress(-1, "No work in process");
        this.data = new DataModel(1, "Ponciano");
    }

    public Progress getProgress() {
        return progress;
    }

    public DataModel getData() {
        return data;
    }
    @Override
    public void run() {
        this.progress.setValue(0);
        this.progress.setMessage("Retrieving data...");

        // processing simulation
        int compute = 10000000;
        for (int i = 0; i < compute; i++) {
            System.out.println(i);
            this.progress.setValue(i*100/compute);
        }


        this.progress.setValue(100);
        this.progress.setMessage("Completed!");
    }
}
```
### Controler 
It is time to finish this small web application by creating the controller. The controller is the core of a web application. Usually, we have on lr for each view (HTML page).

First we initialise the controller as follow:
```java
package info.ponciano.Springtutorial001;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
public class HomeController {
    private HomeModel model;

    public HomeController() {
        model = new HomeModel();
    }
```
Due to the view previously created, the controller has to listen and answer the following URLs:
* /
* /progress
* /data

The first method answering the URL `/` return a String corresponding to the HTML file name stored in the folder `template`. Spring does the rest !

```java
 @GetMapping("/")
    public String getHome(){
        return "home";
    }
``` 
The second method answering the URL `/process` return a Java instance of `Progress` extracted from the model. Spring parse it in `@ResponseBody`.
```java
    @GetMapping( "/progress")
    public @ResponseBody Progress getProgress() {
        return this.model.getProgress();
    }
``` 


We get the following code for `HomeContoller.java`
```java
package info.ponciano.Springtutorial001;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.ResponseBody;

@Controller
public class HomeController {
    private HomeModel model;

    public HomeController() {
        model = new HomeModel();
    }

    @GetMapping("/")
    public String getHome(){
        return "home";
    }

    @GetMapping( "/progress")
    public @ResponseBody Progress getProgress() {
        return this.model.getProgress();
    }

    @PostMapping("/data")
    public String getData( Model model)  {
        this.model.run();
        DataModel data = this.model.getData();
        //add attributes to the model
        model.addAttribute("id",data.getId());
        model.addAttribute("name",data.getName());
        return "home";
    }
}

``` 
## Running the Web App
First, compile the project with the command `maven package`. Then run the project with the command ` java -jar .\target\springTutorial-0.0.1-SNAPSHOT.jar`. It is usually easier to use IDE such as [inteliJ](https://www.jetbrains.com/idea/)

Here we are! you can download the complete code in the following git:  [Springtutorial001](https://github.com/Cprudhomme/tutorials/tree/main/Springtutorial001)
