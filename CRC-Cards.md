### FirebaseConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database| CampsiteDB, AccountsDB|

## Campsites
### Campsite
|Responsibilities|Collaborators|
|---|---|
|Holds the name of the campsite|  |
|Holds the location of the campsite | |
|Holds the description of the campsite| |
|Holds the maximum occupancy of the campsite| |
|Holds the map location/geolocation of the campsite| |
|Holds the optional image of the campsite| |
|Holds the tags of the campsite| |
|Holds the owner of the campsite| |
|Holds the registration period of the campsite| |
|Holds the booking period of the campsite| |
|Holds the allowed winner amount of the campsite| |
|Holds the rating of the campsite| |
|Holds the rules & policies of the campsite| |
|Holds the optional promo image(s) path(s)| |

### CampsiteDB
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all Campsites in Firestore| FirebaseConnector |
|Creates a new campsite with name, location, description, maximum occupancy, map location and tags| Campsite|
|Updates values of a campsite| CampsiteController |
|Reads values of a campsite| |
|Deletes a campsite| |

### CampsiteController
|Responsibilities|Collaborators|
|---|---|
|Get list of all Campsites| CampsiteDB|
|Filters campsites by search query string| CampsiteView |
|Filters campsites by location| |
|Filters campsites by date| |
|Filters campsites by number of guests| | 
|Filters campsites by owner| |
|Adds a campsite to the database|  |
|Modify the detail field(s) of a given campsite| CampsiteDB, CampsiteView| 
|Add a campsite||
|Delete a campsite||

### CampsiteView
|Responsibilities|Collaborators|
|---|---|
|Displays a summary of all campsites, including name, location, maximum occupancy, and rating| CampsiteController|
|Displays all details of a specific campsite| |
|Show button to entrant/admin to join lottery| LotteryList(?) |
|Show button to owner to update details on campsite| CampsiteController|
|Show button to owner to register campsite| |
|Display a filtered list of campsites| |
|Show button to owner to generate QR code to campsite details|CampsiteQRCode|
|Show button to owner to add optional promo image(s) to campsite||
|Show button to admin to remove optional promo image(s)||

### CampsiteQRCode
|Responsibilities|Collaborators|
|---|---|
|Generates a QR code| CampsiteView|
|Scans a QR code| |
|Redirect to campsite details page||

## Lottery
|Responsibilities|Collaborators|
|---|---|
|Holds the number of lottery winners| |
|Holds the optional waitlist capacity||
|Holds campsites listed in this lottery|Campsite|
|Updates lottery settings||
|Draws winners when registration closes and stores them|WaitingList|

## WaitingList
Placeholder

## ReservationList
Placeholder 

## Calendar
Placeholder //move registration/booking periods storage down?

## Accounts
### Account
|Responsibilities|Collaborators|
|---|---|
|Holds user device ID||
|Holds user name||
|Holds user email||
|Holds user phone number||
|Holds user notification preference (true/false)||
|Holds user type||

### AccountsDB
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all accounts in Firebase|FirebaseConnector|
|Create a new account with device ID, name, email, phone number, account type|Account|
|Updates account details|AccountsController|
|Deletes an account||

### AccountsController
|Responsibilities|Collaborators|
|---|---|
|Get a list of all accounts|AccountDB, AccountsView|
|Filter list of accounts by user type||
|Gets current user profile||
|Delete a certain profile||
|Adds a profile image||
|Delete a certain image on profile||
|Update details of a profile||

### AccountsView
|Responsibilities|Collaborators|
|---|---|
|Display a list of profiles|AccountsController|
|Display a list of filtered profiles||
|Display self profile details||
|Displays detail of a profile||
|Show button to update profile||
|Show button to admin to delete profile||
|Show button to admin to delete image on profile||