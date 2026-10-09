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
|Creates a new campsite with name, location, description, maximum occupancy, map location and tags| |
|Updates values of a campsite| Campsite |
|Reads values of a campsite| |
|Deletes a campsite| |

### CampsiteController
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all Campsites| CampsiteDB |
|Filters campsites by search query string| CampsiteView|
|Filters campsites by location|CampsiteView |
|Filters campsites by date|CampsiteView |
|Filters campsites by number of guests| CampsiteView| 
|Filters campsites by owner| CampsiteView|
|Adds a campsite to the database| CampsiteDB |
|Modify the detail field(s) of a given campsite| CampsiteDB| 

### CampsiteView
|Responsibilities|Collaborators|
|---|---|
|Displays a summary of all campsites, including name, location, maximum occupancy, and rating| CampsiteDB|
|Displays all details of a specific campsite| CampsiteDB|
|Allows the user to join a lottery| LotteryList(?) |
|Allows the campsite owner to update details of a campsite| CampsiteController|
|Display a filtered list of campsites| CampsiteController|

## QRCode
Placeholder

## Lottery
Placeholder

## WaitingList
Placeholder

## ReservationList
Placeholder 

## Calendar
Placeholder //move registration/booking periods storage down?

## Accounts
Placeholder