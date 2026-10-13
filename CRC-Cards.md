## Campsites
### Campsite
|Responsibilities|Collaborators|
|---|---|
|Holds the name of the campsite|  |
|Holds the location of the campsite | |
|Holds the description of the campsite| |
|Holds the maximum occupancy of the campsite| |
|Holds the map location of the campsite| |
|Holds the optional image of the campsite| |
|Holds the tags of the campsite| |
|Holds the owner of the campsite| |
|Holds the registration period of the campsite| |
|Holds the booking period of the campsite| |
|Holds the allowed winner amount of the campsite| |
|Holds the rating of the campsite| |
|Holds the rules & policies of the campsite| |

### CampsiteDB
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all Campsites in Firestore| CampsiteFirebaseConnector |
|Creates a new campsite with name, location, description, maximum occupancy, map location and tags| Campsite|
|Updates values of a campsite|  |
|Reads values of a campsite| |
|Deletes a campsite| |

### FirebaseConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database| CampsiteDB, AccountsDB|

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
|Modify the detail field(s) of a given campsite| | 

### CampsiteView
|Responsibilities|Collaborators|
|---|---|
|Displays a summary of all campsites, including name, location, maximum occupancy, and rating| CampsiteController|
|Displays all details of a specific campsite| |
|Allows the user to join a lottery| LotteryList(?) |
|Allows the campsite owner to update details of a campsite| |
|Display a filtered list of campsites| |

### CampsiteQRCode
|Responsibilities|Collaborators|
|---|---|
|Scans a QR code| |
|Redirect to campsite details page| CampsiteView|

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
|Holds a list of all accounts in Firebase|FirebaseConnector|
|Create a new account with device ID, name, email, phone number, account type|Account|
|(Admins only) Remove a certain profile||
|(Admins only) Remove profile images||

### AccountsView
|Responsibilities|Collaborators|
|---|---|
|Display a list of all profiles|AccountsDB|