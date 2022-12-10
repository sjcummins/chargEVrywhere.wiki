# UI/UX:

[FlowChart Link](https://www.figma.com/file/oVFuzwUVKZo2MmqbBeb5pS/Untitled?node-id=0%3A1&t=K0zdWWU1p1BdZbGw-1)
<img width="1053" alt="Screen Shot 2022-12-09 at 3 29 52 PM" src="https://user-images.githubusercontent.com/55904422/206791505-012f6deb-da97-42a2-996d-729d9e5046bd.png">



Our initial UI/UX was designed in Figma, but since we have conducted user testing to target weak and confusing points in our front end design. See our previous design here:
[Figma Link](https://www.figma.com/file/qciwUohrhiFbRevX9wM8M7/Updated-Front-End?node-id=0%3A1)
[Figma Screenshot](https://drive.google.com/file/d/1TuR8VdN7Ho30jI34RKxp_fxNuPlaJ--4/view?usp=sharing)


Our mock usability tests have allowed us to create a unified interface that allows users to easily access the driver and host interface at the touch of a button that easily toggles the two views. Additionally, we have created less options in the bottom navigation bar to reduce confusion for our users. In particular, we added our Smart-Routing feature to be easily accessible on the main driver screen without the need to navigate through menus. We have found this interface to be more logical and streamlined for a fast and easy user experience. We have included input validation in signing in, signing up, and to create chargers, as well as integration of the google maps api for address validation.

To help users know if they are signed in or not, our app will display their profile picture in the upper right hand corner of the screen to indicate their status. One account can be used for both a host and driver, so there is no need to switch back and forth between accounts.

# Driver Pages


Driver Home Page [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/MainView.swift)
* Google maps view centered on your current location
* Chargers that are close enough to you will show up
<img src="https://user-images.githubusercontent.com/55904422/206539799-fc84048d-c2b5-4741-825c-9f056fde15d3.png" width="400">




Filtering Chargers [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/FilterView.swift)
* Charger filtering options are provided: cost, charger type, and rating
<img src="https://user-images.githubusercontent.com/55904422/206539221-945386ca-452a-4739-a01c-2a9c0ed63e96.png" width="400">


Displaying Filtered Results [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/MainView.swift)
* The google map will then only show chargers that match the selected filters 
<img src="https://user-images.githubusercontent.com/55904422/206539271-e25d8cb5-f216-497a-8dc4-ca60f9ebb5a0.png" width="400">

Nearest Charger Button [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/MainView.swift)
* Google maps view will position it self on the nearest charger
* An icon of the charger pops up on the map
<img src="https://user-images.githubusercontent.com/55904422/206537667-9f962aaa-5480-45e7-b630-9a9dc6f7afc0.png" width="400">


Searching Location for Chargers [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/GoogleMaps/GoogleMapsViewCustomized.swift)
* Type an address in the search bar to move the google maps view there
<img src="https://user-images.githubusercontent.com/55904422/206539420-aa7d12ac-51e4-4150-9c0b-82bc2792bf5d.png" width="400">

Displaying Requested Location [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/MainView.swift)
* Google map displayed with chargers for requested location
<img src="https://user-images.githubusercontent.com/55904422/206539483-24750ecc-6629-4318-be4f-cd359680f854.png" width="400">




Current Location View [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/GoogleMaps/GoogleMapsView.swift)
* Google maps view returns to a view of your current location
<img src="https://user-images.githubusercontent.com/55904422/206539799-fc84048d-c2b5-4741-825c-9f056fde15d3.png" width="400">


Selecting Smart Route [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/DriverViewSmartRoute.swift)
* Select the address in order to find a charger with the smart routing algorithm 
* An algorithm takes in the factors which are important to the driver when looking for a charger
* Routes to the chargers will be provided
<img src="https://user-images.githubusercontent.com/55904422/206539536-ae0d3739-6697-445e-a178-87fdae5b210b.png" width="400">


Smart Routing Factors [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/DriverViewSmartRoute.swift)
* Choose which factors to incorperate in the smart routing algorithm 
<img src="https://user-images.githubusercontent.com/55904422/206539688-b1954ee7-e09f-4c61-9ae2-8bb6f4eb7b80.png" width="400">


Displaying Smart Algorithm Results [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/GoogleMaps/SmartRouteUIView.swift)
* The route from your current location to the matched charger is shown on the map
* Multiple charger results from the smart algorithm are shown
* Cliking on one of the charger results makes the route to the charger appear on the map
<img src="https://user-images.githubusercontent.com/55904422/206539855-883aad7f-4035-4833-bb06-47ab3e7d23cc.png" width="400">




Viewing Charger Profile [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/DriverHostPhotosView.swift)
* Clicking on the charger icon displays info on user owning the charger
* Average rating and reviews are shown
<img src="https://user-images.githubusercontent.com/55904422/206538113-4e514a0a-eeee-41d6-9aa9-9322740c4294.png" width="400">



Viewing Charger Pictures [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/DriverHostPhotosView.swift)
* Photos of the charger are displayed
<img src="https://user-images.githubusercontent.com/55904422/206538199-d6e0cead-9ae6-4e5e-a8c0-32432b64f5e1.png" width="400">



Initiating Charge [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/DriverRequestChargingView.swift)
* Start Charge is initiated 
* A charging request is sent to the host
<img src="https://user-images.githubusercontent.com/55904422/206538271-15abab2c-6c8d-4d9d-b2b6-22e8f62a31a1.png" width="400">
 


Accpeted By Host [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/DriverRequestChargingView.swift)
* Charging request is accpeted 
* Driver is now able to continue the process of charging
<img src="https://user-images.githubusercontent.com/55904422/206538375-68fd64a8-9f1a-4a54-9d98-ed02715d3c40.png" width="400">



Starting Charge at Charger [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/DriverBeginChargingView.swift)
* Actual charging has begun at charger
* The current duration and cost accumilated by the driver are displayed
* A button to end the charging session is available
<img src="https://user-images.githubusercontent.com/55904422/206538453-e505380b-2c4b-4622-9b86-e7cc676ea517.png" width="400">


Finishing Charging Session [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/DriverPaymentChargingView.swift)
* Payment screen is shown (not in our MVP)
<img src="https://user-images.githubusercontent.com/55904422/206538522-ca3cea6e-e5d0-4d05-bfcd-67c3104859da.png" width="400">


Leaving a Review [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/DriverReviewChargingView.swift)
* Driver has option to leave a review and rating on the charger 
<img src="https://user-images.githubusercontent.com/55904422/206538650-56bd71b8-2aed-42ca-a34b-f9647a04f03d.png" width="400">
<img src="https://user-images.githubusercontent.com/55904422/206538711-0b7e3df5-bc3d-4c68-8043-0efd65065d56.png" width="400">



User Tab [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/UserView.swift)
* User tab on bottom tab bar is clicked
* The options of logging in or signing up are provided
<img src="https://user-images.githubusercontent.com/55904422/206539950-9ba2b3d4-f38c-4487-8928-259326acbd11.png" width="400">


Logging In [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/SignInView.swift)
* Log in with your username and password
* Wrong username and password are not accepted 
<img src="https://user-images.githubusercontent.com/55904422/206540015-a20a9585-4c7f-4f01-b8d6-b7437ad80e60.png" width="400">
<img src="https://user-images.githubusercontent.com/55904422/206540074-1435e178-e964-4a65-a040-df67043c1e9e.png" width="400">


Siging Up [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Driver/CreateUserDriverView.swift)
* Sign up and make a profile by filling in the prompts
<img src="https://user-images.githubusercontent.com/55904422/206540164-adb79683-c7b8-4a31-84b4-f6b4a9199bc0.png" width="400">





# Host Pages

Main Host View [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Host/HostMainView.swift)
* Current charging requests for host's chargers are displayed
* Able to click accept or decline on a request
<img src="https://user-images.githubusercontent.com/55904422/206540285-784c4275-c6bd-45fa-8159-6887a71176b1.png" width="400">


Profile Review [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Host/HostViewOfDriverView.swift)
* Review profile on the driver requesting to charge
* See the reviews and ratings other hosts gave the driver
* 
<img src="https://user-images.githubusercontent.com/55904422/206540341-429f7177-97c1-4697-b852-18f083557a66.png" width="400">


Accpeting Charge Request [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Host/HostViewOfDriverView.swift)
* Accept a request for driver to charge at your charger
* The driver will now be able to begin process of charging
* A notification pops up saying the driver is on the way to the charger
<img src="https://user-images.githubusercontent.com/55904422/206540396-81fd7c56-2104-44b0-8ffe-7371aec01a53.png" width="400">


Activity Button on Bottom Bar [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Host/HostActivityView.swift)
* Shows the recent activity on the host's charger from other users
<img src="https://user-images.githubusercontent.com/55904422/206540450-e83f66b6-16ab-4eb7-bb1e-2e9bbf8b7018.png" width="400">


User Button on Bottom Bar [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Host/HostUserView.swift)
* Shows options to sign in, sign up, or add charger
<img src="https://user-images.githubusercontent.com/55904422/206540494-75c43e6c-e1c9-462b-b347-450a92cd0c23.png" width="400">


Add Charger [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Host/CreateChargerView.swift)
* Fill in required prompts in order to add charger to your profile
* Able to find address in search bar, then prompts will fill in themselves
<img src="https://user-images.githubusercontent.com/55904422/206540551-ca03c2bc-c2ba-446f-9eea-44b6aad5a9d2.png" width="400">

Add Photos [Github Link](https://github.com/akkwang/chargEVrywhere/blob/main/ProjectTrial2/swiftUIChatter/swiftUIChatter/Host/CreateChargerView.swift)
* Add photos to your charge by using camera or your photo gallery
<img src="https://user-images.githubusercontent.com/55904422/206576080-143795a6-a18f-4ecf-9fc6-e7ba253f5cd6.png" width="400">