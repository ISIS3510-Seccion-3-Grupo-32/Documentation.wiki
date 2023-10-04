# Implemented Business Questions

For our Business Questions, according to what we discuss in class, we implemented some of them on our own without any third parties, and others we used support on third parties. In total, these sum up over the required ones, however as the Firebase based ones are simpler to implement, we will focus on explaining and showing our non-Firebase ones first, and afterwards the different parts of the Analytics Dashboard that help us answer more Business Questions. First and most importantly are the following self-implemented Business Questions:

* **Type 2:** In which of the four categories (felonies, misdemeanors, felony-misdemeanors, and infractions) is the crime classified?

For our Analytics Persona we've developed a view for the number of occurrences of different types of crimes. This is generated from the descriptions of users of their crime, is processed and from there our model classifies it a type of crime based on the categories.

![bq](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/bq.jpeg)

This process was developed by integrating our firebase database with GCP buckets, creating a job that exports the data registered by the users. After this jobs finishes, the data is moved to BigQuery tables, where our PowerBi Dashboard consumes the data, and display its to the user.

* **Type 3:** Are users requesting any specific features that we haven't implemented?

For this we have included a PQRS form, within the App there is link to this form. Therein through the Suggestions users can request specific features that they might need. This way we can compile their requests and recognize if they are requesting features, and if so, which ones. The following is an example of what the forms looks like with one sample answer from the developers side.

![example](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/PQRS%20forms.png)

* **Type 5:** Question: What is the distance between the user and the closest report made in the last day?

Implementation can be seen in the following picture. In this a user upon opening the app can visualize this information of nearest report made.

![Imagen de WhatsApp 2023-10-03 a las 21 12 50_58b279ec](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/ab73974a-7331-459c-9a6d-a9d66e8e9f2f)

Secondly are the Business Questions implemented with the help of Firebase:

* **Type 1:** What is the average app usage time per day?

Utilizing Firebase they can show a graph for average time of interaction in the last 7 days. We specifically had to configure it to show the last week, and it could be changed to showcase specific weeks or longer periods. However, for our Business Question we only show the last 7 days, a seen in the figure below:

![bqt2](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/BQ_T2_avg_time.png)

* **Type 3:** Which core functionality is being used in average less than 10 times in a week by the users?

* **Type 3:** Which is the least used core functionality? How many times is it being used in a week?

For both of these we also employed the Firebase analytics, where we can visualize the number of events for each event type, this allows us to recognize what is being used least and how much it is, and also which are being used less than 10 times a week on average. This also means that as new core features are developed and added we can include them to our analytics. And similarly, we can shift our time scale to specific weeks to visualize the average usage by users of functionalities

![bq3mostused](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/BQ3_most_used.png)


# Analytics Pipeline
For our Backend, which contains both Business and Analytics, we needed to make a single one for both apps. Which is why we used the Facade Pattern because as it allows it to be integral and atomic services that work for both apps. It allows us to use all the data in just one place, and aggregating data from both Apps which is needed for our functions. Similarly, the micro systems are operational and useful for both, allowing for less work and more homogeneous in the services provided to the users, regardless of device used. This means our backend's deployment, to follow the pattern, looks like this:

![image](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/d74e9e6d-4813-4841-be4e-760f6d06e669)

In regards to our specific analytics pipelines we used the Firebase for their analytics engine, crashalytics and performance. For that aspect we installed the corresponding libraries and SDK for each one, and included our keys so that both applications combine to a single backend. 

# Architectural Design

## Architecture Patterns

For iOS and Android we used the Model View Viewmodel (MVVM) architectural pattern, as we believe it is the most suited for our needs. In the reading the model is the following picture. The MVVM is a presenter with embedded data, which allows the use of an an abstraction of the View in the Viewmodel. What this allows in using commands/methods of the view, and having a two-way communication from Viewmodel to Model and vice versa.

![mvvm_Model](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/mvvm.png)

iOS Class Diagram:
![mvvmios](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/MVVM_ios.drawio.png)

For iOS we implemented it by creating classes ViewModel and Views separately, where the View instances the ViewModel to utilize the functions and variables it may contain. That means that within the project we've created separate folders for each one as seen in the following images. Similarly, the class declarations are congruent to the structure, instancing as necessary their ViewModel counterpart.
 
![mvvm3](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/ios_mvvm_3.png)
![mvvm1](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/ios_mvvm_1.png)
![mvvm2](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/ios_mvvm_2.png)



Android Class Diagram:

In this Diagram, we can appreciate the design patterns implemented, which is MVVM as well:

![Modelo Componentes - Design Patterns Android (2)](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/5710c9bc-5781-4f5c-a655-ce0d88dc0c06)

<img width="476" alt="image" src="https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/f599ee99-cc61-4bb5-9b7c-559a59151f76">

Here we can see the implementation of the communication inside a View, where it uses the Provider to ensure that the communication follows de MVVM design pattern, binding the ViewModel, but without making a direct request.

<img width="519" alt="image" src="https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/c02e3073-03e9-484f-b883-7c1bef34c76f">

In this image it is possible to see a ViewModel, extending ChangeNotifier that allows to ViewModel to notify the Views of the changes, without having a direct communication, using the NotifyListener dart function. (Line 36)



## Design Patterns
We used the following design pattern:

### Singleton
In Android we defined a singleton class for managing authentication, as it is also possible to appreciate in the previous image. We ensure this class is a singleton by using a private constructor (Line 6) managing a final static single instance of the class (line 7) and allowing its acces only by using the factory, that manages the access to the class, always returning the same instance, representing a singleton management.

### Decorators
For the Decorators we implemented the following classes, the SafeGoMap (Map to be decorated), SafeGoMapDecorator abstract class that defines the structure of the decorators, and MapDecorators, package that includes the classes that decorate the Map:

<img width="160" alt="image" src="https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/05e86df9-43af-4633-9f1a-a3cc16de9a48">

As shown in the following image, the SafeGoDecorator class defines the structure of the decorators:

<img width="372" alt="image" src="https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/e2076f7b-6947-464a-8766-4c0df52ed6d3">

And the MapDecorators decorates the map including layers as following:

<img width="369" alt="image" src="https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/99026591-6ecb-4d61-82e4-1dff844f6077">


### Observer

![ios_observer](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/ios_observable.png)

The Observer Pattern, as we saw in class, is behavioral and has a subject/provider and an observer. In SwiftUI by using ObservableObjects we are implementing it as this type of class alongside the internal implementation of SwiftUI works on this pattern. In our case, our ViewModels are all ObservableObjects that we use. We chose this Pattern as it allows the state changes required for MVVM and the separation of these also needs, and is easily implemented within SwiftUI as it is the recommended way of working with MVVM. Thus we can distribute notifications between our View and ViewModel.

### Facade

In Android we used facade to manage the reports of the events that were hapenning in the city, we did it because we want to notify the reports in an atomic form and we want to avoid collisions between reports, using only one subsistem to add the info to the database, we did it like that because the reports that we are developing are prescripted and have clear and premade subjects, so we dont have to process any words or inputs from the user.

![image](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/a6db948c-e66d-463c-b0c8-70f0e2657e41)

Our facade its importing all the subsistems that send the information to the Firebase, the subsystem its only accesible from the facade and it's used when the user sends a premade report, but it respects the MMVM model so they have and intermediate subsistem that's called ReportsViewModel
![Imagen de WhatsApp 2023-10-03 a las 17 23 56_91fd5b67](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/9a977702-d938-4d8a-b21d-3fef58176477)
![image](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/202e1a32-2ebb-4b38-9ec2-28e0a9117730)

![Imagen de WhatsApp 2023-10-03 a las 17 24 43_6a55f156](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/6aad9a83-f715-4c84-af33-e645ab5b262d)

## Factory

This is a factory patter because the ButtonFactory struct encapsulates the creation of SGButtonLR instances by offering a static method, createButton(title:action:). This method abstracts the details of how the SGButtonLR is created, allowing the consumer to request a new button instance by providing a title and an action closure. This separation of concerns and centralization of creation logic align with the factory pattern's principles, promoting code organization, reusability, and maintainability.

![factory](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/factoryios.jpeg)

# List of Implemented Features

## Feature with a Sensor

Geolocation is an important sensor, especially in our application related to maps and navigation. Our app uses the device's own geolocation sensor to accurately determine a user's location on Earth. Furthermore, in our specific context, we use geolocation to establish the starting point from which the user will begin their route in a safer manner. This feature is fundamental in ensuring an optimal and secure navigation experience in our applications. In the future we wish to use this even more and be able to share this with friends within the app or even outside of it, as an added safety feature.

## Feature that Solves Type 2 Questions

Our Type 2 Question, seen above, is "In which of the four categories (felonies, misdemeanors, felony-misdemeanors, and infractions) is the crime classified?" which is answered in the following feature. also we get this reports by using the users reports in app, and saving that information inside our backend. 

![Imagen de WhatsApp 2023-10-02 a las 18 04 59_259b87c4](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/c1fa7acd-ef1c-4fdb-9f5d-6d377c1eb5c0)


![Imagen de WhatsApp 2023-10-03 a las 21 51 40_941d5535](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/60206565/fc3b2682-9906-4998-8a80-fb6bd69b265e)


## Context Aware Feature

Our geolocation feature, which enables applications and services to deliver location-specific information and content to users, displays a pin on the map. This pin serves as an actuator in the graphical user interface (GUI)

## Smart Feature

The Smart Feature implemented improves the user's experience by showing them the nearest crime reported on the same day, which allows them to easily gauge the danger of the zone they are currently in. It does this automatically upon opening and is data driven by dynamically updated based on the most recent reports, and it recalculates the results with a new distance vector showcased to the users.

![Imagen de WhatsApp 2023-10-03 a las 21 12 50_58b279ec](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/ab73974a-7331-459c-9a6d-a9d66e8e9f2f)

## User Authentication Feature

We implemented both authentication and registration. 
In both Android and IOS we have a view where the user is able to authenticate themselves before using the other functionalities of the app. Below, both the IOS and the Android view can be seen respectively. 

![IOS Authentication view](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/Authentication.jpeg)

![android view](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/Authentication%20Android.jpeg)

As it has been mentioned previously, we first designed the views in figma, and chose the color palette, therefore, both views are fairly similar, nonetheless, minor differences can be seen, since one was done on flutter and the other on swift. Snippet of the same part of both codes are also shown above. 

![IOS Registration View](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/blob/main/Pictures/Sprint2/Registration.jpeg)


## Feature with External Service

We retrieve the location of previous reports within the Backend to our Reports Database. This allows us to show the user the nearest crime. By accessing the Backend we are reaching an External Service.

![Imagen de WhatsApp 2023-10-03 a las 21 12 50_58b279ec](https://github.com/ISIS3510-Seccion-3-Grupo-32/Documentation/assets/69643723/ab73974a-7331-459c-9a6d-a9d66e8e9f2f)


# Ethics Component

[Link to Video](https://youtu.be/wmER_yIAbvY)

# Final Remarks

For our work flow we used the Github Project for which we worked with one for each Repository, corresponding to the tasks needed within each one. These are:
* [Documentation Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/1)
* [iOS Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/5)
* [Android Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/6/views/1)
* [Backend Backlog](https://github.com/orgs/ISIS3510-Seccion-3-Grupo-32/projects/3)