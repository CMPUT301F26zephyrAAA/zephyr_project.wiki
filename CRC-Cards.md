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

|Responsibilities|Collaborators|
|---|---|
|Creates a launcher for requesting location permissions|ActivityResultContracts, ManagedActivityResultLauncher|
|Requests the current device location for the active distance filter, cancels outdated requests, and reports the result or permission denial.|UserFilter, FusedLocationProviderClient, CancellationTokenSource, result and denial callbacks|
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
|Matches name, dates and guest count, applies the selected kilometre radius using the device and campsite locations, and combines results with occupied campsites for a date search.|UserFilter, Location, GeoPoint, Campsite, CampsiteModel|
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
|Opens the filter controls and forwards a selected campsite to navigation.|UserFilterManager, navigation callbacks|
|Requests the device location when a radius is selected and shows the search status while waiting, after denial, or when location is unavailable.|UserFilter, PermissionHandlers, FusedLocationProviderClient|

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
|Holds the observable device location and selected radius in kilometres, and indicates whether a distance filter is active.|Location, Compose mutable state|
|Holds the optional selected date range|Date|
|Holds the requested guest count|None|
|Resets filters, including clearing selected dates|None|

### UserFilterManager

|Responsibilities|Collaborators|
|---|---|
|Displays and updates location, date, and guest filters|UserFilter|
|Reports the selected radius in kilometres to the browse screen.|onDistanceSelected callback supplied by CampsiteSummaryView|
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

## WaitingList

### WaitingUser

|Responsibilities|Collaborators|
|---|---|
|Holds the waiting list registration ID|DataHolder|
|Holds the lottery ID and entrant account ID|None|
|Holds the join timestamp|None|
|Holds the draw status, backup position and resolved entrant name when available|None|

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
|Observes joined lottery IDs for the current entrant.|Firestore, ListenerRegistration|

### WaitingListController

|Responsibilities|Collaborators|
|---|---|
|Validates required lottery and account IDs|None|
|Requests waiting list membership checks|WaitingListGateway|
|Delegates waiting list joining and departure|WaitingListGateway|
|Forwards successful results and errors to the requesting screen|WaitingListGateway|

### WaitingListValidator

|Responsibilities|Collaborators|
|---|---|
|Checks whether the current time is within the registration period|None|
|Checks whether an entrant has already joined|None|
|Determines whether registration is allowed from time and membership information|None|
|Checks whether entrant count is below a configured capacity|None|

### LotteryWaitlistModel

|Responsibilities|Collaborators|
|---|---|
|Observes changes to the selected lottery's list and requests the authorized owner projection, including entrant names and draw positions.|LotteryWaitlistSource, Firestore, getOwnerLotteryWaitlist|

### OwnerLotteryWaitlistScreen

|Responsibilities|Collaborators|
|---|---|
|Displays and filters the owner's list by entrant and status, including winner and backup positions.|LotteryWaitlistSource, waitlist presenter, owner waitlist entries|

### getOwnerLotteryWaitlist

|Responsibilities|Collaborators|
|---|---|
|Verifies the caller owns the lottery’s primary campsite and has active owner privileges before returning the waitlist with entrant display names and draw positions.|Firebase Authentication, Firestore, lottery, campsite, account and waiting-list documents|

## Reservations

### ReservedUser

|Responsibilities|Collaborators|
|---|---|
|Carries the entrant, campsite and lottery IDs, booked dates, guest count, saved price and booking time zone used by My Trips.|Date, ReservationsModel|
|Carries cancellation time and actor, rejection and refund status, and the original campsite name and policy when available.|Date, ReservationReceipt, CancellationReceipt|

### ReservationsModel

|Responsibilities|Collaborators|
|---|---|
|Reads the entrant's reservations and maps compatible Firestore records into trip data.|Firestore, ReservedUser|
|Loads the authorized owner's bookings and rules acknowledgment status, together with server time.|listOwnerReservations, OwnerReservation, OwnerReservationList|
|Requests entrant cancellation or owner rejection and reports the saved result.|cancelEntrantReservation, rejectOwnerReservation|

### ReservationsController

|Responsibilities|Collaborators|
|---|---|
|Loads and observes trips, requests entrant cancellation or owner rejection and reconciles uncertain cancellation results.|ReservationsModel, ReservedUser|
|Separates active and past trips using booking status and checkout time. Sorts closed trips by when the booking ended.|ReservedUser, ReservationsModel|

### MyTripsNavigation

|Responsibilities|Collaborators|
|---|---|
|Opens the selected trip, chat, map and receipt and preserves the selected tab when returning to the list.|ReservationsController, ReservationsModel, ReservationDetailsView, ReservationChatScreen|
|Confirms entrant cancellation, reconciles uncertain results with Firestore and shows the saved cancellation receipt.|ReservationsModel, CancellationReceipt, CancellationConfirmationView|

### ReservationOfferController and ReservationOfferModel

|Responsibilities|Collaborators|
|---|---|
|Expose the booking gateway, read current availability and rules for the selected site, and refresh when availability changes.|ReservationBookingGateway, Firestore, listLotteryBookingAvailability|
|Submit the selected dates, guest count and acknowledgment or decline the winning offer. Return the saved result or an error.|confirmLotteryBooking, declineLotteryOffer, ReservationConfirmation|
|Reads stored draw status and requests a decline. The trusted decline handler promotes the next eligible backup and retains queue order.|Firestore, declineLotteryOffer, draw and waiting-list documents|

### LotteryBookingPicker

|Responsibilities|Collaborators|
|---|---|
|Lets a winner select an available campsite and valid stay dates. Rechecks availability and resets the acknowledgment when the rules version changes.|LotteryBookingPickerController, ReservationBookingGateway, LotteryBookingAvailability, CampsiteBookingRules|
|Enables confirmation after required input and acknowledgment and displays the confirmed result or a recoverable error.|ReservationBookingGateway, ReservationConfirmation, CalendarDateStatus|

### Booking and shared-lottery functions in sharedLotteries.js

|Responsibilities|Collaborators|
|---|---|
|Validate the authenticated winner's offer, participating site, calendar-day boundaries, party size, rules version and conflicts before booking.|Firebase Authentication, Firestore transaction, lottery, campsite and reservation documents|
|Save the acknowledgment, entrant and reservation IDs, server timestamp, booked price, time zone and guest count with the reservation and consume the offer.|Firestore transaction, reservation confirmation helpers|
|Coordinate shared-campsite invitations and accept or decline the invited owner's participation.|Firebase Authentication, Firestore, lottery and campsite documents|

### OwnerReservation and owner reservation screens

|Responsibilities|Collaborators|
|---|---|
|Carry the entrant and campsite details, stay dates, acknowledgment status and cancellation information returned to the owner.|OwnerReservationList, ReservationsModel|
|Display the owner's reservation list, calendar and selected booking and offer authorized rejection and messaging actions.|OwnerReservationsScreen, OwnerBookingCalendarView, OwnerReservationDetailsView, ReservationsModel, ReservationChatScreen|

### ReservationReceipt and CancellationReceipt

|Responsibilities|Collaborators|
|---|---|
|Build confirmation and cancellation details from the saved booking, including the original site, stay dates and price when present.|ReservationConfirmation, ReservedUser, Campsite|
|Supply the displayed values and CSV data for the selected receipt. Use the booking's time zone for stay dates when recorded.|ReservationConfirmationDialog, CancellationConfirmationView, ReservationCsvDownload|

### ReservationCsvDownload

|Responsibilities|Collaborators|
|---|---|
|Writes the selected receipt's CSV to the destination chosen on the device and reports the save result.|Android Storage Access Framework, ContentResolver, receipt data|

### ReservationOfferValidator

|Responsibilities|Collaborators|
|---|---|
|Tests whether a winner may decline, a queued entrant may be promoted and there is room for a replacement offer.|Lottery and waitlist status values|

### LotteryWinReservationScreen

|Responsibilities|Collaborators|
|---|---|
|Opens the winning offer for the specified lottery, shows the available campsites and routes the entrant to booking or decline.|Account, Lottery, ReservationOfferController, LotteryBookingPicker|

## Accounts

### Account

|Responsibilities|Collaborators|
|---|---|
|Carries the profile ID derived from Firebase Auth, contact fields, stored roles, notification preference and profile image references.|DataHolder, AccountsModel|
|Provides the roles the app can display using the supplied admin-access result and set of revoked owners.|Account, verified admin-access flag, revoked owner IDs|

### AccountsModel

|Responsibilities|Collaborators|
|---|---|
|Reuses the Firebase Auth session or signs in anonymously, then loads or creates the matching `auth_<uid>` profile.|Firebase Authentication, Firestore, Account|
|Saves contact and notification preferences, observes profiles and revocations and looks up the site's owner name.|Firestore, Account, getAccountDisplayName|
|Saves a replacement profile image reference and tracks the old Storage object until cleanup succeeds.|Firestore transaction, Firebase Storage, Account|
|Requests profile deletion, owner-privilege removal and admin-role changes from the backend.|deleteProfile, removeOwnerPrivileges, manageAdminRoles|

### AccountsController

|Responsibilities|Collaborators|
|---|---|
|Initializes the authenticated account, refreshes verified admin access and requests the campsite owner's display name.|AccountsModel, Account|
|Validates personal information and routes edits, photo operations, notification preferences and self-deletion.|ProfileValidator, AccountsModel, Account|
|Validates the actor and target for admin profile operations and forwards success or failure.|Account, AccountsModel|

### AccountsView

|Responsibilities|Collaborators|
|---|---|
|Displays profile, contact, photo, policy and settings options and returns profile changes to navigation.|Account, AccountProfilePage, AccountsController, navigation callbacks|
|Uses the Android photo picker for profile updates and checks affected reservations before confirming self-deletion.|Android Photo Picker, AccountsController, AccountsModel|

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
|Saves the current account's notification preference and displays pending or failed saves.|Account, AccountsController|
|Switches accessibility mode independently and applies the device preference across role changes.|AccessibilityModel, navigation callbacks|

### PolicyView

|Responsibilities|Collaborators|
|---|---|
|Displays the app policy and guidelines|Android String Resources|
|Allows the policy content to scroll|Compose ScrollState|
|Requests Back navigation|navigation callback|

### RoleSelectionMenu and RoleMenuWithSwitcher

|Responsibilities|Collaborators|
|---|---|
|Display the available roles and switch the active role while preserving the signed-in account.|Account, CampsitesNavigation, RoleHomeMenu|

### MakeAdminScreen

|Responsibilities|Collaborators|
|---|---|
|Loads authorized accounts and submits changes to administrator access.|AccountsModel, manageAdminRoles|

## Administration

### Admin navigation

|Responsibilities|Collaborators|
|---|---|
|Provides the admin menu and routes for browsing campsites, profiles, images, ratings, message logs and notification logs.|RoleHomeMenu, adminNavigation, NavHostController|

### AdminCampsiteListView

|Responsibilities|Collaborators|
|---|---|
|Displays the admin campsite list with images, owner display names and navigation to a selected site.|Campsite, supplied owner names, image loader, navigation callbacks|

### AdminBrowseProfileView

|Responsibilities|Collaborators|
|---|---|
|Observes profiles and owner revocations, loads a selected account and displays its role and image.|Account, AccountsModel, AccountsController|
|Confirms eligible owner-privilege removal and profile deletion. Keeps failed operations on screen for the admin.|Account, AccountsController|

### AdminImage

|Responsibilities|Collaborators|
|---|---|
|Identifies the parent record and selected image, including a compressed-image index or storage generation and upload time when available.|Date, AdminImageModerationModel|

### AdminBrowseImageView

|Responsibilities|Collaborators|
|---|---|
|Builds the profile and campsite image list, supplies metadata and submits the selected moderation request.|Account, Campsite, AdminImage, AccountsModel, AdminImageModerationModel|

### AdminImageBrowser

|Responsibilities|Collaborators|
|---|---|
|Filters the images, displays previews and available upload dates, and confirms removal of the selected item.|AdminImage, StorageImage, AdminCompressedImage, moderation callback|

### StorageImage

|Responsibilities|Collaborators|
|---|---|
|Resolves an image path using the supplied asynchronous loader|CampsiteController|
|Displays the resolved image|Coil|
|Displays loading and missing-image feedback|None|
|Ignores image callbacks after the component leaves the screen|Compose DisposableEffect|

### AdminImageModerationModel

|Responsibilities|Collaborators|
|---|---|
|Loads Storage creation metadata and generation when available. Submits the selected image identity for server-side moderation.|AdminImage, Firebase Storage, moderateUploadedImage|

### Admin account and moderation functions

|Responsibilities|Collaborators|
|---|---|
|Verify admin access and revocation state and manage authorized role changes.|adminAccess.js, adminRoles.js, Firebase Authentication, Firestore|
|Process profile deletion and owner-privilege removal, check affected bookings and preserve retained history.|accountActions.js, Firestore transactions, Firebase Storage|
|Remove a campsite and cancel current and upcoming reservations in one transaction. Cancel active single-campsite lotteries and outstanding waitlist entries, keep shared lotteries open at their remaining sites, and preserve historical records. Send the owner and each affected entrant one notice covering their changes, subject to notification preferences.|accountActions.js, Firestore transactions|
|Validate the selected version of an image, rating or review before removal and update the affected references or rating average.|imageModeration.js, accountActions.js, Firestore, Firebase Storage|

### AdminMessageLogsController and AdminMessageLogsModel

|Responsibilities|Collaborators|
|---|---|
|Apply combined message filters, page results, handle access or load errors and discard superseded searches.|AdminMessageLogFilters, AdminMessageLogsModel, listAdminMessageLogs|
|Show newest-first owner-to-entrant message records and their details, including historical records.|MessageLogsScreen, AdminMessageLogsController, AdminMessageLog|

### AdminNotificationLogsModel

|Responsibilities|Collaborators|
|---|---|
|Requests an admin-authorized search by notification filters and decodes delivery outcomes and paging information.|searchAdminNotificationLogs, AdminNotificationLogFilters, AdminNotificationLogPage|

### NotificationLogsScreen

|Responsibilities|Collaborators|
|---|---|
|Collects log filters, loads pages and displays the selected notification and delivery details.|AdminNotificationLogsModel, AdminNotificationLog|

### AdminRatingGateway and AdminRatingsScreen

|Responsibilities|Collaborators|
|---|---|
|Expose observable feedback and removal operations for the admin ratings and reviews screen.|AdminRatingGateway, RatingModel|
|Display the selected feedback and confirm version-checked removal of a rating or its review.|AdminRatingsScreen, AdminRatingGateway, removeCampsiteFeedback, removeCampsiteReview|

### Administrator log functions

|Responsibilities|Collaborators|
|---|---|
|Authorize each search for message and notification history. Return matching records and paging information to the admin screens.|adminMessageLogs.js, adminNotificationLogs.js, indexedNotificationLogs.js, Firebase Authentication, Firestore|

## Notifications

### ReceivedLotteryNotification and SentLotteryNotification

|Responsibilities|Collaborators|
|---|---|
|Carry the received event or owner's saved send, its ID, text, timestamp and related booking or lottery information when present.|LotteryNotificationModel|
|Represent the detail of an owner's send, including intended recipients, saved display names and delivery results.|SentLotteryNotificationDetails, SentLotteryNotificationRecipient|

### LotteryNotificationModel

|Responsibilities|Collaborators|
|---|---|
|Loads eligible recipients and submits an owner message for the selected waitlist.|LotteryNotificationRecipient, Firebase callable functions|
|Loads the entrant inbox, owner's sent history and recipient details for a selected send.|ReceivedLotteryNotification, SentLotteryNotification, SentLotteryNotificationDetails, Firebase callable functions|

### LotteryNotificationController

|Responsibilities|Collaborators|
|---|---|
|Validates the owner's message and recipient selection and coordinates sending, retry and history requests.|LotteryNotificationModel, LotteryNotificationRecipient|

### Lottery notification screens

|Responsibilities|Collaborators|
|---|---|
|Compose a message for all or selected waitlist entrants. Show the resulting send status.|NotifyLotteryEntrantsScreen, LotteryNotificationController|
|Show the entrant inbox and open a saved booking confirmation from its notice.|LotteryNotificationsScreen, LotteryNotificationController, reservation receipt|
|Show the owner's sent messages and per-recipient outcomes, including opt-outs and failed sends.|SentLotteryNotificationsScreen, SentLotteryNotificationDetailsScreen, LotteryNotificationController|

### lotteryNotifications.js

|Responsibilities|Collaborators|
|---|---|
|Checks the sending owner's authority and current waitlist membership, honors recipient preferences and writes inbox entries and a send history with server time.|Firebase Authentication, Firestore, lottery and account documents|
|Returns received notifications and owner-scoped send history and recipient details.|Firestore, Firebase Authentication|

### lotteryWinnerPush.js

|Responsibilities|Collaborators|
|---|---|
|Handles draw creation, backup promotions and registration of a device token. Rechecks preference, offer validity, prior booking and previous deliveries.|Cloud Functions Firestore triggers, registerLotteryPushToken, Firestore|
|Sends an eligible winner push from the backend and records the result for retry and deduplication.|Firebase Admin Messaging, Firebase Cloud Messaging, Firestore|

### LotteryWinMessagingService and LotteryWinPush

|Responsibilities|Collaborators|
|---|---|
|Register refreshed device tokens and handle incoming winner messages in the Android app.|FirebaseMessagingService, registerLotteryPushToken, Firebase Auth|
|Check the account, preference, permission and delivery ID before posting. A tap opens the associated lottery offer.|NotificationManager, PendingIntent, LotteryWinDestination, MainActivity|

### Reservation confirmation notifications

|Responsibilities|Collaborators|
|---|---|
|Post local booking and cancellation notifications when the account has opted in and Android allows them. Deduplicate cancellation notification attempts on the device.|Account, Android notification permission, NotificationManagerCompat, SharedPreferences|

## Messages

### ReservationMessage and ReservationChatSession

|Responsibilities|Collaborators|
|---|---|
|Represent a chat message and the signed-in participant's session for a reservation. Preserve sender, text and server timestamp for chronological display.|Timestamp, ReservationChatModel, Firestore DocumentReference|

### ReservationChatModel

|Responsibilities|Collaborators|
|---|---|
|Opens or initializes the conversation for the selected reservation using the authenticated entrant or campsite owner.|Firebase Auth, Firestore, ReservedUser, ReservationChatSession|
|Submits a message with sender, recipient and reservation identity. Observes messages ordered by sentAt and reports send failures.|Firestore transaction, Firestore security rules, ReservationMessage, ListenerRegistration|
|Observes unread status and advances the participant's read receipt when messages are seen.|Firestore, ReservationChatSession, Timestamp|

### ReservationChatScreen

|Responsibilities|Collaborators|
|---|---|
|Listens to the selected conversation, renders sender and time, sends text and displays errors. Removes listeners when the screen closes.|ReservationChatModel, ReservationChatSession, ReservationMessage|

### ReservationUnreadBadge and OwnerReservationReplies

|Responsibilities|Collaborators|
|---|---|
|Observe conversation changes for reservation rows and show unread activity. Open the owner's selected reservation conversation from replies.|ReservationChatModel, ReservedUser, navigation callbacks|

## Accessibility

### AccessibilityModel

|Responsibilities|Collaborators|
|---|---|
|Loads and updates the single Accessibility Mode preference shared by all role screens.|AccessibilityPreferenceStore, SettingsView|

### SharedPreferencesAccessibilityStore

|Responsibilities|Collaborators|
|---|---|
|Persists the chosen accessibility setting across app restarts on the same device.|AccessibilityPreferenceStore, Android SharedPreferences|

### ZephyrCampsitesTheme

|Responsibilities|Collaborators|
|---|---|
|Applies the accessibility palette, text scaling and component sizing for the current light or dark theme.|AccessibilityModel, Compose MaterialTheme, app theme components|

### CalendarDateStatus

|Responsibilities|Collaborators|
|---|---|
|Provides the available, booked, unavailable and selected labels and symbols used on booking dates and in legends.|CalendarDateMarker, CalendarDateLegend, Android string resources|

### CalendarDateMarker and CalendarDateLegend

|Responsibilities|Collaborators|
|---|---|
|Render a visible status symbol and explain it in the legend. The calendar cell supplies the spoken status so its symbol is not announced twice.|CalendarDateStatus, Compose semantics, booking calendars|
