# **Deploying Application on Heroku**

 ### **Name: Sahaja Adavelli**
###  **Class I’d: 01**

### **Deployment link:** https://testinglab10.herokuapp.com/
### **Assignment Objective:** 
The purpose of this assignment is to deploy the previous project to Heroku.

### **Tools Used:** 
Heroku, GitHub, Webstrom

### **Introduction:** 
 Heroku is a cloud platform. Here we are deploying lab09 to Heroku.

### **Design/Implementation:**

Following steps are included to deploy to Heroku
Step 1: Create Heroku account
 
![](https://github.com/Adavellisahaja/herokuase/blob/master/1.png)

Created account in Heroku and created new app testinglab10 .
Step 2: Link the App with Git repository
  
![](https://github.com/Adavellisahaja/herokuase/blob/master/2.png)

Go to Deploy tab and in Deployment method select GitHub. In App connected to GitHub search for repository in which you want to push your lab9 source code and connect it.

Step 3: Add Procfile, engines in package.json and change app.listen in Source code
 
![](https://github.com/Adavellisahaja/herokuase/blob/master/3.png)

Add process.env.PORT in app.listen in index.js
 
![](https://github.com/Adavellisahaja/herokuase/blob/master/4.png)

In package.json add engines with node and npm version in my system.
 
![](https://github.com/Adavellisahaja/herokuase/blob/master/5.png)

Add text file Procfile which specifies the start of the appliacation.

Step 4: Commands 
Install Heroku CLI and then Login to Heroku
 
![](https://github.com/Adavellisahaja/herokuase/blob/master/6.png)

Go to the project and initiate git and connect to app in Heroku
 
![](https://github.com/Adavellisahaja/herokuase/blob/master/7.png)

Commit the code and deploy to Heroku
 
![](https://github.com/Adavellisahaja/herokuase/blob/master/8.png)

### **Output:**

After deploying the code to Heroku, it will give link to access.
 
![](https://github.com/Adavellisahaja/herokuase/blob/master/9.png)
 
![](https://github.com/Adavellisahaja/herokuase/blob/master/10.png)

### **Conclusion:** 
From this assignment we learned how to deploy project or code to Heroku.




