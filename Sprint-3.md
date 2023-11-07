


# Implemented Business Questions for Sprint 3

## Old Business Questions

* **Type 1:** What is the average app usage time per day?

* **Type 2:** In which of the four categories (felonies, misdemeanors, felony-misdemeanors, and infractions) is the crime classified?

* **Type 3:** Which core functionality is being used in average less than 10 times in a week by the users?

* **Type 3:** Which is the least used core functionality? How many times is it being used in a week?

* **Type 3:** Are users requesting any specific features that we haven't implemented?

* **Type 5:** Question: What is the distance between the user and the closest report made in the last day?

## New Business Questions

Implement 6 business questions (BQ). These questions are different from the BQs from Sprint 2. (This is evaluated during the Viva voce)

* **Type 1:** What are the statistics of use of our app per day, per week and per month?

![What are the statistics of use of our app per day, per week and per month?](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/What%20are%20the%20statistics%20of%20use%20of%20our%20app%20per%20day%2C%20per%20week%20and%20per%20month%3F.png)

* **Type 1:** What is the most reported bug category?

![](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/What%20is%20the%20most%20reported%20bug%20category%3F.png)

* **Type 2:** Which neighborhood has the most felonies?

<img width="185" alt="type2Questions(1)" src="https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/101802877/b9965f1d-dbb9-4fa5-83ce-c4cadc299791">

* **Type 2:** How close was the last crime committed?

<img width="185" alt="type2Questions(1)" src="https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/101802877/b9965f1d-dbb9-4fa5-83ce-c4cadc299791">

* **Type 3:** What is the most used functionality of the app this past week?

![What is the most used functionality of the app this past week?](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/What%20is%20the%20most%20used%20functionality%20of%20the%20app%20this%20past%20week%3F.png)


* **Type 3:**  How many people are using our app in each city per day, per week and per month?

![](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/How%20many%20people%20are%20using%20our%20app%20in%20each%20city%20per%20day%2C%20per%20week%20and%20per%20month%3F.png)

* **Type 4:** How many crimes have been committed in each address?

![](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/How%20many%20crimes%20have%20been%20committed%20in%20each%20address%3F.png)

* **Type 4:** Which locality has the least amount of crimes?

![](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Which%20locality%20has%20the%20least%20amount%20of%20crimes%3F.png)


* **Type 5:** In which of the four categories (felonies, misdemeanors, felony-misdemeanors, and infractions) are most of the crime classified?

![](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/In%20which%20of%20the%20four%20categories%20(felonies%2C%20misdemeanors%2C%20felony-misdemeanors%2C%20and%20infractions)%20are%20most%20of%20the%20crime%20classified%3F.png)

* **Type 5:** In which neighborhoods is most of the crime happening?

![Crime Happening](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/In%20which%20neighborhoods%20is%20most%20of%20the%20crime%20happening%3F.png)



# List of Implemented Functionality

* Loading Screen
* Log In
* Register
* Map location
* Pre-saved locations
* Edit pre-saved locations
* Directions to last travels from history
* Directions to pre-saved locations
* Directions to new locations
* Estimated time for arrival to destination
* Report a crime at your location
* Light/Dark Mode
* Turn On/Off Notifications
* Change App Volume
* Change app language
* Save settings
* Send suggestions
* Send complaints
* Access profile
* Change profile picture
* Take picture for profile picture
* Upload profile picture from device
* View travel history
* Sign out of account
* Reload last page when Internet connection was lost
* View closest incident
* View most dangerous neighborhood
* Register birth date using a calendar picker
* Hide or show password input

# Eventual Connectivity Solutions

Our Connectivity Solutions are based on constantly communicating to the user about their connection. That way, the anti-patterns are avoided, as the user knows, for example, why the map is blurry.

## Android 

In Flutter/Dart, every time that the user tries to go to another view or use a function that needs Internet (such as submitting data) we first check the state of the user connection.

![Imagen de WhatsApp 2023-11-06 a las 22 44 37_5e83c09d](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/dc0eeaa1-5d4c-43fe-9ee0-9c947923fad0)

If the user has an active connection, we allow the change of view or the activity to proceed. Otherwise, we relocate the user to the "NoConnectiviyView", that you can see below. 

![NoConnectivityView(2)](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/101802877/ca501d4c-e0f1-4eef-91f2-f7446c2bffda)

On this view, the user is noticed that he is not connected to Internet. It is heavily suggested that he clicks on the "Retry" button once his connection is back. If he clicks on "Retry" but he still isn't connected, a pop-up will appear explaining more in details that he has to connect to Internet first and he will stay stuck on the same view. 
However, if he clicks on "Retry" and his connection is back, he will be relocated to the view of what he was doing previously, with the information (input he had already typed in) saved, in most cases. In the following video, you can see the realization of this scenario.


https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/101802877/62ca5ad9-09c6-4518-97b5-c27434658f43

# Implemented Eventual Connectivity Strategies

## IOS

In IOS we created a file named Repository. In this file we handle the connectivity using Network, an IOS library which we imported. The code can be seen in the following image: 

![Code for Network Connection](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/26c0b864799e5c709a58c10432636c2d86c970af/Pictures/Screenshot%202023-11-05%20at%209.17.51%20PM.png)

This is the main file where the network method is located. Then each controller calls this file to check the network connection of each view. Below, you will find three things:
1. An image of the small snippet of code on one of the view controllers.

![Code for Network Connection](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/26c0b864799e5c709a58c10432636c2d86c970af/Pictures/Screenshot%202023-11-05%20at%209.17.51%20PM.png)

2. A video of what happens when the connectivity works fine. 
The video can be found in the following link: 

https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Coonectivity.mov


# Implemented Local Storage Strategies

## IOS

In IOS, we dealt with small things that did not take up a lot of storage in local storage. There are 2 categories that we saved in the local storage; system settings and saved addresses (that are a maximum of four.) Below part of the code of how the local storage is handled can be seen below in the second category that was mentioned. 

![](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/ChangeAddressViewController.png)


## Android
In Android we used preferences to store elements like the Crime Report that the user is writing before he sends it, so if the user tabs to other app or closes it his information wont be lost unless he sends the report. 

[Video](https://youtu.be/RKOLuxhWPsw)

![image](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/dfea036a-fd27-4281-be4a-87b225cf74c0)


# Implemented Multi-Threading Strategies
## Android

A thread for constantly updating map location

In Android we use Futures to manage the requests we make to get information from different places of the Pipeline, as is show there the future promises that he'll get a response from the URL Request that's being made to the Cloud Platform, once the get the response they decode it and get the neighborhood with the most felonies.

![image](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/dfb6160b-9a7d-4ddd-a7f0-85d2afad945a)

Also, we didn't manage directly isolates. We used computes instead, in order to create a worker thread whenever a heavy computation takes place, and killing it when the computation finishes. For example, by storing the data locally, and making the necessary validations.

<img width="700" alt="image" src="https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/c942b770-4d1c-482f-a65e-01e5f656dc65">


## IOS

Multi-threading in IOS uses the Grand Central Dispatch, which is a centralized and user friendly way to handle concurrency and multi-threading. We use it often in IOS, the following code is just one example.

![async](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint3/multithreading_async.png)

As a whole the strategy is to reduce overhead, which means minimizing usage without harming performance or leading to bugs. The code uses main.asyncAfter which is executed in the main thread and after 7 seconds goes to the log in view or the home view as necessary. It is done in the main thread because it changes the UI which can only be handled by the main thread of the app.

# Implemented Caching Strategy

## IOS

In IOS for our users' profile picture the image is cached with the strategy cached on network response. This means that the network is asked to retrieve the image and then it is duplicated in cache. Here we have one view, our profile view, where the user can choose to put a personalized image, that they can upload via there camara role or take a picture, to not use the icon anymore. 

![](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Image.png)


## Android

For the information that the users gets from the Backend about the Neighborhood with more counts of felonies we use a cache to save the data and dont have to check inside the database unless the data has changed.

![image](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/7a1ec5e6-5b3e-44a2-be78-7393c1ce82dc)

# Ethics Component

[Link to Video](https://youtu.be/_SwT-XWRS-g)

# Final Remarks

For our work flow we used the Github Project for which we worked with one for each Repository, corresponding to the tasks needed within each one. These are:

* [Documentation Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/1)

* [iOS Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/5)

* [Android Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/6/views/1)

* [Backend Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/3)