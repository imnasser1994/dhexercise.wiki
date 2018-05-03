1.	Clone the source code into an empty folder.

2.	Using bash, access the dhexercise API source code by doing the following:
cd directory_containing_sourcecode/dhexercise

3.	Create a virtual environment for the API. To do so, write the following:
virtualenv env. Then activate it with the following command: source env/bin/activate

4.	Install the required dependencies through the following command: 
pip install –r requirements.txt

5.	Run the following command to run the initial migrations: python manage.py migrate

6.	To create an admin user, run the following command: 
python manage.py createsuperuser. Then, follow the subsequent instructions to create an admin user.

7.	To start the local server, run the following command: python manage.py runserver. You will now be able to access the API locally.

8.	Access the admin page by opening the following link: http://127.0.0.1:8000/admin/. After signing in with your previously created admin user credentials, you can now use the admin page to add/edit/delete restaurants, create new users as well as set up new permission groups. Play around with the admin page and add a few test restaurants.

9.	In order to test the API endpoint that returns the news articles, send a request (or open via browser) to the following link: http://127.0.0.1:8000/restaurant/<restaurant_id>, where <restaurant_id> indicates the id of the restaurant you wish to retrieve its info. The response will be a JSON dict representing the restaurant you want to retrieve.

