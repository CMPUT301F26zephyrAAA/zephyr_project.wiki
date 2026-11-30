## General Helpers

### FirebaseConnector

|Responsibilities|Collaborators|
|---|---|
|Selects a Firestore collection for a model and exposes its collection reference.|FirebaseFirestore, CollectionReference|
|Attaches a snapshot listener, decodes documents with the model's mapper, reports errors and returns a removable registration.|Firestore, ListenerRegistration, model callbacks|
|Resolves an image reference or deletes a stored image on request.|Firebase Storage|

### DataHolder

|Responsibilities|Collaborators|
|---|---|
|Supplies the common ID and name used by persisted domain objects.|Account, Campsite, Lottery, WaitingUser|

### LocalConverter

|Responsibilities|Collaborators|
|---|---|
|Converts selected timestamps using the device time zone|TimeZone|

### PermissionHandlers

|Responsibilities|Collabora tors|
|---|---|
|Creates a launcher for requesting location permissions|ActivityResultContracts, ManagedActivityResultLauncher|
|Obtains the device location after permission is granted|FusedLocationProviderClient|
|Creates a launcher for choosing where to save an image|ActivityResultContracts, ManagedActivityResultLauncher|
|Writes a supplied image to the selected device destination|ImageBitmap, ContentResolver|
|Reports a successful QR export only after the PNG encoder writes to the chosen destination.|ContentResolver, ImageBitmap, writeQrExport|

### QRCodeHandler

|Responsibilities|Collaborators|
|---|---|
|Encodes a resource type and numeric ID into a QR bitmap with a quiet margin so the exported image can be scanned.|QRCode, ImageBitmap|

### CampsiteQrScanner

|Responsibilities|Collaborators|
|---|---|
|Requests camera permission, reads a QR payload and reports an unsupported or malformed campsite code.|Android camera permission, Scanner, scannedCampsiteId|
|Opens the scanned campsite in the entrant flow after decoding its ID.|NavController, openScannedCampsite|

### MainActivity

|Responsibilities|Collaborators|
|---|---|
|Initializes the signed-in profile, refreshes admin access and supplies app state to navigation.|AccountsController, Account, CampsitesNavigation|
|Applies the saved accessibility setting and handles incoming lottery-win notification intents at launch or while running.|AccessibilityModel, ZephyrCampsitesTheme, LotteryWinDestination|

### CampsitesNavigation

|Responsibilities|Collaborators|
|---|---|
|Chooses the role graph, passes the current account to role menus and connects detail screens to their actions and Back destinations.|Account, RoleSelectionMenu, RoleHomeMenu, NavHostController|
|Connects entrant browsing and trips, owner management and administrator routes to their controllers.|CampsiteController, LotteryController, MyTripsNavigation, adminNavigation|

### DigitOnlyInputTransformation

|Responsibilities|Collaborators|
|---|---|
|Removes non-digit characters from numeric text input|InputTransformation, TextFieldBuffer|

### Firestore and Storage rules

|Responsibilities|Collaborators|
|---|---|
|Authorize signed-in profile changes and validate waitlist membership and entrant-count updates together.|Firebase Authentication, Firestore accounts, lotteries and waitlist entries|
|Allow reservation chat access for the saved participants and validate message and read-receipt writes against the conversation.|Firebase Authentication, Firestore reservation, campsite and reservationChat documents|
|Check the profile account or campsite owner before allowing protected image writes. Enforce the JPEG type and size limit on profile uploads.|Firebase Authentication, Firebase Storage, Firestore ownership and revocation records|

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
|Stores rules and policies and supplies their display text for current and legacy listings|None|
|Stores compressed campsite images and their recorded upload dates alongside older image references.|Date|

### CampsiteModel

|Responsibilities|Collaborators|
|---|---|
|Maintains the campsite list, loading state and errors and releases its listener when finished.|FirebaseConnector, Campsite, ListenerRegistration|
|Registers the campsite and persists its owner, map pin, availability, rules and compressed images.|Campsite, GeoPoint, Firestore|
|Saves edited fields and requests server checks when an edit can affect existing reservations.|CampsiteFormInput, Firestore, saveCampsiteDetails|
|Retrieves occupied campsite IDs for a requested stay and submits authorized campsite removal.|listOccupiedCampsites, removeRegisteredCampsite|
|Resolves image references and supports removal of selected images.|Campsite, FirebaseConnector, Firestore|

### CampsiteController

|Responsibilities|Collaborators|
|---|---|
|Validates registration and edit inputs and checks the acting account owns the campsite before editing.|CampsiteValidator, CampsiteFormInput, CampsiteFormErrors, Account, CampsiteModel|
|Matches name, location, dates and guest count and combines matching campsites with occupied-site results for a date search.|UserFilter, Location, Campsite, CampsiteModel|
|Requests campsite and image changes and forwards success or errors to the screen.|Account, CampsiteModel|

### campsiteAvailability.js

|Responsibilities|Collaborators|
|---|---|
|Returns the IDs of campsites with reservations overlapping the requested stay.|listOccupiedCampsites, Firebase Authentication, Firestore|
|Checks the caller's ownership and existing reservations before committing a capacity or availability change.|saveCampsiteDetails, Firebase Authentication, Firestore transaction|

### CampsiteDetailView

|Responsibilities|Collaborators|
|---|---|
|Displays the selected site's details, price, rules, photos and map. Resolves the owner's display name and shows “Not Provided” if unavailable.|CampsiteController, Campsite, AccountsController, CampsiteMapView|
|Uses the active role and actual ownership to expose editing, lottery management and owner booking information.|Account, Campsite, OwnerBookingSummary, navigation callbacks|
|Shows lottery entry, departure and reservation-offer actions for the current entrant.|LotteryController, WaitingListController, ReservationOfferController|
|Shows campsite reviews and the actions available to an eligible entrant.|CampsiteReviews, RatingController, Account|
|Creates and exports the campsite QR image and confirms administrator removal before returning to browsing.|QRCodeHandler, PermissionHandlers, CampsiteController, navigation callbacks|

### CampsiteFormView

|Responsibilities|Collaborators|
|---|---|
|Collects listing details, nightly price, rules and policies. Prefills them on edit and displays field errors.|Campsite, CampsiteFormInput, CampsiteController, CampsiteFormErrors|
|Carries the draft between details and location steps and submits the confirmed pin, dates and selected images.|CampsiteLocationView, CampsiteController|

### CampsiteLocationView

|Responsibilities|Collaborators|
|---|---|
|Opens the interactive location picker and availability calendar and retains confirmed values on return.|CampsiteLocationPicker, GeoPoint, CampsiteAvailabilityView|
|Lets the owner select photos and returns the selection with the pin and dates for publishing or saving.|Android Photo Picker, CampsiteFormView|

### CampsiteLocationPicker

|Responsibilities|Collaborators|
|---|---|
|Opens the map at the saved location when available, supports pan and zoom, and returns the pin the owner confirms.|MapLibre MapView, MapLibreMap, OpenFreeMap, GeoPoint, CampsiteLocationView|
|Shows a retry action if the map cannot load.|MapLibre MapView|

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
|Holds the editable tags and rules text|None|

### CampsiteFormErrors

|Responsibilities|Collaborators|
|---|---|
|Holds validation messages for campsite name, location, occupancy, and price|None|
|Indicates whether any field contains a validation error|None|

### CampsiteSummaryView

|Responsibilities|Collaborators|
|---|---|
|Displays campsite results, previews and loading or empty states. Preserves the applied search when the entrant returns from details.|Campsite, CampsiteController, UserFilter|
|Opens the filter controls and forwards a selected campsite to navigation.|UserFilterManager, FusedLocationProviderClient, navigation callbacks|

### MyCampsitesView

|Responsibilities|Collaborators|
|---|---|
|Displays the listings belonging to the current owner and opens the selected site's details.|Account, CampsiteController, Campsite, navigation callbacks|

### CampsiteMapView

|Responsibilities|Collaborators|
|---|---|
|Requests a map URL from the saved campsite coordinates|CampsiteMapLocation, GeoPoint|
|Displays an OpenStreetMap with a campsite marker|WebView, OpenStreetMap|
|Allows map zooming and panning|WebView|
|Displays a message when coordinates are unavailable|CampsiteMapLocation|
|Displays connection feedback when map loading fails|WebViewClient|
|Releases the browser when the map leaves the screen|WebView|
|Shows Retry map after a load failure and reloads the saved pin. Monitors visible tiles where the WebView supports viewport checks.|WebViewClient, WebView, CampsiteMapLocation|

### ImageCompressionUtil

|Responsibilities|Collaborators|
|---|---|
|Decodes a selected image and produces a bounded JPEG for storage. Reports a failure if the selection cannot be decoded or reduced to the limit.|Android ContentResolver, BitmapFactory, Bitmap|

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
|Carries the submitting account ID and last update time when available.|Timestamp|

### RatingGateway

|Responsibilities|Collaborators|
|---|---|
|Defines the operation for loading rating eligibility and an existing rating|CampsiteRating|
|Defines the operation for submitting or replacing a rating|CampsiteRating|
|Allows rating storage implementations to be substituted without changing the controller|RatingController, RatingModel|
|Defines observation and submission of written reviews and observation of rating eligibility.|RatingController, RatingModel, CampsiteRating|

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
|Loads and observes eligibility, the entrant's existing submission and public reviews.|RatingGateway, Firestore, ReservedUser, RatingValidator, CampsiteRating|
|Sends scores and written reviews to the trusted feedback writer.|RatingGateway, Firebase Functions, saveCampsiteFeedback|
|Observes feedback for moderation and submits removal of the selected rating or review.|AdminRatingGateway, Firestore, Firebase Functions|

### RatingController

|Responsibilities|Collaborators|
|---|---|
|Checks the current account is an identified entrant|Account|
|Validates campsite, account, and reservation IDs|CampsiteRating|
|Validates the score and trims the optional review|CampsiteRating|
|Requests eligibility and existing rating information|RatingGateway|
|Submits the entrant's rating and forwards results to the view|RatingGateway, CampsiteRating|
|Observes published reviews and submits a written review for the eligible entrant.|RatingGateway, Account, CampsiteRating|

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
|Requests Back navigation after saving or when Back is pressed|navigation callback|

### CampsiteReviews

|Responsibilities|Collaborators|
|---|---|
|Displays published reviews and lets the eligible entrant submit or edit their own written review.|RatingController, Account, CampsiteRating|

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
|Holds participating campsite IDs for a multiple-campsite lottery|None|
|Holds draw status and timestamps|None|

### LotteryModel

|Responsibilities|Collaborators|
|---|---|
|Observes lottery records and resolves the lottery for the selected campsite.|FirebaseConnector, Lottery, ListenerRegistration|
|Requests creation or changes to lottery settings and manages invitations to shared lotteries.|LotteryValidator, Firebase Functions, saveLotterySettings, listSharedLotteryInvitations, respondToSharedLotteryInvitation|

### LotteryController

|Responsibilities|Collaborators|
|---|---|
|Finds the relevant lottery and coordinates creation and edits.|Lottery, LotteryModel|
|Returns validation errors and save results to owner screens.|LotteryModel|

### LotteryView

|Responsibilities|Collaborators|
|---|---|
|Collects lottery settings and participating campsites and displays validation and save results.|LotteryController, Lottery, Campsite|
|Displays lottery details and opens the selected waitlist or notification workflow.|Lottery, navigation callbacks|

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

### lotteryValidation.js

|Responsibilities|Collaborators|
|---|---|
|Checks waitlist capacity against current settings, registration timing and entrant count before accepting a write.|lotteryActions.js, sharedLotteries.js|

### automaticLotteryDraw

|Responsibilities|Collaborators|
|---|---|
|Runs every minute in Cloud Functions for Firebase, including while Android is closed. Finds ended registrations that still need a draw.|Cloud Scheduler, Firebase Admin SDK, Firestore|
|Claims eligible draws and invokes the server draw logic with a distinct attempt ID.|Firestore, draw helpers in index.js|

### Draw processing in index.js

|Responsibilities|Collaborators|
|---|---|
|Reads eligible entrants, selects distinct winners and orders the backups. Saves the result and marks the draw complete with concurrency checks.|Lottery and waiting-list documents, Firestore transactions, selectWinners|
|Records result notifications. A new draw result is the trigger for winner pushes.|Firestore, sendLotteryWinnerPush|
|Leaves draw outcomes available to the app independently of the recipient’s push preference.|Firestore, lottery draw and waiting-list documents|

### SharedLotteryInvitationsView

|Responsibilities|Collaborators|
|---|---|
|Displays invitations for a campsite owner and passes the owner's accept or decline decision to the lottery flow.|LotteryModel, SharedLotteryInvitation, Campsite|

### LotteryDrawModel

|Responsibilities|Collaborators|
|---|---|
|Provides Android methods for checking readiness, claiming a draw and saving a result. The scheduled production entry point is automaticLotteryDraw.|Lottery, LotteryDraw, WaitingUser, Firestore|

### JoinedLotteriesView and OwnerLotteriesView

|Responsibilities|Collaborators|
|---|---|
|Show the entrant's joined lotteries or the owner's lotteries, group them by status and open the selected lottery.|Account, Lottery, WaitingListModel, navigation callbacks|

