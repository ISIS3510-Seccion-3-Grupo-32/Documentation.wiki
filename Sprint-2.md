# Implemented Business Questions

* **Type 1 Question: What is the most common cause of app crashes at peak hours in a week?**

* **Type 1 Question: What the average time of loading of the app during peak hours in a day?**

* **Type 1 Question: What is the average app usage time per day?**

* **Type 2 Question: How many days, on average, pass between user-reported safety concerns on specific routes?**

Data is showed in a pop up when the user clicks on the street. An image of that is shown below: 

* **Type 2 Question: In which of the four categories (felonies, misdemeanors, felony-misdemeanors, and infractions) is the crime classified?**

* **Type 2 Question: Which streets have the highest rate of crime classified as felonies?**


# Analytics Pipeline
For our Backend, which contains both Business and Analytics, we needed to make a single one for both apps. Which is why we used the Facade Pattern because as it allows it to be integral and atomic services that work for both apps. It allows us to use all the data in just one place, and aggregating data from both Apps which is needed for our functions. Similarly, the micro systems are operational and useful for both, allowing for less work and more homogeneous in the services provided to the users, regardless of device used. This means our backend's deployment, to follow the pattern, looks like this:

![image](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/d74e9e6d-4813-4841-be4e-760f6d06e669)

In regards to our specific analytics pipelines we used the crashlytics from Fireblocks and created our own.

RATIONALE


# Architectural Design

## Architecture Patterns

For iOS and Android we used the Model View Viewmodel (MVVM) architectural pattern, as we believe it is the most suited for our needs. In the reading the model is the following picture. The MVVM is a presenter with embedded data, which allows the use of an an abstraction of the View in the Viewmodel. What this allows in using commands/methods of the view, and having a two-way communication from Viewmodel to Model and vice versa.

![mvvm_Model](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/mvvm.png)

For iOS we implemented it by creating classes ViewModel and Views separately, where the View instances the ViewModel to utilize the functions and variables it may contain. That means that within the project we've created separate folders for each one as seen in the following images. Similarly, the class declarations are congruent to the structure, instancing as necessary their ViewModel counterpart.
 
![mvvm3](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/ios_mvvm_3.png)
![mvvm1](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/ios_mvvm_1.png)
![mvvm2](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/ios_mvvm_2.png)


For Android we chose MVVM pattern too and as we show in the following model we gathered our design patterns folowing the Architecture Pattern
![Modelo Componentes - Design Patterns Android (1)](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/c1ee8491-4c69-4412-90e1-0a0ec0f1cf48)

## Design Patterns

We used the following design pattern:

* Decorators 
* Sigleton

* Observer
The observer is a behavioral design pattern which lets "define a subscription mechanism to notify multiple objects about any events that happen to the object they’re observing (Guru)." This helps define a one - to - many dependacy between objects. 
> https://refactoring.guru/design-patterns/observer


* Facade

In Android we used facade to manage the reports of the events that were hapenning in the city, we did it because we want to notify the reports in an atomic form and we want to avoid collisions between reports, using only one subsistem to add the info to the database, we did it like that because the reports that we are developing are prescripted and have clear and premade subjects, so we dont have to process any words or inputs from the user.

![image](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/a6db948c-e66d-463c-b0c8-70f0e2657e41)

Our facade its importing all the subsistems that send the information to the Firebase, the subsystem its only accesible from the facade and it's used when the user sends a premade report.
![Imagen de WhatsApp 2023-10-03 a las 17 23 56_91fd5b67](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/9a977702-d938-4d8a-b21d-3fef58176477)

![Imagen de WhatsApp 2023-10-03 a las 17 24 43_6a55f156](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/6aad9a83-f715-4c84-af33-e645ab5b262d)


# List of Implemented Features

* functionality that uses at least one sensor in the phone.
* functionality that answers type 2 questions.
* functionality that is context aware.
* functionality that is considered smart features.
* functionality that allows users authentication.
* functionality that uses external services. (One functionality different form
authentication should be connected to the backend).

# Ethics Component

Link to video

# Final Remarks

For our work flow we used the Github Project for which we worked with one for each Repository, corresponding to the tasks needed within each one. These are:
* [Documentation Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/1)
* [iOS Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/5)
* [Android Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/6/views/1)
* [Backend Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/3)