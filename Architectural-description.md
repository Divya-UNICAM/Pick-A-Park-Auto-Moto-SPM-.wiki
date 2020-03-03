
![Architectural description pick a park](https://user-images.githubusercontent.com/26809572/75791601-b56aa780-5d64-11ea-9cb8-16fbd1f5053d.jpg)

The system is constituted by 4 main components: the Web Interface, the clients, the physical parking places and the Database.
Each of these components can be considered as a macro component containing other sub-components. For instance the Web Interface contains all the main pages that are used to interact with clients.
Indeed we have that the user communicates with the Request page through this interface and the request page communicates as well with the Database. The Database is a centralized entity composed by all the schemes used to model the components and interactions.
The API is a connector both between the physical parking place and the Web Interface and between the Clients and the Web Interface.
The drivers obtain the map route through the system's API and the dashboard page of the Web Interface receives data from real sensors through the API.
All users can use the Web Interface to login or to register. Note that the login page has a dependency with the dashboard page because the only meaning of the login page is a "gate" to the dashboard page.
There are also interactions between sub-components, for instance between the payment page and the request page, they use the payment API of Paypal to solve the payment procedure.

