
## General Helpers
### FirebaseConnector

|Responsibilities|Collaborators|
|---|---|
|Provides shared document operations for a selected collection instead of repeating them in each model|Firestore, DataHolder|
|Adds documents and reports creation success or failure|Firestore, DataHolder|
|Updates individual fields or multiple fields without replacing the entire document|Firestore, DataHolder|
|Removes a document from the selected collection|Firestore, DataHolder|
|Initializes a snapshot listener and converts documents into model objects|Firestore, ListenerRegistration|
|Resolves HTTPS image URLs and Firebase Storage paths|FirebaseStorage|
|Uploads campsite images under a campsite ID using unique filenames|FirebaseStorage, Android Uri|
|Deletes a selected stored image and treats an already-missing image as a successful retry|FirebaseStorage|
|Reports image retrieval, upload, and removal results through callbacks|FirebaseStorage|

### DataHolder

|Responsibilities|Collaborators|
|---|---|
|Provides a common document ID and name for persisted data objects|None|
|Allows shared document operations to accept different application data objects|FirebaseConnector|

### ObservableModel

|Responsibilities|Collaborators|
|---|---|
|Maintains the collection of registered model observers|ViewObserver|
|Adds observers without registering duplicates|ViewObserver|
|Removes observers when they are no longer needed|ViewObserver|
|Notifies registered observers when model data changes|ViewObserver|

### ViewObserver

|Responsibilities|Collaborators|
|---|---|
|Defines the update operation used to receive model changes|ObservableModel|

### LocalConverter

|Responsibilities|Collaborators|
|---|---|
|Converts selected timestamps using the device time zone|TimeZone|

### PermissionHandlers

|Responsibilities|Collaborators|
|---|---|
|Creates a launcher for requesting location permissions|ActivityResultContracts, ManagedActivityResultLauncher|
|Obtains the device location after permission is granted|FusedLocationProviderClient|
|Creates a launcher for choosing where to save an image|ActivityResultContracts, ManagedActivityResultLauncher|
|Writes a supplied image to the selected device destination|ImageBitmap, ContentResolver|

### QRCodeHandler

|Responsibilities|Collaborators|
|---|---|
|Provides QR generation and scanning rather than displaying campsite details|QRCode, ScannerWithPermissions|
|Generates a QR image containing a resource type and ID|QRCode, ImageBitmap|
|Displays the camera scanner with permission handling|ScannerWithPermissions|
|Reads the scanned resource type and ID and invokes the corresponding navigation callback|MainActivity|
|Planned: rejects malformed, unsupported, or invalid QR payloads with readable feedback|MainActivity, CampsiteController|

### MainActivity

|Responsibilities|Collaborators|
|---|---|
|Initializes the device-identified account when the app starts|AccountsController|
|Stores the current account, including its ID and saved user type|Account|
|Displays account loading, error, and retry states|AccountsController|
|Initializes the campsite, lottery, waiting list, rating, and admin account dependencies|CampsiteModel, CampsiteController, LotteryModel, LotteryController, WaitingListModel, WaitingListController, RatingController, AccountsModel|
|Handles navigation between application screens|NavHostController, CampsiteScreens, GeneralScreen|
|Passes the current account to screens that display role-dependent controls|Account, CampsiteDetailView, AdminCampsiteListView, AdminBrowseProfileView, AdminBrowseImageView|
|Displays the admin menu entry only for the saved admin user type|Account, AdminTestingMenu|
|Connects campsite search, image loading, and selection callbacks to the summary screen|CampsiteSummaryView, CampsiteController|
|Selects the campsite lottery and supplies waiting list actions to campsite details|LotteryController, CampsiteDetailView, WaitingListController|
|Connects QR generation and scanning to application navigation|QRCodeHandler, CampsiteDetailView|
|Checks campsite ownership before opening the editing form|Account, Campsite, CampsiteController|
|Handles navigation after campsite registration, editing, or removal|CampsiteFormView, CampsiteDetailView, NavHostController|
|Connects profile browsing and profile removal to the admin screens|AdminBrowseProfileView, AccountsModel, AccountsController|
|Routes selected image removal to the appropriate controller|AdminImage, AccountsController, CampsiteController|
|Handles navigation to personal information, settings, policy, and rating screens|AccountsView, SettingsView, PolicyView, RatingView|
|Updates the current account after personal information or notification preferences are saved|Account, AccountsView, SettingsView|

### DigitOnlyInputTransformation

|Responsibilities|Collaborators|
|---|---|
|Removes non-digit characters from numeric text input|InputTransformation, TextFieldBuffer|

## Campsites

### Campsite

|Responsibilities|Collaborators|
|---|---|
|Holds the campsite ID and name|DataHolder|
|Holds the location, description, tags, and maximum occupancy|None|
|Holds the campsite coordinates|GeoPoint|
|Holds the owner account ID|None|
|Holds the main image path and promotional image paths|None|
|Holds the booking availability period|Date|
|Holds the nightly price|None|
|Holds rating values and the stored average rating|None|
|Holds rules, policies, and whether rules acknowledgment is required|None|

### CampsiteModel

|Responsibilities|Collaborators|
|---|---|
|Maintains the current campsite list using a Firestore snapshot listener|FirebaseConnector, Campsite, ListenerRegistration|
|Tracks initial loading and database error states|FirebaseConnector|
|Registers a campsite with an assigned ID, owner, coordinates, availability, and other supplied properties|Campsite, FirebaseConnector|
|Updates campsite fields without replacing unrelated stored values|Campsite, CampsiteFormInput, FirebaseConnector|
|Reports registration and update results through callbacks|FirebaseConnector|
|Notifies observers after successful changes|ObservableModel|
|Closes related lottery registration before removing a campsite|Firestore|
|Removes related waiting list entries, lotteries, and the campsite using a batch|Firestore, Campsite|
|Reports confirmed deletion success or failure through callbacks|Firestore|
|Resolves campsite image URLs|FirebaseConnector|
|Verifies that a selected image still belongs to the campsite before removal|Firestore, Campsite|
|Deletes the stored image and clears only matching main or promotional references|FirebaseConnector, FirebaseStorage, Firestore|
|Preserves the campsite and unrelated images during image removal|Campsite, Firestore|
|Stops the campsite snapshot listener when requested|ListenerRegistration|
|Planned: records removal events for notifying the owner and affected entrants|NotificationsModel|

### CampsiteController

|Responsibilities|Collaborators|
|---|---|
|Retrieves campsites and finds a campsite by ID|CampsiteModel, Campsite|
|Validates campsite registration and editing inputs|CampsiteValidator, CampsiteFormInput, CampsiteFormErrors|
|Requests registration of validated campsite information|CampsiteModel, CampsiteFormInput|
|Checks model availability before registration or editing|CampsiteModel|
|Verifies the current account is the campsite owner before allowing edits|Account, Campsite|
|Prevents occupancy reductions and availability changes until reservation-aware validation is available|Campsite|
|Requests updates to validated campsite information|CampsiteModel, CampsiteFormInput|
|Checks the supplied account is an identified administrator before campsite or image removal|Account|
|Delegates campsite and campsite-image removal to the model|CampsiteModel, Campsite|
|Filters campsites using search text, location, dates, and guest count|CampsiteModel, Campsite, UserFilter|
|Matches search text against campsite names and locations|Campsite|
|Checks campsite distance from the supplied device location|Campsite, Location, UserFilter|
|Excludes expired campsite availability when no date range is selected|Campsite, UserFilter|
|Checks selected dates against the campsite booking period|Campsite, UserFilter|
|Checks requested guests against campsite maximum occupancy|Campsite, UserFilter|
|Requests campsite image URLs and forwards results|CampsiteModel|
|Planned: checks existing reservations before accepting capacity or availability changes|ReservationModel, Campsite|

### CampsiteDetailView

|Responsibilities|Collaborators|
|---|---|
|Loads the selected campsite and displays loading, error, or not-found feedback|CampsiteController, CampsiteModel|
|Displays campsite name, location, occupancy, price, rating, rules, policies, and availability|Campsite|
|Loads the owner's account and displays the owner name or stored owner ID|AccountsController, Account, Campsite|
|Resolves and displays a promotional image or the default campsite placeholder|CampsiteController, Campsite|
|Displays the saved campsite location on an interactive map|CampsiteMapView, Campsite|
|Uses the supplied account and campsite owner ID to decide which role controls are displayed|Account, Campsite|
|Supports the existing owner preview used for lottery testing while excluding admins from owner controls|Account|
|Displays owner QR generation and download controls|QRCodeHandler, PermissionHandlers|
|Requests navigation to campsite editing and lottery management|MainActivity|
|Checks whether the current entrant has joined the displayed lottery|WaitingListController, Account, Lottery|
|Allows entrants to join during the lottery registration period|WaitingListController, Account, Lottery|
|Shows joined state and prevents duplicate registration actions|WaitingListController|
|Confirms waiting list departure and reports joining or leaving errors|WaitingListController|
|Displays rating access only when the entrant has a qualifying completed stay|RatingView, RatingController, Account|
|Displays campsite removal controls only for an administrator|Account|
|Confirms campsite removal and displays pending or failure feedback|CampsiteController|
|Returns to browsing only after confirmed removal|MainActivity|
|Requests Back navigation to the previous screen|MainActivity|
|Planned: displays the owner's reservation summary and booked dates|ReservationController, ReservationView|

### CampsiteFormView

|Responsibilities|Collaborators|
|---|---|
|Displays the campsite registration or editing form|Campsite|
|Collects name, location, description, occupancy, price, tags, rules, and acknowledgment preference|CampsiteFormInput|
|Prefills existing campsite information when editing|Campsite|
|Validates form inputs and displays field-specific errors|CampsiteController, CampsiteFormErrors|
|Moves to the location and availability step|CampsiteLocationView|
|Submits campsite registration or editing requests|CampsiteController, CampsiteFormInput|
|Displays submission results and requests Back or completion navigation|CampsiteController, MainActivity|

### CampsiteLocationView

|Responsibilities|Collaborators|
|---|---|
|Collects campsite latitude and longitude|GeoPoint|
|Prefills saved coordinates and booking dates when editing|Campsite|
|Opens the campsite availability calendar|CampsiteAvailabilityView|
|Displays the selected booking period|Date|
|Allows selection of up to five campsite photos and clearing of the local selection|Android Photo Picker|
|Checks coordinates and dates before enabling publishing or saving|GeoPoint, Date|
|Returns coordinates and booking dates to the parent form|CampsiteFormView|
|Planned: passes selected photo URIs to the image upload operation|CampsiteFormView, FirebaseConnector|

### CampsiteAvailabilityView

|Responsibilities|Collaborators|
|---|---|
|Displays a calendar for selecting campsite availability|Material 3 DatePicker|
|Prefills existing booking dates|CampsiteLocationView|
|Checks the selected end date follows the start date|Date|
|Returns the selected booking period when saved|CampsiteLocationView|
|Allows the calendar to be dismissed without saving|CampsiteLocationView|

### CampsiteValidator

|Responsibilities|Collaborators|
|---|---|
|Validates campsite registration and editing inputs|CampsiteFormInput|
|Checks campsite name and location are not blank|CampsiteFormInput|
|Checks maximum occupancy is a positive whole number|CampsiteFormInput|
|Checks nightly price is a non-negative number|CampsiteFormInput|
|Returns field-specific validation errors|CampsiteFormErrors|

### CampsiteFormInput

|Responsibilities|Collaborators|
|---|---|
|Holds the editable campsite name, location, description, occupancy, and price inputs|None|
|Holds tags, rules, and the rules acknowledgment preference|None|

### CampsiteFormErrors

|Responsibilities|Collaborators|
|---|---|
|Holds validation messages for campsite name, location, occupancy, and price|None|
|Indicates whether any field contains a validation error|None|

### CampsiteSummaryView

|Responsibilities|Collaborators|
|---|---|
|Displays campsite summary information and search results|Campsite|
|Retains search text and filter values when returning from details|UserFilter|
|Requests filtered campsite results using the supplied search callback|CampsiteController, UserFilter|
|Opens and displays the filter controls|UserFilterManager|
|Supplies the location provider to location filtering|FusedLocationProviderClient, UserFilterManager|
|Displays campsite images using the supplied image callback|CampsiteController, Coil|
|Requests campsite details when a campsite is selected|MainActivity|
|Displays search, filter, and empty-result feedback|UserFilterManager|
|Provides the existing owner/entrant preview toggle for testing|MainActivity|
|Planned: restricts the owner's campsite list to listings associated with the current account|Account, CampsiteController|

### CampsiteMapView

|Responsibilities|Collaborators|
|---|---|
|Requests a map URL from the saved campsite coordinates|CampsiteMapLocation, GeoPoint|
|Displays an OpenStreetMap with a campsite marker|WebView, OpenStreetMap|
|Allows map zooming and panning|WebView|
|Displays a message when coordinates are unavailable|CampsiteMapLocation|
|Displays connection feedback when map loading fails|WebViewClient|
|Releases the browser when the map leaves the screen|WebView|

### CampsiteMapLocation

|Responsibilities|Collaborators|
|---|---|
|Validates latitude and longitude and rejects the legacy zero-coordinate placeholder|None|
|Builds the OpenStreetMap URL with marker coordinates and surrounding bounds|None|
|Formats coordinates consistently across device locales|Locale|

## Ratings

### CampsiteRating

|Responsibilities|Collaborators|
|---|---|
|Holds the qualifying reservation ID|None|
|Holds the selected or previously saved score|None|
|Holds an optional written review|None|

### RatingGateway

|Responsibilities|Collaborators|
|---|---|
|Defines the operation for loading rating eligibility and an existing rating|CampsiteRating|
|Defines the operation for submitting or replacing a rating|CampsiteRating|
|Allows rating storage implementations to be substituted without changing the controller|RatingController, RatingModel|

### RatingValidator

|Responsibilities|Collaborators|
|---|---|
|Checks a reservation belongs to the requested account and campsite|ReservedUser|
|Checks that a non-cancelled reservation has valid dates and has ended|ReservedUser|
|Checks submitted rating values are between 1 and 5|None|
|Calculates rating values when adding a first rating or replacing a previous contribution|None|

### RatingModel

|Responsibilities|Collaborators|
|---|---|
|Implements rating storage operations|RatingGateway|
|Reads reservations and finds a qualifying completed stay|Firestore, ReservedUser, RatingValidator|
|Loads the entrant's existing score and review|Firestore, CampsiteRating|
|Rechecks stored account type and completed-stay eligibility before saving|Firestore, RatingValidator, ReservedUser|
|Stores one rating per entrant per campsite|Firestore, CampsiteRating|
|Replaces the entrant's previous rating contribution|RatingValidator|
|Updates rating values and the campsite average in the same transaction|Firestore, RatingValidator|
|Reports loading and saving results through callbacks|RatingGateway|

### RatingController

|Responsibilities|Collaborators|
|---|---|
|Checks the current account is an identified entrant|Account|
|Validates campsite, account, and reservation IDs|CampsiteRating|
|Validates the score and trims the optional review|CampsiteRating|
|Requests eligibility and existing rating information|RatingGateway|
|Submits the entrant's rating and forwards results to the view|RatingGateway, CampsiteRating|

### RatingView

|Responsibilities|Collaborators|
|---|---|
|Offers rating access only after a qualifying completed stay|RatingController, Account|
|Displays the campsite name|Campsite|
|Loads the entrant's existing score and review|RatingController, CampsiteRating|
|Collects a score from 1 to 5 and an optional written review|CampsiteRating|
|Preserves entered values during screen recreation|SavedState|
|Displays eligibility, loading, saving, and error feedback|RatingController|
|Allows failed eligibility checks to be retried|RatingController|
|Requests Back navigation after saving or when Back is pressed|MainActivity|

## Filters

### UserFilter

|Responsibilities|Collaborators|
|---|---|
|Holds the search string|None|
|Holds the optional device location and distance limit|Location|
|Holds the optional selected date range|Date|
|Holds the requested guest count|None|
|Resets filters, including clearing selected dates|None|

### UserFilterManager

|Responsibilities|Collaborators|
|---|---|
|Displays and updates location, date, and guest filters|UserFilter|
|Requests location permission and obtains device location|PermissionHandlers, FusedLocationProviderClient|
|Converts confirmed date selections to the device time zone|LocalConverter|
|Leaves dates unset until the user confirms a date range|UserFilter|
|Restricts guest input to digits|DigitOnlyInputTransformation|
|Displays invalid guest-count feedback|UserFilter|
|Resets filter inputs and selected dates|UserFilter|

## Lottery

### Lottery

|Responsibilities|Collaborators|
|---|---|
|Holds the lottery ID and name|DataHolder|
|Holds the associated campsite ID|None|
|Holds registration start and end timestamps|None|
|Holds booking start and end timestamps|None|
|Holds the configured number of winners|None|
|Holds the optional waiting list capacity and current entrant count|None|
|Planned: holds participating campsite IDs for a multiple-campsite lottery|None|
|Planned: holds draw completion and result information|None|

### LotteryModel

|Responsibilities|Collaborators|
|---|---|
|Maintains the lottery list using a Firestore snapshot listener|FirebaseConnector, Lottery|
|Creates a lottery associated with a campsite|Lottery, FirebaseConnector|
|Validates required information, registration timing, booking timing, and overlapping booking periods|LotteryValidator, Lottery|
|Initializes the entrant count when creating a lottery|Lottery|
|Updates registration dates, booking dates, winner count, capacity, and lottery details|Lottery, Firestore|
|Checks restrictions on changes after registration begins|LotteryValidator, LotteryCapacityValidator|
|Updates selected fields without overwriting the current entrant count|Firestore|
|Reports creation and update results through callbacks|FirebaseConnector, Firestore|
|Planned: stores the participating campsite links for a shared lottery|Firestore, Campsite|

### LotteryController

|Responsibilities|Collaborators|
|---|---|
|Requests lottery creation and forwards operation results|LotteryModel|
|Finds a lottery by campsite ID or lottery ID|LotteryModel, Lottery|
|Requests updates to registration and booking periods|LotteryModel|
|Requests changes to winner count and waiting list capacity|LotteryModel|
|Requests validated lottery detail updates|LotteryModel|
|Planned: verifies the current account owns the participating campsites before lottery changes|Account, CampsiteModel|
|Planned: requests stored draw results without performing scheduled draws inside the Android controller|LotteryModel|

### LotteryView

|Responsibilities|Collaborators|
|---|---|
|Displays lottery creation, details, and editing screens|LotteryController, Lottery|
|Collects lottery name, registration dates, booking dates, winner count, and optional capacity|LotteryController|
|Displays validation errors and save feedback|LotteryController|
|Displays current entrant count and configured capacity|Lottery|
|Restricts editing controls according to the registration period|Lottery|
|Requests navigation after creation, editing, or Back actions|MainActivity|
|Planned: displays owner-only controls using the current account and campsite ownership|Account, Campsite|
|Planned: displays the lottery waiting list and stored draw results|WaitingListController, LotteryController|
|Planned: allows selection of multiple owned campsites for a shared lottery|CampsiteController, Account|
|Planned: opens notification composition for selected lottery entrants|NotificationsView|

### LotteryValidator

|Responsibilities|Collaborators|
|---|---|
|Checks a campsite ID is supplied|None|
|Checks registration start and end timestamps are ordered correctly|None|
|Checks booking start and end timestamps are ordered correctly|None|
|Checks booking periods do not overlap another lottery for the same campsite|None|
|Checks registration ends before booking begins|None|
|Checks whether registration has started before allowing restricted edits|None|
|Checks registration starts in the future|None|
|Checks the winner count is positive|None|

### LotteryCapacityValidator

|Responsibilities|Collaborators|
|---|---|
|Checks capacity is positive when a limit is supplied|None|
|Checks capacity changes against whether registration has started|None|
|Rejects decreasing or removing an existing capacity after registration begins|None|

### LotteryDrawScheduler (Planned)

|Responsibilities|Collaborators|
|---|---|
|Runs periodic draw checks in a trusted Firebase backend rather than relying on an open Android app|Cloud Scheduler, Cloud Functions for Firebase|
|Finds undrawn lotteries whose registration periods have ended|Firestore|
|Requests a draw for each eligible lottery|LotteryDrawService|
|Allows repeated scheduler invocations without creating duplicate completed draws|LotteryDrawService|

### LotteryDrawService (Planned)

|Responsibilities|Collaborators|
|---|---|
|Runs draw logic inside the trusted backend|Cloud Functions for Firebase, Firebase Admin SDK|
|Reads lottery configuration and eligible waiting list entries|Firestore, Lottery, WaitingUser|
|Randomly selects distinct winners up to the configured limit|Lottery, WaitingUser|
|Randomizes the remaining eligible entrants into a backup order|WaitingUser|
|Stores results and draw completion atomically to prevent duplicate draws|Firestore|
|Creates a reservation opportunity for each selected winner|ReservationModel|
|Promotes the next eligible backup after a winner declines without exceeding the winner limit|Firestore, ReservationModel|
|Records winner and non-winner notification requests|NotificationsModel|
|Leaves stored results available in the app when push notifications are disabled|Firestore|

## WaitingList

### WaitingUser

|Responsibilities|Collaborators|
|---|---|
|Holds the waiting list registration ID|DataHolder|
|Holds the lottery ID and entrant account ID|None|
|Holds the join timestamp|None|
|Planned: holds the draw outcome, offer status, and backup position|None|

### WaitingListGateway

|Responsibilities|Collaborators|
|---|---|
|Defines operations for checking waiting list membership|WaitingListController|
|Defines operations for joining and leaving a waiting list|WaitingListController|
|Allows waiting list storage implementations to be substituted|WaitingListModel|

### WaitingListModel

|Responsibilities|Collaborators|
|---|---|
|Implements waiting list operations|WaitingListGateway|
|Creates a consistent registration ID from lottery and account IDs|None|
|Checks existing waiting list membership|Firestore|
|Verifies the lottery exists and registration is open|Firestore, WaitingListValidator|
|Verifies the account exists and is not pending deletion|Firestore|
|Checks capacity and prevents duplicate registration|Firestore, WaitingListValidator|
|Creates a timestamped waiting list entry and increments entrant count in the same transaction|Firestore, WaitingUser|
|Removes an entry and decrements entrant count in the same transaction|Firestore|
|Prevents departure when the stored drawCompleted flag is true|Firestore|
|Reports operation results through callbacks|WaitingListGateway|
|Planned: retrieves waiting list members and draw statuses for an authorized owner|Firestore, WaitingUser|

### WaitingListController

|Responsibilities|Collaborators|
|---|---|
|Validates required lottery and account IDs|None|
|Requests waiting list membership checks|WaitingListGateway|
|Delegates waiting list joining and departure|WaitingListGateway|
|Forwards successful results and errors to the requesting screen|WaitingListGateway|
|Planned: verifies lottery ownership before returning an owner's entrant list|Account, LotteryModel|
|Planned: requests entrant details and draw statuses for an owner|WaitingListGateway, AccountsModel|

### WaitingListValidator

|Responsibilities|Collaborators|
|---|---|
|Checks whether the current time is within the registration period|None|
|Checks whether an entrant has already joined|None|
|Determines whether registration is allowed from time and membership information|None|
|Checks whether entrant count is below a configured capacity|None|

## ReservationList

### ReservedUser

|Responsibilities|Collaborators|
|---|---|
|Holds the reservation document ID|DataHolder|
|Holds the entrant account ID and campsite ID|None|
|Holds the booked start and end dates|Date|
|Holds whether the reservation is cancelled|None|
|Planned: holds lottery opportunity, guest count, and price information|None|
|Planned: holds cancellation or rejection details and refund status|None|
|Planned: holds the rules acknowledgment timestamp and applicable rules version|None|

### ReservationModel (Planned)

|Responsibilities|Collaborators|
|---|---|
|Stores and retrieves reservation records|Firestore, ReservedUser|
|Loads active, past, and cancelled reservations for an account or campsite|Firestore, ReservedUser|
|Calculates available dates from campsite availability and confirmed reservations|Campsite, ReservedUser|
|Verifies the selected entrant has an unused winning opportunity|Firestore|
|Creates a reservation and consumes the opportunity in the same transaction|Firestore, ReservedUser|
|Prevents duplicate confirmation and conflicting bookings|Firestore|
|Stores the required rules acknowledgment with the reservation|Firestore, ReservedUser|
|Cancels or rejects reservations while retaining their history|Firestore, ReservedUser|
|Releases dates held by cancelled or rejected reservations|Firestore|
|Records confirmation, cancellation, and rejection notification requests|NotificationsModel|

### ReservationController (Planned)

|Responsibilities|Collaborators|
|---|---|
|Checks the current account can view or change the requested reservation|Account, AccountsModel, CampsiteModel|
|Loads an entrant's reservations or an owner's campsite reservations|ReservationModel|
|Classifies reservations as active, past, or cancelled|ReservedUser|
|Validates selected campsite, dates, guest count, and winning opportunity|ReservationModel, Campsite, ReservedUser|
|Requires acknowledgment when the campsite's rules require it|Campsite, ReservedUser|
|Requests reservation confirmation and forwards results|ReservationModel|
|Confirms a winner's decline and releases the opportunity|ReservationModel, LotteryDrawService|
|Checks cancellation or rejection is allowed before the stay begins|ReservedUser|
|Requests cancellation or owner rejection and forwards results|ReservationModel|
|Generates reservation and cancellation CSV content|ReservedUser, Campsite|
|Reports validation and storage errors to the view|ReservationView|

### ReservationView (Planned)

|Responsibilities|Collaborators|
|---|---|
|Displays active, past, and cancelled reservations for the current entrant or campsite owner|ReservationController, Account|
|Displays reservation details, guest count, price, and booking status|ReservedUser, Campsite|
|Displays the owner's booking calendar and booked dates|ReservationController|
|Allows a lottery winner to select an eligible campsite and available dates|ReservationController, Campsite|
|Displays rules and requires acknowledgment before confirmation when applicable|Campsite, ReservationController|
|Displays confirmation or decline actions for a winning opportunity|ReservationController|
|Displays cancellation policy and confirms cancellation or owner rejection|Campsite, ReservationController|
|Displays cancellation reason, responsible account, timestamp, and refund status|ReservedUser|
|Displays reservation confirmation even when push notifications are disabled|ReservedUser|
|Saves generated reservation or cancellation CSV content to the selected destination|ReservationController, Android Storage Access Framework|
|Opens a conversation for the selected reservation|MessagesView|
|Displays loading, empty, success, and error states|ReservationController|

## Accounts

### Account

|Responsibilities|Collaborators|
|---|---|
|Holds the device identifier used as the account document ID|DataHolder|
|Holds the name, email, and phone number|None|
|Holds the current stored user type|None|
|Holds the saved notification preference|None|
|Holds the optional profile image path|None|
|Planned: holds available roles and owner privilege status|None|

### AccountsModel

|Responsibilities|Collaborators|
|---|---|
|Reads and stores account information in the accounts collection|Firestore, Account|
|Retrieves an account by device ID without automatically creating a replacement|Firestore, Account|
|Creates a device-linked entrant account when none exists|Firestore, Account|
|Updates personal information while preserving unrelated fields|Firestore, Account|
|Reads notification preferences and defaults missing preferences to enabled|Firestore, Account|
|Saves a notification preference without replacing other account fields|Firestore|
|Observes all profiles and returns a removable snapshot listener|Firestore, Account, ListenerRegistration|
|Marks a profile as pending deletion before cleanup|Firestore|
|Removes the profile's waiting list entries and updates affected lottery entrant counts|Firestore|
|Cancels active reservations while preserving past reservation history|Firestore|
|Records the administrator and cancellation details on affected reservations|Firestore|
|Deletes the profile after related cleanup succeeds|Firestore|
|Checks the selected profile image still matches the saved reference|Firestore, Account|
|Deletes the stored profile image and clears its reference without clearing a newer image|FirebaseConnector, FirebaseStorage, Firestore|
|Reports account, preference, deletion, and image operation results through callbacks|Firestore|
|Planned: records owner notifications after profile-related reservation cancellation|NotificationsModel|
|Planned: stores role membership and owner privilege changes|Firestore, Account|
|Planned: stores profile image uploads and their references|FirebaseConnector, FirebaseStorage, Account|

### AccountsController

|Responsibilities|Collaborators|
|---|---|
|Retrieves the device identifier|Settings.Secure|
|Initializes the current device account without a username or password|AccountsModel, Account|
|Retrieves an account by its validated device ID|AccountsModel|
|Validates personal information before saving changes|ProfileValidator, Account|
|Requests profile updates and returns the updated account|AccountsModel, Account|
|Validates the account ID before saving notification preferences|Account|
|Requests preference changes and returns the updated account or error|AccountsModel, Account|
|Checks the current account is an identified admin before profile or image removal|Account|
|Validates the target profile ID before deletion|Account|
|Delegates profile deletion and profile-image removal|AccountsModel, Account|
|Planned: handles self-profile deletion and warns about active reservations|AccountsModel, ReservationModel, Account|
|Planned: handles profile image upload requests|AccountsModel|
|Planned: verifies admin authority before requesting owner privilege removal|Account, AccountsModel, ModerationModel|

### AccountsView

|Responsibilities|Collaborators|
|---|---|
|Displays the current account overview and personal information|Account|
|Displays entries for personal information, settings, and policy|MainActivity|
|Collects editable name, email, and phone number|Account|
|Submits personal information changes|AccountsController|
|Displays validation, saving, and saved-profile feedback|AccountsController|
|Reports an updated account to the navigation host|MainActivity, Account|
|Requests Back navigation|MainActivity|
|Planned: provides profile image upload controls|AccountsController, Android Photo Picker|
|Planned: confirms self-profile deletion and warns about active reservations|AccountsController, ReservationController|
|Planned: provides access to available role interfaces without replacing the account|RoleController|

### ProfileValidator

|Responsibilities|Collaborators|
|---|---|
|Checks the name is not blank|None|
|Checks email address format|None|
|Checks phone number format|None|
|Returns a validation error or indicates the information is valid|None|

### SettingsView

|Responsibilities|Collaborators|
|---|---|
|Displays the saved notification preference as a toggle|Account|
|Requests notification preference changes|AccountsController|
|Disables further changes while a save is pending|None|
|Displays saving feedback and errors|AccountsController|
|Reports the updated account after a successful save|MainActivity, Account|
|Requests Back navigation|MainActivity|

### PolicyView

|Responsibilities|Collaborators|
|---|---|
|Displays the app policy and guidelines|Android String Resources|
|Allows the policy content to scroll|Compose ScrollState|
|Requests Back navigation|MainActivity|

### RoleController (Planned)

|Responsibilities|Collaborators|
|---|---|
|Reads the roles available to the current account|Account, AccountsModel|
|Changes the displayed role interface while preserving account identity and admin privileges|Account, MainActivity|
|Rejects selection of a role the account does not hold|Account|
|Checks ownership and role requirements for protected actions|Account, Campsite|
|Uses authenticated identity and stored privileges for backend authorization|Firebase Authentication, Firestore Security Rules|
|Reports role-loading or role-switching failures|AccountsView|

## Administration

### AdminTestingMenu

|Responsibilities|Collaborators|
|---|---|
|Displays navigation options for campsite, profile, and image browsing|MainActivity|
|Invokes the selected browsing navigation callback|MainActivity|
|Requests navigation to the previous screen|MainActivity|

### AdminCampsiteListView

|Responsibilities|Collaborators|
|---|---|
|Checks the supplied current account is an identified admin|Account|
|Displays the supplied campsite list|Campsite|
|Displays campsite name, location, owner ID, maximum occupancy, and rating|Campsite|
|Displays campsite images or a placeholder using the supplied image callback|CampsiteController, Coil|
|Displays loading, error, and empty-list feedback|CampsiteModel|
|Requests navigation to selected campsite details|MainActivity|
|Requests Back navigation|MainActivity|

### AdminBrowseProfileView

|Responsibilities|Collaborators|
|---|---|
|Checks the supplied current account is an identified admin|Account|
|Observes registered profiles and releases the listener when leaving|AccountsModel, ListenerRegistration|
|Displays profile name, email, phone number, user type, and image|Account, Coil|
|Loads a selected profile by ID before displaying its details|AccountsController|
|Displays loading, empty, error, and missing-profile feedback|AccountsModel, AccountsController|
|Confirms profile removal before submitting the request|AccountsController, Account|
|Displays removal progress and errors and prevents repeated actions while pending|AccountsController|
|Returns to browsing only after confirmed removal|MainActivity|
|Planned: filters owner profiles and confirms privilege removal with a recorded reason|AccountsController, ModerationModel|

### AdminImage

|Responsibilities|Collaborators|
|---|---|
|Holds the parent record ID and display name|None|
|Holds the selected image path|None|
|Identifies whether the parent is a profile or campsite|None|
|Planned: holds image identity and upload-date metadata for moderation browsing|None|

### AdminBrowseImageView

|Responsibilities|Collaborators|
|---|---|
|Checks the supplied current account is an identified admin|Account|
|Observes profile image references and releases the profile listener when leaving|AccountsModel, ListenerRegistration|
|Reads main and promotional campsite image references|CampsiteModel, Campsite|
|Removes duplicate paths for the same campsite before building the image list|Campsite|
|Builds image records associated with their parent profile or campsite|AdminImage, Account, Campsite|
|Passes images, loading states, errors, and operation callbacks to the browser|AdminImageBrowser|

### AdminImageBrowser

|Responsibilities|Collaborators|
|---|---|
|Checks the current account is an identified admin|Account|
|Displays image thumbnails and associated parent information|AdminImage, StorageImage|
|Displays a larger preview of the selected image|AdminImage, StorageImage|
|Confirms image removal before invoking the supplied callback|AdminImage, MainActivity|
|Displays removal progress and errors without directly accessing Firebase|None|
|Clears selection after successful removal|None|
|Handles Back navigation between preview, image list, and the previous screen|MainActivity|
|Planned: displays upload dates and stored moderation outcomes|AdminImage, ModerationModel|

### StorageImage

|Responsibilities|Collaborators|
|---|---|
|Resolves an image path using the supplied asynchronous loader|CampsiteController|
|Displays the resolved image|Coil|
|Displays loading and missing-image feedback|None|
|Ignores image callbacks after the component leaves the screen|Compose DisposableEffect|

### ModerationRecord (Planned)

|Responsibilities|Collaborators|
|---|---|
|Holds the moderation action ID and target type and ID|None|
|Holds the responsible administrator ID|None|
|Holds the reason, timestamp, and action status|None|

### ModerationModel (Planned)

|Responsibilities|Collaborators|
|---|---|
|Stores image-removal and owner-privilege moderation records|Firestore, ModerationRecord|
|Records administrator, target, reason, timestamp, and outcome|Firestore, ModerationRecord|
|Removes owner privileges without erasing reservation or lottery history|Firestore, Account|
|Hides moderated owners' listings and prevents new lottery registrations or bookings|Firestore|
|Retrieves moderation history for authorized administrators|Firestore, ModerationRecord|

## Notifications (Planned)

### Notification

|Responsibilities|Collaborators|
|---|---|
|Holds the notification ID, sender, and intended recipients|None|
|Holds message content, event type, and timestamp|None|
|Holds associated campsite, lottery, or reservation identifiers|None|
|Holds per-recipient processing and delivery-status information|None|

### NotificationsModel

|Responsibilities|Collaborators|
|---|---|
|Stores notification requests and notification history|Firestore, Notification|
|Records lottery results, reservation changes, and removal notification events|Firestore, Notification|
|Retrieves notifications sent by a specified owner|Firestore, Notification|
|Retrieves notification records for authorized admin review|Firestore, Notification|
|Stores processing results without treating a queued request as confirmed delivery|Firestore, Notification|

### NotificationsController

|Responsibilities|Collaborators|
|---|---|
|Checks the owner can send notifications for the selected lottery|Account, LotteryModel, CampsiteModel|
|Validates non-empty content and at least one recipient|Notification|
|Loads eligible recipients from the selected waiting list|WaitingListModel|
|Requests notification creation and forwards results|NotificationsModel|
|Loads an owner's sent notifications|NotificationsModel, Account|
|Checks admin authority before loading complete notification logs|Account|
|Filters notification logs by sender, recipient, date, or status|Notification|
|Requests notification details and recipient outcomes|NotificationsModel|

### NotificationsView

|Responsibilities|Collaborators|
|---|---|
|Allows an owner to compose a notification for selected or all waiting list entrants|NotificationsController|
|Displays validation and submission results|NotificationsController|
|Displays the owner's sent notifications with recipient and status details|NotificationsController, Notification|
|Displays admin notification logs and filter controls|NotificationsController, Account|
|Displays received event details and requests relevant navigation|Notification, MainActivity|
|Displays loading, empty, and error states|NotificationsController|

### NotificationSender

|Responsibilities|Collaborators|
|---|---|
|Processes notification requests in a trusted Firebase backend|Cloud Functions for Firebase, Firebase Admin SDK|
|Loads the recipient's current notification preference and device registration tokens|Firestore|
|Skips push sending when the recipient has opted out|Account|
|Sends eligible requests to the Firebase Cloud Messaging backend|Firebase Admin SDK, Firebase Cloud Messaging|
|Prevents duplicate processing of the same notification request|Firestore, Notification|
|Records skipped, accepted, and failed send outcomes without claiming acceptance proves device delivery|NotificationsModel|
|Keeps server credentials outside the Android application|Cloud Functions for Firebase|

### AppMessagingService

|Responsibilities|Collaborators|
|---|---|
|Receives messages on the Android device through Firebase Cloud Messaging|FirebaseMessagingService|
|Registers and refreshes the device token associated with the current account|Firebase Messaging, AccountsModel, Account|
|Checks notification permission and current preference before displaying app-handled notifications|Account, Android Notification Permission|
|Displays supported notifications on the device|NotificationManager|
|Opens the associated campsite, lottery, or reservation when selected|MainActivity, PendingIntent|

## Messages (Planned)

### Message

|Responsibilities|Collaborators|
|---|---|
|Holds the message ID, sender ID, and recipient ID|None|
|Holds the associated reservation and campsite IDs|None|
|Holds message content and timestamp|None|

### MessagesModel

|Responsibilities|Collaborators|
|---|---|
|Stores reservation-related messages|Firestore, Message|
|Observes messages for a conversation in chronological order|Firestore, Message, ListenerRegistration|
|Retrieves complete message records for authorized admin review|Firestore, Message|

### MessagesController

|Responsibilities|Collaborators|
|---|---|
|Verifies the sender is the owner or entrant associated with the reservation|Account, ReservationModel, CampsiteModel|
|Rejects empty message content|Message|
|Requests message storage and forwards results|MessagesModel|
|Loads conversations for their authorized participants|MessagesModel, Account|
|Checks admin authority before loading complete message logs|Account|
|Filters admin logs by sender, recipient, campsite, reservation, or date|Message|

### MessagesView

|Responsibilities|Collaborators|
|---|---|
|Displays reservation conversations with sender and timestamp|MessagesController, Message|
|Allows authorized participants to compose and send messages|MessagesController|
|Displays admin message logs in reverse chronological order|MessagesController, Account|
|Provides combined message filters and full-message details|MessagesController, Message|
|Displays loading, empty, sending, and error feedback|MessagesController|