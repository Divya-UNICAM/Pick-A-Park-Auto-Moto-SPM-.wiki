### How is the system composed?
The main point of the system is its web interface.
this has been implemented using a lightweight JS framework called ExpressJS.
Each main functionality that can be consumed by both users and drivers has its redirecting page, so there is a page which has the functionality to welcome the users, another that compile and send the request, another enbling services, one for letting users register and the last one for enabling administrators to manage and monitor the system or their specific domain.
To store requests and all data regarding municipalities and parking places, the NoSQL Document oriented database MongoDB has been used.
To highlight the distributed nature of the system and its components, MongoDB on the cloud has been used.
The main reason behind choosing a document oriented NoSQL database is because an new and innovative system is evolving continuously, thus having a fixed SQL schema can be a really huge drawback despite its simplicity.
With document oriented models we are able to change schemes whenever we feel to add new fields or change the type of a field to a structured one.

### How are the users managed?
In the system there are different types of users, depending on what they will do. Thus we implemented a privileges system. Privilegs are represented by a number, the higher is the number, the more operations the user can do inside the system. To give an example, drivers have the lowest privilegs in the system because the only operation they can perform is to request a parking place. Police officers follow them, they can act as drivers but in addition they have the capability to receive tasks, notifications about violations occurred from the municipality where they operate. after them come the municipality administrators: they are the one that manage the municipality and its parking places and officers from the dashboard, they can add new parking places or check if there are free officers but only from the municipality. The users that can check these things from all the municipalities are the parking company admins, they lay in the highest privileges level.

### How is a parking place booked?
There is a specific web interface for booking a parking place that is accessible from the home page of the system. Some information are requested to be provided by filling a form. Drivers need to provide their starting location as well as their destination, the time they will be parked, the date at which they are going to reach the destination and their license plate. Reasons why this is needed will be discussed in [this section](#aaaaa).
After they submit these informations, they are required to pay for the parking place, in order for the booking to complete. Different payments method are available through the PayPal API and the PayPal Smart Buttons.
After the payment is complete, drivers will be automatically redirected to the map route page, displaying the road path joining their starting location to the chosen parking place.
The parking place is chose according to the distance between the target location and available parking places in that area.

### How police officers solve violations?
Given that parking places are open to the public, it may happen that someone will unhautorhizedly park in some area or that someone who booked for a certain amount of time will not respect the time bound and keep the vehicle for more than requested.
For these reasons the system is able to automatically receive unwanted behaviours happening from the side of drivers thanks to sensors placed in each parking place and then spontaneously warn police officers working in the muncipality to go there and solve these types of violations.
Police officers are in charge of the removal of the car and after that they will warn the municipality about the completion of the task, or job, through services available in the system's API.

### How the sensors are:
One of the main words describing the system is innovation. For this reason we tought for the sensor to use techniques coming from the Machine Learning field, particularly under the Image recognition and processing categories.
These techniques help in providing safety in an intelligent way. by using Image recognition and processing from Machine Learning, parking violations can be resolved very easily and can be identified as soon as they occur, providing also a reliable system for the user.
Nonetheless a reliable answer to infranctions is also provided by police officers integrated with the application.

### How these techniques are used?
The image recognition techinque is used in the recognition of the license plate of the car parking in a particular parking place.
An overhead for this setting is that the sensor needs either a powerful controller in order to recognize and compute the recognized image or a cloud service can be implemented in such a way that it takes charge of the computation and provide then the result to the controller.
either technique can be implemented in the scenario of smart parking, but for the project we are only taking into account the first option.

### How are the sensors placed?
In this project we assume a parking place as a rectangular-shaped concrete area situated on the side of the road. Thus at most 4 sensors could be placed in the 4 different sides of the parking place.
These sensors will act as a single distributed component.
If we want to model the system with an hierarchy we could think of the municipality being the centralized entity, that manages distributed set of sensors that behaves as a single component and each group of sensor is constituted by at most 4 components.

### What are the pros and cons of this sensor placement?
if a sensor is misplaced too near the road, it could start reading license plates from all vehicles transiting in that particular road.
Defining the sensors as centralized sub-entities can solve this situation by using a quorum inside the sub-system.
Any license plate that is collected is then compared among all the sensors that are located in the parking place. if the majority of them read the same license plate, then it will send the license plate to start the computation or start it itself depending on which scenario has been selected; instead if that particular license plate has been read by just one sensor, it will be treated as an erroneous collection of data, so the license plate will not be computed