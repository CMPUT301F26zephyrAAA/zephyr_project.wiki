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
|Holds the rating values of the campsite| |
|Holds the rules & policies of the campsite| |
|Holds the optional promo image(s) path(s)| |

### CampsiteModel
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
|Get list of all Campsites| CampsiteModel|
|Get campsite detail by ID||
|Filters campsites by search query string|  |
|Filters campsites by location| |
|Filters campsites by date| |
|Filters campsites by number of guests| | 
|Filters campsites by owner| |
|Get campsite lottery details|LotteryModel|
|Modify the detail field(s) of a given campsite|| 
|Add a campsite||
|Delete a campsite||
|Get campsite's reservated dates|ReservationModel|
|Adds rating to a campsite||
|Gets average of all rating values of a campsite||

### CampsiteView
|Responsibilities|Collaborators|
|---|---|
|Displays a summary of all campsites, including name, location, maximum occupancy, and rating| CampsiteController|
|Display a filtered list of campsites| |
|Displays all details of a specific campsite| |
|Displays map of geolocation of campsite||
|Displays lottery details of a campsite| |
|Show button to owner to register campsite| |
|Show button to owner to update details on campsite||
|Show search bar for campsites to entrants/admin| |
|Show button to owner to generate QR code to campsite details|CampsiteQRCode|
|Show button to owner to add optional promo image(s) to campsite||
|Show button to owner/admin to remove campsite||
|Show button to admin to remove optional promo image(s)||
|Display campsite reservations in calendar||
|Display average rating of campsite||
|Shows scoring dropdown to entrants/admin to rate campsite||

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
|Holds the campsite IDs listed in this lottery| |
|Holds the registration period of the campsite| |
|Holds the allowed winner quantity of the campsite||
|Holds the optional waitlist capacity| |

### LotteryModel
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
|Gets all lotteries for a campsite| LotteryModel|
|Gets the active lottery for a campsite| |
|Creates lottery(s) for one or more campsites| |
|Updates registration period, winner count or capacity| WaitingListModel |
|Get lottery registration period||
|Get bookings of the corresponding campsite|ReservationModel|
|Checks whether registration is open|  |
|Verify if user is already in waiting list||
|Enters user in lottery||
|Removes user from lottery||
|Retrieves all users in specific lottery||
|Check amount of entrants in lottery||
|Triggers the draw when registration closes| |
|Get lottery winners||
|Confirm winning and add reservation| |
|Get campsite rules and policies| CampsiteModel|
|Records notification sent| NotificationsModel|

### LotteryView
|Responsibilities|Collaborators|
|---|---|
|Show button to entrant/admin to join lottery| LotteryController |
|Show button to entrant/admin to leave lottery| |
|Shows owner controls to create lottery|  |
|Allows owner to modify lottery details||
|Allow owner to send notification(/message?) to entrants in their lottery||
|Sends notification of winning to users||
|Sends notification of losing to users||
|Shows confirmation screen from notification including calendar view of booked dates for campsite||
|Displays rules and policies before allowing final confirmation||
|Allows winner to book campsite for chosen date||
|Send confirmation notification (and email?) of reservation (CSV?) | |
|Shows lottery winner button to decline| |
|Shows list of lottery's winners to the owner after the draw| |
|Shows the number of entrants on the waiting list||
|Shows the full waiting list to the campsite owner| |

## WaitingList
### WaitingUser
|Responsibilities|Collaborators|
|---|---|
|Holds the lottery ID it belongs to| |
|Holds the account ID of entrant who joined| |
|Holds the join timestamp of entrant||

### WaitingListModel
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
|Holds campsite ID reserved||
|Holds booked dates| |
|Holds cancelled state (default false)||

### ReservationModel
|Responsibilities|Collaborators|
|---|---|
|Stores reservations in Firestore| FirebaseConnector |
|Creates a reservation record| ReservedUser|
|Updates a reservation's status|  |
|Gets list of reservations by account ID or campsite ID| |

### ReservationController
|Responsibilities|Collaborators|
|---|---|
|Cancels a reservation and refunds entrant| ReservationModel |
|Rejects a reservation and refunds entrant|  |
|Filters for a certain user's active/past/cancelled reservations|AccountsModel|
|Filters for a certain campsite's active/past/cancelled reservations|CampsiteModel|
|Generates the CSV export for a reservation list| |
|Records notification sent| NotificationsModel|

### ReservationView
|Responsibilities|Collaborators|
|---|---|
|Shows an entrant's active reservations| ReservationController |
|Shows an entrant's past reservations| |
|Shows an entrant's cancelled reservations||
|Shows a "Cancel Reservation" button to entrants| |
|Send cancellation notification (and email?) of reservation (CSV?) | |
|Shows the owner a campsite's active reservations| |
|Shows the owner a campsite's past reservations| |
|Shows the owner a campsite's cancelled reservations| |
|Shows the owner a button to reject a reservation||
|Shows a "Download CSV" button| |
|Allow campsite owner to send messages (notifications?) to user reserving their campsite| |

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

### AccountsModel
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all accounts in Firebase|FirebaseConnector|
|Create a new account with device ID, name, email, phone number, account type|Account|
|Updates account details||
|Deletes an account||

### AccountsController
|Responsibilities|Collaborators|
|---|---|
|Get a list of all accounts|AccountsModel|
|Filter list of accounts by user type||
|Filter accounts for profile image only||
|Gets user by device ID||
|Delete a certain profile||
|Adds a profile image||
|Delete a certain image on profile||
|Update details of a profile||

### AccountsView
|Responsibilities|Collaborators|
|---|---|
|Display a list of profiles|AccountsController|
|Display a list of filtered profiles||
|Display all uploaded profile images to admin||
|Display self profile details||
|Displays detail of a profile||
|Show button to update profile||
|Show button to toggle notification preferences||
|Show button to self or admin to delete profile||
|Show button to admin to delete image on profile||


## Notifications
### Notification
|Responsibilities|Collaborators|
|---|---|
|Stores timestamp of notification||
|Stores user ID of sender of notification||
|Stores content of notification||
|Stores type of delivered (notifications/message)||

### NotificationsModel
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all notifications in Firebase| FirebaseConnector|
|Add a new notification to the list| Notification |

### NotificationsController
|Responsibilities|Collaborators|
|---|---|
|Get full list of notifications|NotificationsModel|
|Filter notifications list by sender||
|Filter notifications list by time range||

### NotificationsView
|Responsibilities|Collaborators|
|---|---|
|Displays all notifications ever sent|NotificationsController|
|Displays filtered notifications||