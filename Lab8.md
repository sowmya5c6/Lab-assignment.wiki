### sowmya yalamanchili

### class id:91

 # CS5551 Advanced Software Engineering LAB

## ASSIGNMENT #8 Lab


***

**Objective**

The main aim of this tutorial is to use a cordova plugin.We need to analyze the application using the Yslow.

**YSLOW:**

Feature highlights

Grades web page based on one of three predefined ruleset or a user-defined ruleset;

It offers suggestions for improving the page's performance;

Summarizes the page's components;

Displays statistics about the page;

Provides tools for performance analysis, including Smush.it™ and JSLint.

***

**Softwares/Tools Used**

Brackets,Ionic,Angular JS,YSLOW

Plugins Used - GeoLocation ($cordovaGeolocation)


***

**Application Description:**

I have created an application using my previous ionic mashup Application (Mashup of Google Knowledge Graph API and text to speech API). In this application, I used Cordova geolocation API to track down the coordinates of the  current location and display them accordingly.

On clicking “Login” button, user should be navigated to “Home” page.

On clicking “Register” button, user should be navigated to “Registration” page.

The below screenshot indicates the login page which contains username and password.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-1.png)

On clicking the Login page validation will exists which means while we enter the wrong credentials the alert mess age will be displayed.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-2.png)

Onclicking the register button the user will be redirected the register page and after successful registartion user need to click the goback button to come to the login page.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-3.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-4.png)

After registering the user will be directed to the login page where he will login with the credentials.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-5.png)

After succesfull login the user will be directed to the location page where he can operate 3 buttons.If the user clicks on the Geolocation button he will be prompted to allow to find the current location.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-16.png)

After user allows the requested permission the lattitude and longitude of the current location will be returned.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-17.png)

When the user clicks on the Logout button he will be redirected to the login page.If the user clicks on the mashup page he will be redirected to the home page.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-6.png)

In the Home page 3 buttons will be there we need to enter the text to display the description regarding that and and text to speech api is also used.If we enter the word in the text field it will display the description regarding the word because of the knowledge graph api used.After clicking try other button the search text field will be refreshed.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-7.png)

Below are the screenshots in the android emulator.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/Selection_019.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/Selection_020.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/Selection_024.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/Selection_021.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/Selection_022.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/Selection_023.png)


I have used Yslow to analyse the performance of all the htmls pages used in the applications.

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-12.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-13.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-14.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-15.png)

![](https://github.com/sowmya5c6/Lab-assignment/blob/master/Lab8/Documentation/lab8-18.png)


***

**References**

ASE Tutorial-7

http://stackoverflow.com

http://yslow.org/

http://ngcordova.com/docs/plugins/










