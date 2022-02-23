## High-level system organization

Introducing an architecture for this application will increase the app’s robustness and makes the app easier to test. The app architecture defines the boundaries between parts of the app and the responsibilities each part should carry out. So, each application should have at least two layers. They are the UI layer and data layer. Additionally, the domain layer is added to the application to simplify and reuse the interactions between the UI layer and the data layer.


<p align="center">
<img src="https://user-images.githubusercontent.com/89646486/155401012-2e10dc55-3003-4282-a23c-8fb120d2d198.png" width="500" height="300"></p>


>### UI layer

The UI layer (or presentation layer) is responsible for displaying application data on the screen.  It also serves as the primary point of user interaction. The UI should refresh whenever the data changes, whether due to human engagement (for example, hitting a button) or external input (for example, a network response). It is a visual representation of the application state as retrieved from the data layer.

There are two parts to the user interface layer:

UI elements that appear on the screen to display data. Views or Jetpack Compose functions can be used to create these items.
ViewModel classes are state holders that store data, show it to the user interface, and handle logic.

The actions performed by the UI layer are as follows,

* Consume app data and transform it into data the UI can easily render.
* Consume UI-renderable data and transform it into UI elements for presentation to the user.
* Consume user input events from those assembled UI elements and reflect their effects in the UI data as needed.
* Repeat steps 1 through 3 for as long as necessary.
<p><br></p>


> ### Domain layer

The domain layer is an optional layer and it lays between the UI layer and the data layer. It encapsulates complex business logic or simple business logic that is reused by multiple ViewModels.

It provides several advantages to the system. They are,

* It avoids code duplication.
* It improves readability in classes that use domain layer classes.
* It improves the testability of the app.
* It avoids large classes by allowing you to split responsibilities.  
<p><br></p>

> ### Data layer


The data layer contains application data and business logic. This business logic gives value to the application. It determines how application data must be created, stored, and changed. It is made up of real-world business rules.

The data layer contains repositories that contain zero to many sources. Two repository classes have been created to handle data in the application. 


Responsibilities of repository classes are as follow,

* Exposing data to the rest of the app.
* Centralizing changes to the data.
* Resolving conflicts between multiple data sources.
* Abstracting sources of data from the rest of the app.
* Containing business logic.
<p><br></p>



## The flow of data through the system

<p align="center">
<img src="https://user-images.githubusercontent.com/89646486/155400527-36941917-aa32-4b60-b162-8eb3c8c05d0b.png" width="500" height="300"></p>
<p><br></p>

## Storage of data at various points in the system (temporary and permanent)


SQLite database management system stores data locally of this application at various points. Android saves your database in the private folder of your app, much like it saves files on the device's internal storage. Because this region is not accessible by default to other apps or the user, your data is safe. 
<p><br></p>

## The flow of control through the system

<p align="center">
<img src="https://user-images.githubusercontent.com/89646486/155397986-2a3dfa33-1751-4295-af0d-f4e583759613.svg" width="900" height="600"></p>

First of all, users should create an account and log in to the app. Then they can start chats with their friends. These chats will continue via Bluetooth. Bluetooth can be on or off at any time. All the previous two-way chats and group chats are visible under the CHATS. Users can find friends who are available at that time. Also, they can create groups and each group has at least one Administrator. The Administrator of the group can send invitations to join the group or if the users know group details, they can send requests to get joined with the required group.

Another feature of this app is users can add a profile picture and change the user name according to their preferences. All the Available devices and Paired devices can be seen under DEVICES. Users can log out from the account at any time.


