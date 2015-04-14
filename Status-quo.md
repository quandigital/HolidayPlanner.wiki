# Available functionalities

Right now it is possible to log in a user and get shown a view of the current month. If the user has already some registered holidays they are highlighted in blue.
Days can be clicked and thereby being stored to and deleted from the database via ajax calls. Next and previous months are also correctly displayed.
The whole admin functionality has to be added.

# Models

Two models are used: User and Holiday. Besides there is calendar class in app/calendar that creates an array with all the german static variable holidays. These should later be incorporated into the calendar views.

# Views

The relevant view for displaying the month is the calendar.blade.php. It receives an array with the registered holidays where the indices correspond to the registered days of the month from the PagesController. There are three more controllers Supervisor, 

# Controllers

The controller being used for the above mentioned functionalities is the PagesController. 

# Database setup

Run php artisan migrate to create the tables.

# Functions to be added

see open issues and Home for a description what the app should be able to do.