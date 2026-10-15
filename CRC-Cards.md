### FirebaseConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database| CampsiteDB, AccountsDB, DatesDB, LotteryDB, WaitingListDB, and ReservationDB|

## Campsites
### Campsite
|Responsibilities|Collaborators|
|---|---|
|Holds a (auto-assigned) campsite ID||
|Holds the name of the campsite|CampsiteDB|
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
|Get campsite by ID|DatesController|
|Filters campsites by search query string| CampsiteView |
|Filters campsites by location| |
|Filters campsites by date| |
|Filters campsites by number of guests| | 
|Filters campsites by owner| |
|Adds a campsite to the database|  |
|Modify the detail field(s) of a given campsite|| 
|Add a campsite||
|Delete a campsite|DatesController|

### CampsiteView
|Responsibilities|Collaborators|
|---|---|
|Displays a summary of all campsites, including name, location, maximum occupancy, and rating| CampsiteController|
|Displays all details of a specific campsite| |
|Show button to entrant/admin to join lottery| LotteryView |
|Show button to owner to update details on campsite||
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
### Lottery
|Responsibilities|Collaborators|
|---|---|
|Holds a lottery ID| |
|Holds the campsites listed in this lottery| Campsite|
|Reads the registration period, booking period, and winner amount from the campsite| Campsite|
|Holds the optional waitlist capacity| |
|Reports whether registration is open|Campsite, DatesController |
|Draws winners when registration closes and passes them on| WaitingList, ReservationList |


### LotteryDB
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all lotteries in Firestore| FirebaseConnector |
|Creates a lottery for a campsite| Lottery|
|Updates lottery settings| LotteryController |
|Reads a lottery by ID| |
|Deletes a lottery||

### LotteryController
|Responsibilities|Collaborators|
|---|---|
|Gets all lotteries for a campsite| LotteryDB, CampsiteController|
|Gets the active lottery for a campsite| Lottery, DatesController|
|Creates a lottery for one or more campsites| CampsiteController, LotteryDB |
|Updates registration period, booking period, winner count and capacity| DatesController, LotteryView |
|Checks whether registration is open| Lottery|
|Triggers the draw when registration closes|WaitingListController, ReservationController |

### LotteryView
|Responsibilities|Collaborators|
|---|---|
|Shows active lottery on the campsite details screen| CampsiteView, LotteryController |
|Shows a "Join Lottery" button to entrants when registration is open|LotteryController, WaitingListController|
|Shows the registration and booking periods on a calendar| DatesView |
|Shows owner controls to create or edit a lottery listing| LotteryController |
|Shows the lottery's winners to the owner after the draw| ReservationController|

## WaitingList
### WaitingList
|Responsibilities|Collaborators|
|---|---|
|Holds the lottery ID it belongs to| Lottery |
|Holds the account IDs of entrants who joined| Account|
|Holds the join timestamp of each entrant||
|Adds an entrant if registration is open and the list is not full| WaitingListController, Lottery |
|Rejects duplicate entrants| |
|Removes an entrant| |
|Reports its size and whether it is full| |

### WaitingListDB
|Responsibilities|Collaborators|
|---|---|
|Stores waiting list entries in Firestore| FirebaseConnector |
|Creates an entry with Lottery ID, account ID, and join timestamp| WaitingList|
|Deletes an entry when an entrant leaves| WaitingListController |
|Reads all entries for a lottery| |

### WaitingListController
|Responsibilities|Collaborators|
|---|---|
|Adds an entrant to a lottery's waiting list| WaitingListDB, AccountsController, LotteryController |
|Removes an entrant from a waiting list| WaitingListDB |
|Checks whether an entrant is already on a waiting list| WaitingListDB |
|Returns the full entrant pool for the random draw| WaitingList |
|Returns the entrant list for the campsite owner| WaitingListView, CampsiteController|


### WaitingListView
|Responsibilities|Collaborators|
|---|---|
|Shows a "Leave Waiting List" button to entrants who have joined| WaitingListController |
|Shows the number of entrants on the list|WaitingListController|
|Shows the full entrant list to the campsite owner|WaitingListController, AccountsView |
|Shows win/loss status after the draw|AccountsView |


## ReservationList
### ReservationList
|Responsibilities|Collaborators|
|---|---|
|Holds the reservation records (campsiteID, account ID)| Campsite, Lottery, Account |
|Holds a reference to the booking record in Dates| Dates |
|Holds a reservation created when an entrant confirms a won spot|ReservationController|
|Changes status to cancelled or rejected| ReservationController |
|Returns active, past, or cancelled reservations for an entrant or campsite|ReservationDB |
|Exports a reservation list as CSV| ReservationController|


### ReservationDB
|Responsibilities|Collaborators|
|---|---|
|Stores reservations in Firestore| FirebaseConnector |
|Creates a reservation record| ReservationController|
|Updates a reservation's status| ReservationController |
|Reads reservations by account ID or campsite ID| |

### ReservationController
|Responsibilities|Collaborators|
|---|---|
|Confirms a won spot after checking availability| DatesController, ReservationDB, LotteryController |
|Cancels a reservation| ReservationDB, DatesController|
|Rejects a reservation and records the refund|ReservationDB, DatesController, AccountsController |
|Gets active, past and cancelled reservations| ReservationDB, CampsiteController|
|Generates the CSV export for a reservation list| ReservationView |


### ReservationView
|Responsibilities|Collaborators|
|---|---|
|Shows an entrant's active and past reservations| ReservationController, AccountsView |
|Shows a "Confirm" and "Decline" button after a win|ReservationController|
|Shows a "Cancel Reservation" button to entrants| ReservationController|
|Shows the owner's active, past, and cancelled reservation list| ReservationController, CampsiteView|
|Shows a "Download CSV" button| ReservationController|


## Calendar
### Dates
|Responsibilities|Collaborators|
|---|---|
|Holds campsite ID||
|Holds dates that campsite is available for (campsite booking period)||
|Holds dates that campsite is booked for||
|Holds lottery dates for the campsite||
|Holds campsite registration period||
|Holds user ID who booked the campsite||
|Holds booking status (active/cancelled)||

### DatesDB
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all dates related to campsites in Firebase| FirebaseConnector|
|Adds details about a campsite|Dates|
|Updates dates about a campsite||
|Deletes a campsite|CampsiteController|

### DatesController 
|Responsibilities|Collaborators|
|---|---|
|Gets booked dates for a certain campsite by ID|DatesView|
|Gets lottery dates for a certain campsite by ID|DatesDB|
|Gets a list of all bookings for a campsite and the user who booked|CampsiteController|
|Gets a list of all canceled bookings for a campsite and its user|AccountsController|
|Updates registration period of a campsite||
|Updates lottery period of a campsite|LotteryController|

### DatesView
|Responsibilities|Collaborators|
|---|---|
|Shows booked dates on a calendar of a given campsite|DatesController|
|Shows lottery dates on a calendar of a given campsite||
|Allows owner to modify lottery dates of a given campsite||
|Allows owner to modify registration dates of a given campsite||

## Accounts
### Account
|Responsibilities|Collaborators|
|---|---|
|Holds user device ID|AccountsDB|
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
|Get a list of all accounts|AccountsDB|
|Filter list of accounts by user type|AccountsView|
|Gets user profile by device ID|DatesController|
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
|Show button to toggle notification preferences||
|Show button to admin to delete profile||
|Show button to admin to delete image on profile||