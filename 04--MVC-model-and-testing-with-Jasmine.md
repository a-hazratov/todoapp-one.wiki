1. MVC model overview and the implementation in the code.

![mvc](https://user-images.githubusercontent.com/61400235/103017863-3064af00-457f-11eb-9871-90e30b8f5378.jpg)

MVC is a design pattern used to help build frameworks for applications. It is made of three sections the Model,
View and Controller. 
* The Model.
The model represents the data and the logic of the app. This is where the data is manipulated and/or saved. 
In our app, in addition to the Model, we created store.js file in order to help the Model deal with saving
the data in the local storage. 

* The View.
The view is the only part of the pp the user interacts with directly. It is attached to the model and in turn 
displays the model's data. In our app, we created an assistant file template.js that handles the way what 
new items will look like once they are added. 

* The Controller.
The controller is the go-between for models and views. It relays data from browser to app and from app to browser.
The controller receives users' input and interprets all user actions, then goes between model and vie to connect them.
There is the helper file called helper.js that was created in order to assist the controler with tasks. 

           **Jasmine testing**
Jasmine is an open-source testing framework for Javascript that enables us to use behavior-driven development and make sure
that the code does what it is supposed to do.  
A large number of test suites were created in order to test the functionality of the key features of the app. 

In order to run the tests, the Jasmine node package needs to be installed.
Follow the link to learn more about the installation process:
[Using Jasmine with node ](https://jasmine.github.io/setup/nodejs.html)



 

 