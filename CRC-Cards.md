## General Helpers
### FirebaseConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to a given Firestore collection|Firestore|
|Adds a document to the target collection|DataHolder|
|Updates a document||
|Removes a document||
|Initializes a listener to the target collection||
|Gets a resource from the Firebase storage||

### DataHolder
|Responsibilities|Collaborators|
|---|---|
|Is the super class for data classes to inherit from||

### LocalConverter
|Responsibilities|Collaborators|
|---|---|
|Converts a given time to a given timezone|TimeZone|

### PermissionHandlers
|Responsibilities|Collaborators|
|---|---|
|Gets required permissions|ManagedActivityResultLauncher|
|Gets device location|FusedLocationProviderClient|
|Saves a given image to device||

## Campsites
### Campsite
|Responsibilities|Collaborators|
|---|---|
|Holds a (auto-assigned) campsite ID||
|Holds the name of the campsite||
|Holds the location of the campsite | |
|Holds the description of the campsite| |
|Holds the maximum occupancy of the campsite| |
|Holds the geolocation of the campsite| |
|Holds the optional image of the campsite| |
|Holds the tags of the campsite| |
|Holds the owner of the campsite| |
|Holds the booking period of the campsite| |
|Holds the rating values of the campsite| |
|Holds the rules & policies of the campsite| |
|Holds the optional promo image(s) path(s)| |
|Holds the price per night of the campsite| |
|Holds whether or not rules agreement is required for this campsite| |

### CampsiteModel
|Responsibilities|Collaborators|
|---|---|
|Keeps a listener to the Firestore||
|Stores a list of all Campsites in Firestore| FirebaseConnector |
|Creates a new campsite with name, location, description, maximum occupancy| Campsite|
|Updates values of a campsite| |
|Deletes a campsite| |
|Gets the main image of a campsite| |
|Stops listening to the Firestore| |

### CampsiteController
|Responsibilities|Collaborators|
|---|---|
|Get list of all Campsites| CampsiteModel|
|Get campsite by ID||
|Add a campsite||
|Delete a campsite (unimplemented)||
|Search for a campsite given filters using check helpers|UserFilter|
|Checks a campsite's name against a given search string||
|Checks if a campsite's location is with a given radius||
|Checks if a campsite's booking date range is within a given one||
|Checks if a campsite can hold a given amount of guests||
|Gets a campsite's main image by ID||

### CampsiteDetailView
|Responsibilities|Collaborators|
|---|---|
|Displays details on a given campsite|Campsite|
|Displays a QR code for the campsite|QRCodeHandler|
|Saves the QR code to user device|PermissionHandler|

### CampsiteSummaryView
|Responsibilities|Collaborators|
|---|---|
|Shows a summary list view of all campsites||
|Keeps the user's current filters|UserFilter|
|Allows user to filter for campsites|UserFilterManager|
|Allows user to search for campsites within a radius|FusedLocationProviderClient|
|Displays an error if filters are unacceptable||

### UserFilter
|Responsibilities|Collaborators|
|---|---|
|Holds search string||
|Holds device location||
|Holds a distance limit||
|Holds a date range to search in||
|Holds a number of guests||
|Resets self to a default state||

### UserFilterManager
|Responsibilities|Collaborators|
|---|---|
|Displays UI to change filters|UserFilter|
|Adapts filter to user timezone|LocalConverter|

### QRCodeHandler
|Responsibilities|Collaborators|
|---|---|
|Generates a QR code image| |
|Opens a camera and scans a QR code| |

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