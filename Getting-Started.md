# Front End
1. Clone the GitHub repo https://github.com/sjcummins/chargEVrywhere.git
2. In terminal go to the folder ProjectTrial2 and then the folder SwiftUIChatter
3. Run the command ```pod install``` to download necessary packages for Google Maps and Google Places and AlamoFire
4. Select SwiftUIChatter in the side bar, in the middle pane select 'Info' and add "Privacy - Location When In Usage Description"
5. Click the run button (also in the upper left) to build and run the project on the device you selected 
6. Configure and install necessary certificates to run the app on the simulator or physical device

# Back End
You can follow the following steps to get the back end set up on your machine.

1. Clone the github repo to the machine that you wish to run the server on.
2. Open up a new bash terminal with chargEVrywhere as the current directory (```cd ~/chargEVrywhere/```)
3. Initialize a python virtual environment (```python3 -m venv env```)
4. Activate your python virtual enviroment (```source env/bin/activate```)
5. Install the necessary dependencies (```pip install django gunicorn psycopg2-binary```)
6. Allow access to port 8000(```sudo ufw allow 8000```)
7. You can now run and test your development server (``` ./manage.py runserver 0.0.0.0:8000```)
8. Start and enable a Gunicorn socket if you want to test(```sudo systemctl start gunicorn.socket; sudo systemctl enable gunicorn.service; sudo systemctl start gunicorn```)
9. restart gunicorn(```sudo systemctl restart gunicorn```)
6. You should now be able to access and run our backend files.

Our back end is an internet accessible server running Ubuntu. We accomplish this by using a virtual machine, an EC2 instance, on Amazon Web Services(AWS). We can ssh into our EC2 instance to directly make changes to our backend. 
We just showed you how to clone the repo, and set up a PostgreSQL relational database, which we typically access from our backend server. Once you are in the backend repo, you can login to an interactive Postgres ```psql``` instance using the following command:
``` 
sudo -u postgres psql
```
Once you are logged in, you can connect to our database using the command:
```
 \connect chargevrywhere
```
Here you can find the mySQL database that contains all of our app user data. 
We then implement a server framework written primarily in Python, using Django. In our settings file, we link the our backend mySQL database to the server, so that our functions can read and write from the database. In addition to direct testing on the front end, we use Gunicorn to test our functions. 


# Server Deployment
After SSHing into your EC2 instance:
- To make changes within the backend, navigate to the chargevrywhere folder ```cd chargevrywhere```
- For API function changes, edit the views.py within the app folder ```vim app/views.py```
- For Database function changes, you can either run a script
        - to run dropTables script: ```sudo psql -d chargevrywhere -a -f dropTables.sql```

# Third-Party Dependencies
- [Google Maps SDK](https://www.raywenderlich.com/7363101-google-maps-ios-sdk-tutorial-getting-started)
- [Google Places](https://developers.google.com/maps/documentation/places/web-service/overview)
- [AWS SDK](https://aws.amazon.com/developer/tools/)
- [ChargePoint API](https://volttron.readthedocs.io/en/develop/driver-framework/chargepoint/chargepoint-specification.html)
- [PlugShare API](https://developer.plugshare.com/docs/#introduction)
- [Firebase Auth](https://firebase.google.com/docs/auth)
- [Numpy](https://numpy.org/doc/)