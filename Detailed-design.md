### How is the system composed?
The main point of the system is its web interface.
this has been implemented using a lightweight JS framework called ExpressJS.
Each main functionality that can be consumed by both users and drivers has its redirecting page, so there is a page which has the functionality to welcome the users, another that compile and send the request, another enbling services, one for letting users register and the last one for enabling administrators to manage and monitor the system or their specific domain.

### How are the users managed?
In the system there are different types of users, depending on what they will do. Thus we implemented 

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