Our python backend features an array of GET and POST requests that allow the frontend to interact with the database. It consists of the following API calls:


# GET

## 1. getUser
This function requires a user_id and returns information about the user affiliated with that user_id. Every user_id is unique to a user of the app.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L11-L36)

This function requires input of the form:
```
https://18.225.8.255/getUser/?user_id=1
```
**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | User ID |
| ```first_name``` | JSON | string | First name |
| ```last_name``` | JSON | string | Last name |
| ```year_of_birth``` | JSON | int | year of birth |
| ```month_of_birth``` | JSON | int | month of birth |
| ```day_of_birth``` | JSON | int | date of birth |
| ```username``` | JSON | string | username |
| ```password``` | JSON | string | password |
| ```charging_since``` | JSON | string | Sign up date |
| ```description``` | JSON | string | user self-description |

**Example**

```
{
	"user_id": 1,
	"first_name": "Branden",
	"last_name": "Mayday",
	"year_of_birth": 2000,
	"month_of_birth": 10,
	"day_of_birth": 28,
	"username": "bmayday",
	"password": "password1234",
	"charging_since": 2022,
	"description": "I am Branden Mayday. I drive a car."
}
```
## 2. getUser2
This function requires a user_id and returns information about the user affiliated with that user_id. Every user_id is unique to a user of the app. This function differs from getUser as it returns the image the user uploads as their profile picture.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L38-L64)

This function requires input of the form:
```
https://18.225.8.255/getUser/?user_id=1
```
**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | User ID |
| ```first_name``` | JSON | string | First name |
| ```last_name``` | JSON | string | Last name |
| ```year_of_birth``` | JSON | int | year of birth |
| ```month_of_birth``` | JSON | int | month of birth |
| ```day_of_birth``` | JSON | int | date of birth |
| ```username``` | JSON | string | username |
| ```password``` | JSON | string | password |
| ```charging_since``` | JSON | string | Sign up date |
| ```description``` | JSON | string | user self-description |
| ```img_url``` | JSON | string | user profile picture |

**Example**

```
{
	"user_id": 1,
	"first_name": "Branden",
	"last_name": "Mayday",
	"year_of_birth": 2000,
	"month_of_birth": 10,
	"day_of_birth": 28,
	"username": "bmayday",
	"password": "password1234",
	"charging_since": 2022,
	"description": "I am Branden Mayday. I drive a car.",
        "img_url": "https://sampleurl"
}
```

## 3. getLogin
This function requires a username and password and returns the user_id affiliated with those login credentials. Every username is unique to a user of the app, so the request guarantees to return no more than one user_id.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L66-L83)

This function requires input of the form:
```
https://18.225.8.255/getLogin/?username=bmayday&password=password1234

```

**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | User ID |

**Example**

```
{
	"user_id": 1
}
```

## 4. getChargerInfo
This function requires a user_id and returns information about the charger affiliated with that user_id. The returned cid is unique to every charger.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L85-L114)

This function requires input of the form:
```
https://18.225.8.255/getChargerInfo/?user_id=2

```

**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```cid``` | JSON | int | Charger ID |
| ```user_id``` | JSON | int | User ID |
| ```available``` | JSON | string | Bool if charger is available |
| ```start_time_availability``` | JSON | string | Charge start time availability |
| ```end_time_availability``` | JSON | string | Charge end time availability |
| ```charger_type``` | JSON | string | Type of Charger |
| ```price``` | JSON | string | Price of Charger |
| ```street_address``` | JSON | string | Address of Charger |
| ```city_address``` | JSON | string | City of Charger |
| ```state_address``` | JSON | string | State of Charger |
| ```zipcode_address``` | JSON | string | Zipcode of Charger |
| ```latitude``` | JSON | string | Latitude of Charger |
| ```Longitude``` | JSON | string | Longitude of Charger |


**Example**

```
{
	"cid": 1,
	"user_id": 2,
	"available": "TRUE",
	"start_time_availability": "04:05:06",
	"end_time_availability": "04:05:06",
	"charger_type": "240 V",
	"price": "0.55",
	"street_address": "2505 Hayward Ave",
	"city_address": "Ann Arbor",
	"state_address": "MI",
	"zipcode_address": "48109",
	"latitude": "42.2941502555369",
	"longitude": "-83.70977088280107"
}
```

## 5. getChargerWindow
This function requires a cid and returns information about the charger affiliated with that cid. The returned cid is unique to every charger.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L116-L145)

This function requires input of the form:

```
https://18.225.8.255/getChargerWindow/?cid=1

```

**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```cid``` | JSON | int | Charger ID |
| ```user_id``` | JSON | int | User ID |
| ```available``` | JSON | string | Bool if charger is available |
| ```start_time_availability``` | JSON | string | Charge start time availability |
| ```end_time_availability``` | JSON | string | Charge end time availability |
| ```charger_type``` | JSON | string | Type of Charger |
| ```price``` | JSON | string | Price of Charger |
| ```street_address``` | JSON | string | Address of Charger |
| ```city_address``` | JSON | string | City of Charger |
| ```state_address``` | JSON | string | State of Charger |
| ```zipcode_address``` | JSON | string | Zipcode of Charger |
| ```latitude``` | JSON | string | Latitude of Charger |
| ```Longitude``` | JSON | string | Longitude of Charger |


**Example**

```
{
	"cid": 1,
	"user_id": 2,
	"available": "TRUE",
	"start_time_availability": "04:05:06",
	"end_time_availability": "04:05:06",
	"charger_type": "240 V",
	"price": "0.55",
	"street_address": "2505 Hayward Ave",
	"city_address": "Ann Arbor",
	"state_address": "MI",
	"zipcode_address": "48109",
	"latitude": "42.2941502555369",
	"longitude": "-83.70977088280107"
}
```

## 6. getLocalChargers
This function requires latitude and longitude information. Furthermore the user must provide a radius in units miles. This function will provide the affiliated cids of any chargers within the radius of the lat/long coordinates. The returned cids are unique to every charger.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L147-L171)

This function requires input of the form:
```
https://18.225.8.255/getLocalChargers/?latitude=42&longitude=-83&radius=10
```

**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```cid``` | JSON | int | Charger ID |

**Example**

```
{
  "cid": [
	  1,
	  2
	   ]
}
```

## 7. getReview
This function requires the review_id of a review currently in the database. This function will provide the affiliated review information corresponding to the provided review_id.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L192-L215)

This function requires input of the form:
```
https://18.225.8.255/getReview/?review_id=1
```

**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```review_id``` | JSON | int | Review ID |
| ```review_date``` | JSON | string | Date of Review |
| ```stars``` | JSON | string | # of stars out of 5 |
| ```subject``` | JSON | string | contents of review |
| ```message``` | JSON | string | message |
| ```receiving_review_type``` | JSON | string | States if driver or host is receiving review |
| ```host_id``` | JSON | int | Host ID |
| ```driver_id``` | JSON | int | Driver ID |

**Example**

```
{
	"review_id": 1,
	"review_date": "11-14-2022",
	"stars": "4",
	"subject": "Seems like a great charger.",
	"message": "wowow great charger!!!",
	"receiving_review_type": "HOST",
	"host_id": 2,
	"driver_id": 1
}
```

## 8. getAverageReview
This function requires the user_id and a specification if you are pulling their reviews as a driver or host. This function will return the average star rating left for that user as either a driver or host.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L217-L240)

This function requires input of the form:
```
https://18.225.8.255/getAverageReview/?receiving_review_type=HOST&user_id=2
```
**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```avg_rating``` | JSON | string | Average Star Rating |

**Example**

```
{
	"avg_rating": "4.0000000000000000"
}
```

## 9. getDriverReview
This function requires the driver_id of the driver being reviewed. This function will provide a list of review information corresponding to the affiliated driver_id.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L242-L276)

This function requires input of the form:
```
https://18.225.8.255/getDriverReview/?driver_id=1
```

**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```first_name``` | JSON | string | First Name |
| ```last_name``` | JSON | string | Last Name |
| ```review_id``` | JSON | int | Review ID |
| ```review_date``` | JSON | string | Date of Review |
| ```stars``` | JSON | string | # of stars out of 5 |
| ```subject``` | JSON | string | contents of review |
| ```message``` | JSON | string | message |
| ```receiving_review_type``` | JSON | string | States if driver or host is receiving review |
| ```host_id``` | JSON | int | Host ID |
| ```driver_id``` | JSON | int | Driver ID |
| ```img_url``` | JSON | string | image url |

**Example**

```
{
	"reviews": [
		{
			"first_name": "Allison",
			"last_name": "Kwang",
			"review_id": 1,
			"review_date": "15",
			"stars": "5",
			"subject": "sample subject",
			"message": "sample message",
			"receiving_review_type": "DRIVER",
			"host_id": 1,
			"driver_id": 1,
			"img_url": "https:/\\/18.225.8.255/media/541670287054.7138658.jpeg"
		},
		{
			"first_name": "Allison",
			"last_name": "Kwang",
			"review_id": 2,
			"review_date": "15",
			"stars": "4.5",
			"subject": "sample subject2",
			"message": "sample message2",
			"receiving_review_type": "DRIVER",
			"host_id": 1,
			"driver_id": 1,
			"img_url": "https:/\\/18.225.8.255/media/541670287054.7138658.jpeg"
		}
	]
}
```

## 10. getHostReview
This function requires the host_id of the host being reviewed. This function will provide a list of review information corresponding to the affiliated host_id.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L278-L311)

This function requires input of the form:
```
https://18.225.8.255/getHostReview/?host_id=1
```

**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```first_name``` | JSON | string | First Name |
| ```last_name``` | JSON | string | Last Name |
| ```review_id``` | JSON | int | Review ID |
| ```review_date``` | JSON | string | Date of Review |
| ```stars``` | JSON | string | # of stars out of 5 |
| ```subject``` | JSON | string | contents of review |
| ```message``` | JSON | string | message |
| ```receiving_review_type``` | JSON | string | States if driver or host is receiving review |
| ```host_id``` | JSON | int | Host ID |
| ```driver_id``` | JSON | int | Driver ID |
| ```img_url``` | JSON | string | image url |

**Example**

```
{
	"reviews": [
		{
			"first_name": "Tyler",
			"last_name": "Schneider",
			"review_id": 3,
			"review_date": "20",
			"stars": "4.1",
			"subject": "sample subject3",
			"message": "sample message3",
			"receiving_review_type": "HOST",
			"host_id": 1,
			"driver_id": 2,
			"img_url": ""
		}
	]
}
```

## 11. getChargerPhotos
This function requires you pass in a charger id. The function will return every uploaded photo associated with that unique charger id.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L313-L331)

This function requires input of the form:
```
https://18.225.8.255/getChargerPhotos/?cid=1
```

**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```img_url``` | JSON | string | image url |

**Example**

```
{
	"photos": [
		"https:/\\/18.225.8.255/media/541670287054.7138658.jpeg",
		"https:/\\/18.225.8.255/media/541670287054.7138658.jpeg",
		"https:/\\/18.225.8.255/media/541670287054.7138658.jpeg"
	]
}
```

## 12. getVehicle
This function requires you pass in a user id. The function will return the vehicle information associated with a user.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L333-L351)

This function requires input of the form:
```
https://18.225.8.255/getRequest/?host_id=1
```
**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | user id |
| ```lics_number``` | JSON | string | license plate number |
| ```model``` | JSON | string | car model |
| ```color``` | JSON | string | car color |

**Example**

```
{
	"user_id": 1,
        "lics_number": "hdidh2",
        "model": "Toyota Camry",
        "color": "blue"
}
```

## 13. getActivities
This function requires you pass in a user id. The function will return the activity affiliated with that user such as past charging sessions.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/8decfc00c7537f24c38b663153abdc176ced1083/app/views.py#L371-L392)

This function requires input of the form:
```
https://18.225.8.255/getRequest/?user_id=1
```
**Returns:**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```host_id``` | JSON | int | host id |
| ```driver_id``` | JSON | int | driver id |
| ```duration``` | JSON | string | duration of charge |
| ```cost``` | JSON | string | total cost of charge |

**Example**

```
{
	"host_id": 1,
        "driver_id": 2,
        "duration": "00:10",
        "cost": "5.55"
}
```
# POST
## 1. postUser2
When a user signs up on our app, we need to create a new profile for the user. In the previous section we discussed how we accomplish this using the postUser function. However, if user the wishes to add a profile picture when they sign up, we instead require the postUserr2 function. This function works very similarly to our postUser function, but includes an added field for the image url. Our backend function adds all of the user data that is added by our original function, with the additional image_url field, which tells us how to find the user’s profile picture. This function requires input of the form:

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L426)

Endpoint:  ```POST /PostUser2 /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | User ID |
| ```first_name``` | JSON | string | First name |
| ```last_name``` | JSON | string | Last name |
| ```year_of_birth``` | JSON | int | year of birth |
| ```month_of_birth``` | JSON | int | month of birth |
| ```day_of_birth``` | JSON | int | date of birth |
| ```username``` | JSON | string | username |
| ```password``` | JSON | string | password |
| ```charging_since``` | JSON | string | Sign up date |
| ```description``` | JSON | string | user self-description |
| ```img_url``` | JSON | string | user profile picture |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |
| 500 Error | Integrity Error |

**Returns**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | User ID |

**Example**

```
{
	"user_id": 1,
	"first_name": "Branden",
	"last_name": "Mayday",
	"year_of_birth": 2000,
	"month_of_birth": 10,
	"day_of_birth": 28,
	"username": "bmayday",
	"password": "password1234",
	"charging_since": 2022,
	"description": "I am Branden Mayday. I drive a car.",
        "img_url": "https://sampleurl"
}
```

## 2. postCharger
A host can sometimes add a charger to their account. When the user attempts to add a charger, they must specify certain details, such as the location, price, type and availability pertaining to that specific charger. When the user requests to add charger data, our function formats it in the required input format, and then sends this information to the backend, where it is then added to the chargers table. Our backend assigns this charger a unique charger id(cid). This function requires input of the form:


[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L465)

Endpoint:  ```POST /PostCharger /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | User ID |
| ```available``` | JSON | int | Charger Availability |
| ```start_time_availability``` | JSON | string | First available time for charger use |
| ```end_time_availability``` | JSON | int | Next time charger becomes used |
| ```charger_type``` | JSON | int | Charger Type. Should be one of ```120V```, ```240V``` |
| ```price``` | JSON | string | Charger price |
| ```street_address``` | JSON | int | Charger street address |
| ```city_address``` | JSON | int | Charger city |
| ```state_address``` | JSON | string | Charge state |
| ```zipcode_address``` | JSON | int | Charger zipcode |
| ```latitude``` | JSON | int | Charger latitude |
| ```longitude``` | JSON | string | Charger longitude |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |

**Returns**
| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```cid``` | JSON | int | Charger ID |

**Example**

```
{
	"user_id": 2,
	"available": "TRUE", 
	"start_time_availability": "04:05:06", 
	"end_time_availability": "05:05:06", 
	"charger_type" : "240 V",
	"price": 0.55, 
	"street_address" : 21,
	"city_address": "Ann Arbor", 
	"state_address": "MI", 
	"zipcode_address": 48104,
	"latitude": 42.2, 
	"longitude" : -83.4
}
```

## 3. postChargesAt
This function is primarily used when a host accepts a driver’s request to user their charger. The driver is then expected to begin driving to the host location, to begin charging. From this driver’s distance to the charger, we can back out the approximate charge start time. We then record this information using this function by passing the appropriately formatted input to our backend. This data is then posted to our charges_at table, where we can store this information. This is necessary so that we can determine when a charger is unavailablet. This function requires input of the form:

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L496)

Endpoint:  ```POST /PostChargesAt /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | User ID |
| ```cid``` | JSON | int | Charger ID |
| ```start time``` | JSON | string | Charge start time |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |
| 500 Error | Integrity Error |

**Returns**
```
{}
```

**Example**

```
{
	"user_id": 1,
	"cid" : 2,
	"start_time": "04:05:06"
}
```

## 4. postReview
Once a charging event has taken place, our drivers can leave a review of our host. Likewise, our hosts can leave a review of the driver. Once a user fill our the required review data, and submits it, the frontend formats in the appropriate format, and then sends it over to our backend. This is then posted to our reviews table as a review. This function requires input of the form:


[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L513)

Endpoint:  ```POST /PostReview /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```review_date``` | JSON | int | Review date |
| ```stars``` | JSON | int | user rating |
| ```subject``` | JSON | int | Review subject |
| ```message``` | JSON | int | Review message |
| ```receiving_review_type``` | JSON | int | Either ```DRIVER``` or ```HOST``` to indicate who is leaving the review |
| ```host_id``` | JSON | int | Host ID |
| ```driver_id``` | JSON | int | Driver ID |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |
| 500 Error | Integrity Error |

**Returns**
```
{}
```

**Example**

```
{  
	"review_date": 15,
	"stars" : 4,
	"subject": "sample",
	"message" : "sample message",
	"receiving_review_type": "DRIVER",
	"host_id": 2,
	"driver_id": 1
}
```

## 5. postChargerPhoto
A host is allowed to add photos of their charger. Once the user uploads an image of their charger, this information is formatted in the appropriate input format and sent to the backend. We supply a charger id, user id, and charger photo. After passing the image to the backend, we first store the image locally on our backend server, and then generate a local url that contains the route to that image. We then store this information about the charger id, user id, and image url in the photos table. The url allows to to know which photo corresponds to which user/charger. This function requires input of the form:

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L538)

Endpoint:  ```POST /PostChargerPhoto /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```cid``` | JSON | int | Charger ID |
| ```user_id``` | JSON | int | User ID |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |

**Returns**
```
{}
```

**Example**

```
{  
	"cid": 1,
	"user_id" : 1
}
```

## 6. postDrive
This function is passed to the backend when we want to link a driver id to their corresponding license number. To do this we call the postDrive function, and pass in the license number and driver id. Our backend then appends this to our drives table for future use.

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L562)

Endpoint:  ```POST /PostDrive /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```driver_id``` | JSON | int | Driver ID |
| ```lics_number``` | JSON | int | license number |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |
| 500 Error | Integrity Error |

**Returns**
```
{}
```

**Example**

```
{
	"driver_id": 7,
	"lics_number": "ABC123"
}
```

## 7. postVehicle 
Our drivers each need to have one(or more) cars. When a user specifies the vehicle that they use, the vehicle information is formatted into the appropriate input format, and then fed into he backend through this post function. This adds a new vehicle into our table which can be referenced later. This function requires input of the form:

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L581)

Endpoint:  ```POST /PostVehicle /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | User ID |
| ```lics_number``` | JSON | int | license number |
| ```model``` | JSON | int | Vehicle model |
| ```color``` | JSON | int | Vehicle color |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |
| 500 Error | Integrity Error |

**Returns**
```
{}
```

**Example**

```
{
	"user_id": 1,
	"lics_number": "Tafwlihhfowf",
	"model": "Toyota",
	"color": "blue"
}
```

## 8. postRequest
When a driver in need of a charge finds a desirable host, the driver can send a request to that host. Since we need to display the host’s request somewhere on the host’s front end, we need to store this data. After a driver makes a request, we form the appropriate input format for the request data and pass it to the function in our back end. The back end then processes this bby adding a request to the request table. This function requires input of the form:


[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L602)

Endpoint:  ```POST /PostRequest /```

**Request parameters:**


| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```user_id``` | JSON | int | User ID |
| ```charger_id``` | JSON | int | Charger ID |
| ```host_id``` | JSON | int | Host ID |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |
| 500 Error | Integrity Error |

**Returns**
```
{}
```

**Example**

```
{	
	"user_id": 1,
	"charger_id": 1,
	"host_id": 2
}
```

## 9. postChargerUpdate
When a host approves a driver’s request, the corresponding request is no longer needed in our backend. When the host approves their desired request, this function is called in our backend. We first remove the request from the requests table, so that it is no longer displayed on the host side front end, as a pending request, and then we update the chargers table to set this charger as unavailable. This function requires input of the form:

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L621)

Endpoint:  ```POST /postChargerUpdate /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```charger_id``` | JSON | int | Charger ID |
| ```host_id``` | JSON | int | Host ID |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |
| 500 Error | Integrity Error |

**Returns**
```
{}
```

**Example**

```
{
“charger_id”: 2,
“host_id”: 2
}
```

## 10. PostChargerAvailability
This function is needed after a driver has finished charging. This function is used to reset the availability of the charger. Since the charger is no longer in use, we need to reset it to be available, so that a new user can now request to use it. This function requires input of the form:

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L640)

Endpoint:  ```POST /PostChargerAvailability /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```charger_id``` | JSON | int | Charger ID |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |

**Returns**
```
{}
```

**Example**

```
{
	"charger_id": 5
}
```

## 11. PostActivity
This function is needed to store the charging sessions that have previously occurred. 

[link to source code](https://github.com/akkwang/chargEVrywhere/blob/fbc4e3f4ff732d69fa19bed956514fa527a71d52/app/views.py#L653)

Endpoint:  ```POST /PostChargerActivity /```

**Request parameters:**

| Key  | Location | Type | Description|
| --- | --- | --- | --- |
| ```charger_id``` | JSON | int | Charger ID |
| ```driver_id``` | JSON | int | Driver ID |
| ```duration``` | JSON | int | duration |
| ```cost``` | JSON | double | cost |

**Response Codes**
| Code  | Description|
| --- | --- |
| 200 OK | Success |

**Returns**
```
{}
```

**Example**

```
{
  “charger_id”: 2,
  “driver_id”: 2,
  "duration": 12,
  "cost": 0.55 
}
```