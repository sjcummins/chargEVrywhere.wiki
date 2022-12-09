# Story Map

<img width="1021" alt="Screen Shot 2022-10-02 at 12 07 48 PM" src="https://user-images.githubusercontent.com/59976338/193464264-95671a5e-8102-4622-8164-e8efb4e10f81.png">
<img width="1025" alt="Screen Shot 2022-10-02 at 12 08 02 PM" src="https://user-images.githubusercontent.com/59976338/193464272-f493b9af-3e6f-41cf-83f0-ea328f3cc794.png">


# Engine Architecture
<img width="1003" alt="Screen Shot 2022-10-02 at 12 06 41 PM" src="https://user-images.githubusercontent.com/59976338/193464143-e3050601-e10f-4f5b-a17f-902a79a527ad.png">

### Main Handler
Our backend server is written in Python using the Django framework. The server is responsible for handling storage/updates of data between our front end to our database as well as running our smart routing algorithm and calling any Third Party APIs. The server will be deployed to AWS. 

### Host Front End
The host front end will be written is Swift. Hosts will be able to control settings related to their charging station as well as view drivers' accounts and ratings. The host front end will be connected to the main handler via API calls defined [here](https://github.com/akkwang/chargEVrywhere/wiki/APIs-and-Controller#get-route).

### Driver Front End
The driver front end will be written is Swift. They will be able to view a map with open charging stations and navigate to learn more about the hosts and their ratings. Drivers will be able to filter based on their preferences and leaving ratings for their hosts. The driver front end will be connected to the main handler via API calls defined [here](https://github.com/akkwang/chargEVrywhere/wiki/APIs-and-Controller#get-route).

### Dual User Experience Integration
As an EV owner, it is very natural to own an EV Charger where you might charge at home. Our app allows users to have one app and one account to easily manage their chargers and charging of their vehicle. Our interface allows quick switching between the host and driver interface to be able to charge everywhere. This is done by implementing two buttons at the top of the home page, which allows the user to switch between the driver and host views. Each driver has a driver id, and each host has a corresponding host id. This allows us to distinguish between the driver and host.

### Main Database
The main database will be contained within a Postgres DB on a EC2 on AWS. There will be 4 main tables: Users, Vehicles, Chargers, Reviews. We will operate on the DB within functions on our main handler. See further detailed API calls [here](https://github.com/akkwang/chargEVrywhere/wiki/APIs-and-Controller#get-route).

### Smart Routing
A core function of our app will combine the use of our host/charger data to smartly route our drivers to convenient charging locations based on their personal needs. Map will allow filtering based on host reviews, proximity to current location or proximity to a specified location, price, and speed of the charger. Using the data contained in our database in combination with our smart routing algorthm, we will enable users to route to their destination using their desired navigation app.

### Review Based Charging
A concern of our client base revolved around the security of their car or home when allowing charging to occur. To address this concern, our app will integrate a review system which allows hosts and drivers to leave reviews for each other. At the end of each session, each individual will be prompted to leave a rating out of 5 stars and an optional written review for the other party. This feature is accomplished by having both a driver id and a host id. Our database has a reviews table that contains the column 'receiving_review_type' which takes the value or either 'DRIVER' or 'HOST'. This allows us to fetch the appropriate reviews for a given driver or host without having to make an additional table

<img width="823" alt="Screen Shot 2022-10-02 at 1 46 50 PM" src="https://user-images.githubusercontent.com/59976338/193468416-c69ca920-65fc-4617-91c6-4477351049ab.png">


### Third Party APIs
There are various [Third Party API libraries](https://github.com/akkwang/chargEVrywhere/wiki/Getting-Started#third-party-dependencies) that will be called from the main handler or opened from the driver front end to open route in preferred routing app.


