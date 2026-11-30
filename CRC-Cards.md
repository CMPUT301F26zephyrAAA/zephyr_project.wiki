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