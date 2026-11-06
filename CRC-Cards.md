
## General Helpers
### FirebaseConnector
|Responsibilities|Collaborators|
|---|---|
|Connects to a given Firestore collection|Firestore|
|Adds a document to the target collection|DataHolder|
|Updates a document||
|Removes a document||
|Initializes a listener to the target collection||
|Resolves an HTTPS image URL or a Firebase Storage path|FirebaseStorage|
|Reports image retrieval success or failure using callbacks||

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

### MainActivity
|Responsibilities|Collaborators|
|---|---|
|Initializes the user automatically when the app starts|AccountsController|
|Stores the current device-identified account|Account|
|Displays account loading and error screens|AccountsController|
|Navigates to the campsite summary after account initialization|AccountsController|
|Initializes campsite, lottery, and waiting list controllers|CampsiteController, LotteryController, WaitingListController|
|Selects a lottery for the campsite details screen|LotteryModel|
|Passes the current account and waiting list controller to campsite details|CampsiteDetailView|
|Handles navigation between campsite, lottery, and profile screens|CampsiteDetailView, LotteryView, AccountsView|
|Initializes the rating controller|RatingController|
|Handles navigation to settings and policy screens|SettingsView, PolicyView|
|Opens the rating screen for the selected campsite|RatingView|
|Updates the current account after a notification preference change|Account, SettingsView|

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
|Holds the stored average rating of the campsite||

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
|Resolves a campsite image URL from a supplied path|FirebaseConnector|
|Tracks campsite loading and database error states||
|Registers a new campsite with owner information and campsite properties|Campsite|
|Assigns an ID to a newly registered campsite|Campsite|
|Stores campsite coordinates and booking availability dates|Campsite|
|Saves newly registered campsite to Firestore|FirebaseConnector|
|Updates multiple campsite fields in Firestore|FirebaseConnector|
|Notify observers after successful campsite registration or updating||
|Reports registration and update success or failure using callbacks|CampsiteController|

### CampsiteController
|Responsibilities|Collaborators|
|---|---|
|Get list of all Campsites| CampsiteModel|
|Get campsite by ID||
|Add a campsite||
|Delete a campsite (unimplemented)||
|Search for a campsite given filters using check helpers|UserFilter|
|Checks a campsite's name against a given search string||
|Checks if a campsite's location is within a given radius||
|Checks if a campsite's booking date range is within a given one||
|Checks if a campsite can hold a given amount of guests||
|Gets a campsite's main image by ID||
|Requests a campsite image URL and forwards success or failure|CampsiteModel|
|Validates campsite registration and editing inputs|CampsiteValidator|
|Handles campsite registration requests|CampsiteModel|
|Checks database availability before campsite registration and update|CampsiteModel|
|Retrieves a campsite by ID before editing|CampsiteModel|
|Verifies that the current account owns the campsite before allowing for edits|Account, Campsite|
|Prevents reducing maximum occupancy until reservation checks are avilable|Campsite|
|Prevents changing availability dates until reservation checks are available|Campsite|
|Sends validated campsite details for updating|CampsiteModel|
|Reports registration and updates success or failure|CampsiteFormView|

### CampsiteDetailView
|Responsibilities|Collaborators|
|---|---|
|Displays details on a given campsite|Campsite|
|Displays a promotional image or a placeholder|CampsiteController|
|Displays campsite owner information|AccountsController|
|Displays a QR code for the campsite|QRCodeHandler|
|Saves the QR code to user device|PermissionHandler|
|Displays the Join Lottery button for an available lottery|Lottery|
|Checks whether an entrant has already joined a lottery|WaitingListController|
|Allows an entrant to join an active lottery waiting list|WaitingListController|
|Changes the button to Joined after successful registration|WaitingListController|
|Prevents joining before registration starts or after it closes|Lottery|
|Displays the Leave Waiting List option for registered entrants|WaitingListController|
|Displays a confirmation dialog before leaving the waiting list||
|Allows the entrant to cancel leaving the waiting list||
|Removes an entrant from the waiting list after confirmation|WaitingListController|
|Updates the UI after joining or leaving|WaitingListController|
|Displays an error message if joining or leaving fails|WaitingListController|
|Allows campsite owners to navigate to lottery management|LotteryView|
|Displays loading, error, and campsite-not-found messages|CampsiteModel|
|Displays the campsite location on a map|CampsiteMapView|
|Displays a rating entry when an entrant has a completed stay|RatingView, RatingController|
|Requests Back navigation to the previous screen|MainActivity|

### CampsiteFormView
|Responsibilities|Collaborators|
|---|---|
|Displays the campsite registration and editing form|Campsite|
|Collects Campsite name, location, description, occupancy, price, tags|CampsiteFormInput|
|Displays the option to require entrants to accept the rules||
|Pre-fills existing campsite information when editing|Campsite|
|Validates form inputs before proceeding to the next step|CampsiteController|
|Displays validation errors for invalid fields|CampsiteFormErrors|
|Navigates to the location and availability step|CampsiteLocationView|
|Submits new campsite registration requests|CampsiteController|
|Displays registration and update errors|CampsiteController|
|Handles back navigation and successful submission|MainActivity|

### CampsiteLocationView
|Responsibilities|Collaborators|
|---|---|
|Displays location and availability form|CampsiteFormView|
|Allows camp owners to enter latitude and longitude||
|Pre-fills existing coordinates and booking dates when editing|Campsite|
|Allows owners to select up to 5 campsite photos|Android Photo Picker|
|Open availability calendar to select booking dates|CampsiteAvailabilityView|
|Displays the selected booking period|CampsiteAvailabilityView|
|Checks that coordinates and booking dates are valid before publishing||
|Passes campsite coordinates and booking dates for registration and updating|CampsiteFormView|
|Provides publish, save changes, and back options|CampsiteFormView|

### CampsiteAvailabilityView
|Responsibilities|Collaborators|
|---|---|
|Displays a calendar for selecting campsite availability dates|Material 3 DatePicker
|Allows owners to select start and end dates of the booking period||
|Pre-selects existing booking dates when provided|CampsiteLocationView|
|Ensures the end date is later than the start date||
|Returns the selected Booking period when saved|CampsiteLocationView|
|Allows owners to go back or dismiss the calendar| CampsiteLocationView|

### CampsiteValidator
|Responsibilities|Collaborators|
|---|---|
|Validates campsite registration and editing form inputs|CampsiteFormInput|
|Checks that campsite name and location are not blank||
|Validates that maximum occupancy is a positive integer||
|Validates that price per night is a non-negative number||
|Return field-specific validation errors|CampsiteFormErrors|
|Indicates whether the form contains validation errors|CampsiteFormErrors|

### CampsiteFormInput
|Responsibilities|Collaborators|
|---|---|
|Holds campsite name, location, and description inputs|CampsiteFormView|
|Holds Maximum Occupancy and price inputs||
|Holds campsite tag rules||
|Provides input data for validation and submission|CampsiteValidator, CampsiteController|

### CampsiteFormErrors
|Responsibilities|Collaborators|
|---|---|
|Holds validation errors for campsite name and location|CampsiteValidator|
|Holds validation errors for maximum occupancy and price||
|Indicates if any validation error exists|CampsiteFormView|

### CampsiteSummaryView
|Responsibilities|Collaborators|
|---|---|
|Shows a summary list view of all campsites||
|Keeps the user's filters and search text when returning from campsite details|UserFilter|
|Allows user to filter for campsites|UserFilterManager|
|Allows user to search for campsites within a radius|FusedLocationProviderClient|
|Displays an error if filters are unacceptable||
|Requests navigation to campsite details when a campsite row is tapped|MainActivity|

### CampsiteMapView

|Responsibilities|Collaborators|
|---|---|
|Requests a map URL using the saved campsite coordinates|CampsiteMapLocation|
|Displays an interactive map with a campsite marker|WebView|
|Allows the user to zoom and pan the map|WebView|
|Displays a message when campsite coordinates are missing||
|Displays a connection message when the map cannot load|WebView|
|Releases the WebView when the map leaves the screen|WebView|

### CampsiteMapLocation

|Responsibilities|Collaborators|
|---|---|
|Validates the supplied coordinates and rejects the legacy zero-coordinate placeholder|CampsiteMapView|
|Builds an OpenStreetMap URL containing the campsite marker and surrounding map bounds||
|Formats coordinates consistently regardless of device language||

### CampsiteRating

|Responsibilities|Collaborators|
|---|---|
|Holds the reservation ID used to verify the completed stay|ReservedUser|
|Holds the selected or saved rating score|RatingView, RatingController, RatingModel|
|Holds the optional written review|RatingView, RatingController, RatingModel|

### RatingGateway

|Responsibilities|Collaborators|
|---|---|
|Defines the operation for loading rating eligibility and an existing rating|RatingController, RatingModel|
|Defines the operation for submitting or replacing a rating|CampsiteRating|
|Allows the controller to use different rating storage implementations|RatingController, RatingModel|

### RatingValidator

|Responsibilities|Collaborators|
|---|---|
|Checks that a reservation belongs to the requested account and campsite|ReservedUser|
|Checks that a non-cancelled stay has valid dates and has ended|ReservedUser|
|Validates that rating values are between 1 and 5|RatingModel|
|Calculates updated rating values by adding a first rating or replacing the previous contribution|RatingModel|

### RatingModel

|Responsibilities|Collaborators|
|---|---|
|Implements the rating storage operations|RatingGateway|
|Reads reservations and finds a qualifying completed stay|Firestore, ReservedUser, RatingValidator|
|Loads the entrant's existing score and review|Firestore, CampsiteRating|
|Rechecks account type and completed-stay eligibility before saving|Firestore, RatingValidator|
|Stores one rating per entrant for each campsite|Firestore, CampsiteRating|
|Replaces the entrant's previous rating contribution|RatingValidator|
|Updates campsite rating values and the average in the same transaction|Firestore|
|Reports load and save results using callbacks|RatingController|

### RatingController

|Responsibilities|Collaborators|
|---|---|
|Checks that the current account is an identified entrant|Account|
|Validates campsite, account, and reservation IDs||
|Validates that the submitted score is between 1 and 5|CampsiteRating|
|Trims the optional written review|CampsiteRating|
|Requests rating eligibility and existing rating information|RatingGateway|
|Submits the entrant's rating|RatingGateway|
|Reports results and validation errors to the view|RatingView|

### RatingView

|Responsibilities|Collaborators|
|---|---|
|Displays the rating entry only when a qualifying completed stay exists|RatingController|
|Loads and displays the entrant's existing score and review|RatingController, CampsiteRating|
|Displays the campsite name|Campsite|
|Allows the entrant to select a rating from 1 to 5||
|Allows the entrant to enter an optional written review||
|Submits the selected score and review|RatingController|
|Displays loading, saving, eligibility, and error feedback||
|Allows failed eligibility checks to be retried|RatingController|
|Preserves the entered score and review during screen recreation||
|Requests Back navigation after a successful save or when Back is pressed|MainActivity|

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
|Holds the booking period of the campsite| |
|Holds the allowed winner quantity of the campsite||
|Holds the optional waitlist capacity| |
|Holds the current entrant count| |

### LotteryModel
|Responsibilities|Collaborators|
|---|---|
|Stores a list of all lotteries in Firestore| FirebaseConnector |
|Creates a lottery for a campsite| Lottery|
|Updates lottery settings| |
|Reads a lottery by ID| |
|Deletes a lottery||
|Updates registration and booking periods|Lottery|
|Updates the number of winners|Lottery|
|Updates the waitlist capacity|Lottery|
|Updates specific Firestore fields without overwriting entrant count|FirebaseFirestore|
|Initializes entrant count when creating a lottery|Lottery|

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
|Updates the booking period|LotteryModel|
|Updates lottery settings|LotteryModel|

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
|Displays registration and booking period inputs|LotteryController|
|Displays the number of winners input|LotteryController|
|Displays the waitlist capacity input|LotteryController|
|Allows owner to enable or disable the lottery|LotteryController|


### LotteryCapacityValidator
|Responsibilities|Collaborators|
|---|---|
|Validates the maximum waitlist capacity|Lottery|
|Checks whether the waitlist capacity is a valid value|LotteryModel|

## WaitingList
### WaitingUser
|Responsibilities|Collaborators|
|---|---|
|Holds a unique waiting list registration ID|DataHolder|
|Holds the lottery ID it belongs to|Lottery|
|Holds the account ID of entrant who joined|Account|
|Holds the join timestamp of entrant||

### WaitingListModel
|Responsibilities|Collaborators|
|---|---|
|Stores waiting list entries in Firestore|Firestore|
|Creates a consistent registration ID using lottery ID and account ID|WaitingUser|
|Checks whether an entrant has already joined a lottery|Firestore|
|Creates an entry with lottery ID, account ID, and join timestamp|WaitingUser|
|Verifies the lottery exists before registration|Firestore|
|Checks whether the lottery registration period is open|WaitingListValidator|
|Prevents duplicate waiting list registrations|WaitingListValidator, Firestore|
|Uses Firestore transactions to register entrants|Firestore|
|Deletes an entrant's waiting list entry using a transaction|Firestore|
|Checks the drawCompleted flag when available before removing an entrant|Firestore|
|Reports success and errors using callbacks|WaitingListController|
|Implements waiting list operations defined by the gateway|WaitingListGateway|

### WaitingListController
|Responsibilities|Collaborators|
|---|---|
|Handles requests to join a lottery waiting list|WaitingListGateway|
|Validates that the lottery ID is provided before joining||
|Validates that the account ID is provided before joining||
|Delegates waiting list registration requests to the model|WaitingListGateway|
|Checks whether an entrant has already joined a lottery|WaitingListGateway|
|Handles requests to leave a lottery waiting list|WaitingListGateway|
|Validates required IDs before leaving||
|Delegates waiting list removal requests to the model|WaitingListGateway|
|Forwards success and error callbacks to the view|CampsiteDetailView|

### WaitingListGateway
|Responsibilities|Collaborators|
|---|---|
|Defines the operations for checking waiting list membership|WaitingListController|
|Defines the operations for joining a lottery waiting list|WaitingListController|
|Defines the operations for leaving a lottery waiting list|WaitingListController|
|Allows the controller to work with different waiting list implementations|WaitingListModel|

### WaitingListValidator
|Responsibilities|Collaborators|
|---|---|
|Checks whether the current time is within the lottery registration period||
|Checks whether the entrant has already joined||
|Determines whether an entrant can join based on registration time and membership|WaitingListModel|
|Checks whether the number of entrants is below the configured capacity||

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
|Shows the owner a campsite's cancelled reservations||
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
|Stores account information in Firestore|Firestore|
|Retrieves an existing account using the device ID|Account|
|Creates a new account linked to the device ID|Account, Firestore|
|Checks whether an account exists for the device|Firestore|
|Creates an account automatically if one does not exist|Account|
|Updates account details such as name, email, and phone number|Account, Firestore|
|Deletes an account|Firestore|
|Reports results of account reads and updates|AccountsController|
|Reads the saved notification preference and defaults it to enabled when missing|Account, Firestore|
|Saves a notification preference without changing other account fields|Firestore|

### AccountsController
|Responsibilities|Collaborators|
|---|---|
|Get a list of all accounts|AccountsModel|
|Filter list of accounts by user type||
|Filter accounts for profile image only||
|Retrieves the user device ID using Settings.Secure.ANDROID_ID|Settings.Secure|
|Initializes the user's account when the app launches|AccountsModel|
|Retrieves an existing account using the device ID|AccountsModel|
|Creates a new account if the device is not registered|AccountsModel|
|Gets user by device ID|AccountsModel|
|Delete a certain profile||
|Adds a profile image||
|Delete a certain image on profile||
|Validates name, email, and phone before updating the profile|ProfileValidator|
|Prevents invalid personal information from being saved|ProfileValidator|
|Update details of a profile|AccountsModel|
|Reports updated account information or errors|AccountsModel|
|Validates the account ID before changing notification preferences|Account|
|Requests that the notification preference be saved|AccountsModel|
|Returns the updated account or a save error to the settings screen|Account, SettingsView|

### AccountsView
|Responsibilities|Collaborators|
|---|---|
|Display a list of profiles|AccountsController|
|Display a list of filtered profiles||
|Display all uploaded profile images to admin||
|Display self profile details|Account|
|Displays detail of a profile|Account|
|Show button to update profile||
|Displays editable name, email, and phone number fields|Account|
|Sends updated personal information to the controller|AccountsController|
|Displays validation errors for invalid information|AccountsController|
|Displays saved profile information|Account|
|Displays an entry for account settings|MainActivity|
|Displays an entry for app policy and guidelines|MainActivity|
|Show button to self or admin to delete profile||
|Show button to admin to delete image on profile||

### SettingsView

|Responsibilities|Collaborators|
|---|---|
|Displays the saved notification preference as a toggle|Account|
|Requests notification preference changes|AccountsController|
|Disables the toggle while a save is pending||
|Displays saving feedback and save errors||
|Reports the updated account after a successful save|MainActivity|
|Requests Back navigation to the previous screen|MainActivity|

### PolicyView

|Responsibilities|Collaborators|
|---|---|
|Displays the app policy and guidelines from local string resources||
|Allows the policy and guidelines to be scrolled||
|Requests Back navigation to the previous screen|MainActivity|

### ProfileValidator
|Responsibilities|Collaborators|
|---|---|
|Validates name, email, and phone number|AccountsController|
|Rejects blank names||
|Checks whether an email address has a valid format||
|Checks whether a phone number has a valid format||
|Returns an error message for invalid personal information|AccountsController|
|Allows valid information to proceed to profile updating|AccountsController|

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

### LotteryDrawJob

Planned backend component.

|Responsibilities|Collaborators|
|---|---|
|Runs automatically after registration closes in a trusted backend environment|Backend scheduler and hosting (selection pending)|
|Finds lotteries awaiting a draw and reads eligible waiting list entrants|Firestore, Lottery data, WaitingUser data|
|Randomly selects distinct winners up to the configured limit and randomizes the remaining backup order|Lottery data, WaitingUser data|
|Saves results and draw completion atomically without duplicate draws or offers|Firestore|
|Promotes the next eligible backup after a decline without exceeding the outstanding-offer limit|Firestore, WaitingUser data|
|Requests winner and non-winner notifications after results are saved|NotificationSender|
|Keeps results accessible in the app independently of push delivery|Firestore|

### NotificationSender

Planned backend component.

|Responsibilities|Collaborators|
|---|---|
|Executes notification sending outside the Android application|Trusted backend hosting (selection pending)|
|Validates requests and resolves permitted recipients|Firestore, Account data, Notification data|
|Checks the current notification preference before sending and suppresses push when disabled|Firestore, Account data|
|Sends to registered recipient devices using credentials retained in the trusted backend|Firebase Admin SDK or FCM HTTP v1 API, Firebase Cloud Messaging|
|Records sending outcomes and handles retryable failures without duplicate events|Firestore, Notification data|
|Records available device acknowledgments separately from FCM send acceptance|AppMessagingService, Firestore|

### AppMessagingService

Planned Android component.

|Responsibilities|Collaborators|
|---|---|
|Obtains and refreshes the device's FCM token and links it to the current account|Firebase Messaging SDK, AccountsModel, Account|
|Receives push messages and displays permitted notifications|Firebase Messaging SDK, Android notification APIs|
|Opens the associated destination when a notification is tapped|MainActivity, Notification data|
|Reports available receipt or handling acknowledgments|NotificationsModel|

## Messages

### Message

Planned.

|Responsibilities|Collaborators|
|---|---|
|Holds message content, ID, and timestamp|None (stored values)|
|Identifies sender, recipient, and associated reservation|Account, ReservedUser|

### MessagesModel

Planned.

|Responsibilities|Collaborators|
|---|---|
|Stores messages with sender, recipient, reservation, content, and timestamp|Firestore, Message|
|Observes a reservation conversation in chronological order|Firestore, Message|
|Provides authorized admin message logs with combined sender, recipient, campsite, reservation, and date filters|Firestore, Message, ReservedUser|

### MessagesController

Planned.

|Responsibilities|Collaborators|
|---|---|
|Restricts a conversation to the reservation's associated owner and entrant|Account, ReservationModel, CampsiteModel|
|Rejects empty messages and requests valid message storage|Message, MessagesModel|
|Provides conversation updates and sending errors|MessagesModel, MessagesView|
|Restricts complete message logs to admins and applies combined filters with newest records first|Account, MessagesModel|

### MessagesView

Planned.

|Responsibilities|Collaborators|
|---|---|
|Displays reservation messages with sender and timestamp in chronological order|Message, MessagesController|
|Allows the associated owner and entrant to send messages|Account, MessagesController|
|Displays authorized admin message logs and filter controls|Account, MessagesController|
|Displays loading, empty, and error states and requests Back navigation|MessagesController, MainActivity|

## Administration

### AdminBrowseCampsiteView

Planned.

|Responsibilities|Collaborators|
|---|---|
|Restricts browsing to accounts with admin privileges|Account|
|Displays registered campsites with name, location, owner, occupancy, and rating|CampsiteController, Campsite, AccountsController|
|Opens campsite details and permitted removal controls|MainActivity, CampsiteDetailView|
|Displays loading, empty, and error states|CampsiteController|

### AdminBrowseProfileView

Planned.

|Responsibilities|Collaborators|
|---|---|
|Restricts browsing to accounts with admin privileges|Account|
|Displays profiles with name, email, phone, and optional image|AccountsController, Account, Coil|
|Opens selected profile details and permitted removal controls|AccountsView, MainActivity|
|Displays loading, empty, and error states|AccountsController|

### AdminBrowseImageView

Planned.

|Responsibilities|Collaborators|
|---|---|
|Restricts browsing and removal controls to accounts with admin privileges|Account|
|Displays profile and promotional images with their associated account or campsite and upload date|AccountsModel, CampsiteModel, Coil|
|Displays a selected image at full size and confirms removal|Coil|
|Requests image deletion and reference cleanup without deleting the account or campsite|AccountsModel, CampsiteModel, FirebaseStorage|
|Retains removal metadata including administrator, image identifier, time, and status|Firestore|
|Displays loading, empty, success, and error states|AccountsModel, CampsiteModel|
