**Bhav**: None Used

**Hiral**

**Kacey** : None Used

**Mehak**

**Oluwatimileyin**

**Prerna** 

AI-01 : Android Device Identification
Source : Open AI, ChatGPT
Prompt : Explain how to use Settings.Secure.getString for this project and specific user story
Reconstructed prompt based on context given inside the project folder - Explain how to implement device-based user identification in an Android application using Kotlin. Specifically, describe how Settings.Secure.getString(), context.contentResolver, and Settings.Secure.ANDROID_ID work together to retrieve a unique device identifier. Explain how this identifier can be used within an MVC architecture to identify users without requiring a traditional login system.
Date : November 2, 2026
https://chatgpt.com/share/6ae946a8-c8cc-83ed-96b3-65be0be7a44a

AI-02 : Firestore account data mapping
Source : Open AI, ChatGPT
Prompt : Explain the basic concept of hashMapOf() and how it can be used to represent account info as key value pairs for firebase storage
Date : November 2, 2026
https://chatgpt.com/share/6ae946a8-c8cc-83ed-96b3-65be0be7a44a

AI-03 : Automatic Account Initialization
Source : Open AI, ChatGPT
Prompt : How would i write the initialize user function for this user story 
Date : November 2, 2026
https://chatgpt.com/share/6ae946a8-c8cc-83ed-96b3-65be0be7a44a

AI-04 : Device based Account Initialization
Source : Open AI, ChatGPT
Reconstructed prompt based on context given inside the project folder - Explain how to implement device-based account initialization in an Android application. The controller should retrieve the device identifier, check whether an account already exists, create a new account if necessary, and return the result through asynchronous success and error callbacks. Explain how to separate these responsibilities between the AccountsController and AccountsModel.
Date : November 2, 2026
No Prompt Link since it was mainly for general understanding

AI-05 : WaitingListGateway Interface
Source : Open AI, ChatGPT
Reconstructed prompt based on context given inside the project folder - 
More so for understanding this logic rather than copying code. Firebase logic too.
Explain how to make a Kotlin waiting-list controller independently testable in an Android application following MVC architecture. Introduce an interface that defines the operations for checking membership, joining a waiting list, and leaving a waiting list. Explain how the Firebase model can implement this interface and how a fake implementation can be injected into the controller during unit testing, without modifying the application's existing functionality."
Date : November 5, 2026
https://chatgpt.com/share/6aee2a13-ea5c-83e9-a1a6-fd3ca725aea8

AI-06 : WaitingList Controller Unit test
Source : Open AI, ChatGPT
Prompt : No prompt for this, it was written using the idea produced from the output given in the above AI-05 step 7 output.
Date : November 5, 2026

AI-07 : Campsite Lottery UI Testing
Source : Open AI, ChatGPT
Restructured Prompt : Explain how to implement automated Jetpack Compose UI tests for a campsite lottery waiting-list feature in an Android application using Kotlin and MVC architecture. Use the above fake implementation of WaitingListGateway to simulate Firebase operations without accessing the real database. Include a couple of tests that verify successful registration, leaving the waiting list through a confirmation dialog, cancelling removal, disabling registration outside the permitted period, and displaying errors when join or leave operations fail.
Date : November 6, 2026
https://chatgpt.com/share/6aee2e0b-8698-83ea-ad27-93831135dc12

AI-08 : WaitingList Validation Unit test
Source : Open AI, ChatGPT
Prompt : Create a new Kotlin unit test file. Generate exactly the following 8 test methods:
joinAllowedWhenRegistrationOpen(),joinRejectedBeforeRegistrationStarts(), joinRejectedAfterRegistrationCloses(), joinRejectedAtExactEndTime(), duplicateRegistrationRejected(), registrationAllowedBelowCapacity(), registrationRejectedAtCapacity(), registrationAllowedWithUnlimitedCapacity()
Exact test cases:
joinAllowedWhenRegistrationOpen: Call WaitingListValidator.canJoin(currentTime = 150, registrationStart = 100, registrationEnd = 200, alreadyJoined = false) and assert true.
joinRejectedBeforeRegistrationStarts: Call canJoin(50, 100, 200, false) and assert false.
joinRejectedAfterRegistrationCloses: Call canJoin(250, 100, 200, false) and assert false.
`joinRejec
Date : November 6, 2026
https://chatgpt.com/share/6aee2e0b-8698-83ea-ad27-93831135dc12
