# Implemented Business Questions

We need 6 Business Questions implemented.

* Type 2 Question: How many days, on average, pass between user-reported safety concerns on specific routes?

Data is showed in a pop up when the user clicks on the street. An image of that is shown below: 

* Question
Implementation

* Question
Implementation

# Analytics Pipeline
![image](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/d74e9e6d-4813-4841-be4e-760f6d06e669)

We choose to use a Facade Pattern because we wanted to have a Backend that's integral and have atomic services that work for both apps, using all the data in just one place, trying to focusing all the data for both, because we know that the data we are going to manage it's important, they are reports from the police and it's true that every user should see the same app in real time.

Also we want to make sure that the Microsystems of the App are not operational in just one app, we want both to be totally homogeneus in the amount of data they got and for that reason we want a have them build in the backend, briging information to a Facade that it's going to retrieve all the info the APP needs to work.

PICTURE

## Rationale

# Architectural Design
We need at least 6 implemented

## Architecture Patterns

For iOS and Android we used the Model View Viewmodel (MVVM) architectural pattern, as we believe it is the most suited for our needs. In the reading the model is the following picture. The MVVM is a presenter with embedded data, which allows the use of an an abstraction of the View in the Viewmodel. What this allows in using commands/methods of the view, and having a two-way communication from Viewmodel to Model and vice versa.

![mvvm_Model](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/mvvm.png)

For iOS we implemented it by creating classes ViewModel and Views separately, where the View instances the ViewModel to utilize the functions and variables it may contain.
 
![mvvm1](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/ios_mvvm_1.png)
![mvvm2](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/ios_mvvm_2.png)


## Design Patterns

We used the following design pattern:
* Observer
* Decorators 
* Sigleton
* Facade

The observer is a behavioral design pattern which lets "define a subscription mechanism to notify multiple objects about any events that happen to the object they’re observing (Guru)." This helps define a one - to - many dependacy between objects. 
> https://refactoring.guru/design-patterns/observer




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
* [https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/3](Backend Backlog)
