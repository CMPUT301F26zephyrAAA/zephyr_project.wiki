### FirebaseConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to the Firebase Firestore database||

## Campsites
### Campsite
|Responsibilities|Collaborators|
|---|---|
|Holds a (auto-assigned) campsite ID||
|Holds the name of the campsite||
|Holds the location of the campsite | |
|Holds the description of the campsite| |
|Holds the maximum occupancy of the campsite| |
|Holds the map location/geolocation of the campsite| |
|Holds the optional image of the campsite| |
|Holds the tags of the campsite| |
|Holds the owner of the campsite| |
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
|Updates values of a campsite| |
|Reads values of a campsite| |
|Deletes a campsite| |

### CampsiteController
|Responsibilities|Collaborators|
|---|---|
|Get list of all Campsites| CampsiteDB|
|Get campsite by ID|CampsiteView|
|Filters campsites by search query string|  |
|Filters campsites by location| |
|Filters campsites by date| |
|Filters campsites by number of guests| | 
|Filters campsites by owner| |
|Get campsite lottery details|LotteryDB|
|Adds user to lottery| |
|Adds a campsite to the database|  |
|Modify the detail field(s) of a given campsite|| 
|Add a campsite||
|Delete a campsite||
|Get campsite's reservated dates|ReservationDB|

### CampsiteView
|Responsibilities|Collaborators|
|---|---|
|Displays a summary of all campsites, including name, location, maximum occupancy, and rating| CampsiteController|
|Displays all details of a specific campsite| |
|Displays lottery details of a campsite| |
|Show button to owner to update details on campsite||
|Show button to owner to register campsite| |
|Display a filtered list of campsites| |
|Show button to owner to generate QR code to campsite details|CampsiteQRCode|
|Show button to owner to add optional promo image(s) to campsite||
|Show button to admin to remove optional promo image(s)||
|Display campsite reservations in calendar||

### CampsiteQRCode
|Responsibilities|Collaborators|
|---|---|
|Generates a QR code| |
|Scans a QR code| |
|Redirect to campsite details page|CampsiteView|

## Lottery
### Lottery
|Responsibilities|Collaborators|
|---|---|
|Holds a lottery ID| |
|Holds the campsites listed in this lottery| CampsiteDB|
|Holds the registration period of the campsite| |
|Holds the allowed winner quantity of the campsite||
|Holds the optional waitlist capacity| |

### LotteryDB
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all lotteries in Firestore| FirebaseConnector |
|Creates a lottery for a campsite| Lottery|
|Updates lottery settings| |
|Reads a lottery by ID| |
|Deletes a lottery||

### LotteryController
|Responsibilities|Collaborators|
|---|---|
|Gets all lotteries for a campsite| LotteryDB|
|Gets the active lottery for a campsite| |
|Creates a lottery for one or more campsites| |
|Updates registration period, winner count and capacity| WaitingListDB |
|Get lottery registration period||
|Get bookings of the corresponding campsite|ReservationDB|
|Checks whether registration is open|  |
|Verify if user is already in waiting list|WaitingListDB|
|Enters user in lottery||
|Removes user from lottery||
|Retrieves all users in specific lottery||
|Check amount of entrants in lottery||
|Triggers the draw when registration closes| |
|Get lottery winners||
|Confirm winning and add reservation| |

### LotteryView
|Responsibilities|Collaborators|
|---|---|
|Show button to entrant/admin to join lottery|  |
|Show button to entrant/admin to leave lottery| |
|Sends notification of winning to users|LotteryController|
|Shows confirmation screen from notification including calendar view of booked dates for campsite|ReservationDB|
|Shows owner controls to create or edit a lottery listing|  |
|Shows list of lottery's winners to the owner after the draw| |
|Shows the number of entrants on the list||
|Shows the full entrant list to the campsite owner| |

## WaitingList
### WaitingUser
|Responsibilities|Collaborators|
|---|---|
|Holds the lottery ID it belongs to| |
|Holds the account ID of entrant who joined| |
|Holds the join timestamp of entrant||

### WaitingListDB
|Responsibilities|Collaborators|
|---|---|
|Stores waiting list entries in Firestore| FirebaseConnector |
|Creates an entry with Lottery ID, account ID, and join timestamp| WaitingUser |
|Deletes an entry| |
|Reads all entries for a lottery| |
|Reports its size| |

## ReservationList
### ReservedUser
|Responsibilities|Collaborators|
|---|---|
|Holds the account ID who reserved|  |
|Holds campsite reserved||
|Holds booked dates| |
|Holds refund state (default false)||

### ReservationDB
|Responsibilities|Collaborators|
|---|---|
|Stores reservations in Firestore| FirebaseConnector |
|Creates a reservation record| ReservedUser|
|Updates a reservation's status|  |
|Gets list of reservations by account ID or campsite ID| |

### ReservationController
|Responsibilities|Collaborators|
|---|---|
|Cancels a reservation and refunds user| ReservationDB |
|Rejects a reservation and records the refund|  |
|Filters for a certain user's active/past/cancelled reservations|AccountsDB|
|Filters for a certain campsite's active/past/cancelled reservations|CampsiteDB|
|Generates the CSV export for a reservation list| |


### ReservationView
|Responsibilities|Collaborators|
|---|---|
|Shows an entrant's active and past reservations| ReservationController |
|Shows a "Cancel Reservation" button to entrants| |
|Shows the owner's active, past, and cancelled reservation list| |
|Shows a "Download CSV" button| ReservationController|

## Accounts
### Account
|Responsibilities|Collaborators|
|---|---|
|Holds user device ID||
|Holds user name||
|Holds user email||
|Holds user phone number||
|Holds user notification preference (true/false)||
|Holds user type (entrant/owner/admin) ||
|Holds user optional profile image||

### AccountsDB
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all accounts in Firebase|FirebaseConnector|
|Create a new account with device ID, name, email, phone number, account type|Account|
|Updates account details||
|Deletes an account||

### AccountsController
|Responsibilities|Collaborators|
|---|---|
|Get a list of all accounts|AccountsDB|
|Filter list of accounts by user type||
|Gets user profile by device ID||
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