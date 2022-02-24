## High-level system organization

Introducing an architecture for this application will increase the app’s robustness and makes the app easier to test. The app architecture defines the boundaries between parts of the app and the responsibilities each part should carry out. So, each application should have at least two layers. They are the UI layer and data layer. Additionally, the domain layer is added to the application to simplify and reuse the interactions between the UI layer and the data layer.

<p align="center">
<img src="https://user-images.githubusercontent.com/99035146/155584595-16968d84-3d48-453c-8735-7d196cac75ad.png" width="600" height="300"></p>


>### UI/Presentation Layer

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

## Flow of control through the system
<p align="center">
<img src="https://user-images.githubusercontent.com/99035146/155556016-16f6fb41-1a72-4d4d-9fc4-8fcb0a4ab2e6.svg" width="900" height="600"></p>

1. Welcome SkyChat
      - Users who already registered with the app can sign in with their email and password.    
2. Create a new account 
     - Users who don’t have an account can create a one using their email and a password.  
3. Chats and Menu bar 
     - All the previous two-way conversations are visible under the CHAT section. 
     - By pressing the Bluetooth icon on the menu bar users can switch on/off Bluetooth on his/her device at any time.  
     - “Create new group”, “Settings” and “Exit” options are visible under more option. 
4. Create a new group 
     - A user can create a new group by setting a group name and a group icon. 
     - The user who created the group will become an administrator of that group.
5. Change user settings  
     - Under this section users can change their profile details.
6. Group Chats 
     - All the group chats are listed in here. 
     - User can select a group chat and start chatting.
7. Devices
     - All the paired and available devices are shown in here.  
     - Two options are available for a user to scan available devices and make him/her discoverable to others.
8. Single-chat screen 
     - UI for a single chat. Using the bottom section users can type their message and send.
9. Request to join a group 
     - All the groups which a particular paired user member of are visible under this section.
     - Using “Request” option users can request to join that group.
10. Group-chat screen
     - UI for a group chat. Also, Similar to the single-chat UI.  
     - “Send invitations”, “Scan users” and “Exit” options are listed under more option tab.
11. Send Invitations 
     - Only accessible to group administrations. 
     - A group admin can send invitations to his/her paired devices to join that particular group.  
12. Scan users
     - Among the group members, Who are in the range and who are out of the range are listed on this windows.

<p><br></p>

## Flow of data through the system & Storage
<p align="center">
<img src="https://user-images.githubusercontent.com/99035146/155561092-785ae042-1255-48c0-a86e-98bade5d7858.png" width="700" height="300"></p>

When considering a single user, at the account creation stage user's data will store in the local database. And then he/she can have two-way chats and group chats.
When two users start chatting, the chat history will store in the database locally on each user's side.
When group chats come into the picture, the chat history of that group chat will store in each group member's local database.
On the other hand, when a user opens a previous chat the system will get that chat history from the database and show it in the UI.
That's how the data flow happens through the application.


