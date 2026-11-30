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
