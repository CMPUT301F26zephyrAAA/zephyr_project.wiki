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
|Filters campsites by search query string| |
|Filters campsites by location| |
|Filters campsites by date| |
|Filters campsites by number of guests| | 
|Filters campsites by owner| |
|Adds a campsite to the database| CampsiteDB |
|Modify the detail field(s) of a given campsite| CampsiteDB| 


### CampsiteView
|Responsibilities|Collaborators|
|---|---|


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