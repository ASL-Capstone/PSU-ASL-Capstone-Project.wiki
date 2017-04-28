Functional Specification Standard

# Introduction
The main purpose of this application is to train and improve American Sign Language (ASL) skills through multiple exercises based around recorded videos of signs or phrases of signs. 

## 1.1 Summary 
Users will be able to create, view, delete, share, and edit flash cards of ASL. They will be able to use these cards in different types of exercises like multiple choice quizzes, filling in a word after a video has been shown, and quizzes for words. The quizzes will be in the form of a self-assessment, where users will be able to grade themselves. Our target audience is anyone interested in learning ASL. 

## 1.2 Requirements 
This application will have the following features:
Create a flash card (30 seconds maximum video length)
Edit questions (time cropping)
Delete cards
Share cards/decks (sending and receiving cards and/or decks via QR code)
Organize “decks” of cards (grouping cards together)
Take multiple types of quizzes
Multiple choice quiz (View a card’s video and choose the correct word/phrase answer out of the options displayed)
Fill in the blank (View a card’s video and type in the correct word)
Flashcards (View a word, practice the signs, and view the card’s video after for confirmation)
Record performance of users
Scores will be determined on a self-assessment basis for the flash card functionality.
Show the user if they got the correct answer after each question.
“Smart” quiz feature ***stretch goal***
Will use user’s question success rate to build quizzes for them.
Questions answered correctly most of the time will have a smaller chance of being seen in quizzes.
Questions with lower scores will show up more often in future quizzes.

## 1.3 Numbers
Approximately 4% of the U.S. population has some level of proficiency in ASL. A generous assumption would be that roughly 4% of the Portland population will be using this application at its peak. Depending on the how fast users want to learn, we can expect this app to be used anywhere from daily to once a week. Considering this is a self learning application, peak usage times would generally come during free time of users meaning ultimately it will vary. However, we can expect higher usage during afternoon and evening hours when users get off work, school etc.

The application itself will not utilize a client-server model. Users of the application will store videos locally on their devices of use. This means videos will take a considerable amount of memory on each device depending on how many videos the user decides to create. On average, 1 minute of video on a current smartphone will have a size of 130mb. We will be able to lower the quality and compress videos due their nature and decrease that size to a worst case of 50mb for a maximum length video (30 seconds), or 20 videos per 1gb of memory. Cards will be expected to load within 100 milliseconds. 

## 1.4 Existing System
Current ASL learning applications only contain static data for users to work with. They provide either a stock of pre-recorded videos and/or still images of ASL signs. Videos will allow for a better way to learn ASL phrases, which can be difficult to learn from static images. Current applications don’t allow users to create/share their own ASL videos. Allowing users to create/share their own videos allows them exposure to a much larger set of ASL words. The feature to share videos will allow users to potentially be exposed to variations of the same phrase from different users. Additionally, not allowing users to share their own ASL videos can potentially limit the amount a richness gained from communicating in a language with different people. Since current systems only utilize static data, they potentially limit the “robustness” gained from learning from real life people. 

Our system will be providing that robustness by allowing users to create, edit, and share their own sign videos. By doing this, we create a cooperative environment for ASL users who wish to learn together. However, our system will not be providing facts and history about ASL which previous systems do. The stock of provided videos will be much more limited than previous systems, relying mostly on users to create and test themselves.

## 1.5 Terminology
ASL - American Sign Language
UI - User Interface

# 2. Functional Description
## 2.1 Use Cases
### Use Case 1: Edit / Create Deck
Primary Actor: User
Brief: The user adds or edits a pre-existing deck, selecting the cards that will be in it.
Preconditions: The user has cards and wants to create a deck.
Postcondition: A new deck is created, or a pre-existing deck is modified.
Triggers: The user selects the “edit/create deck” button from the home screen or menu.

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 2: Take A Quiz
Primary Actor: User 
Scope: ASL app 
Level: Any user 
Brief: The user chooses type of quiz, and the deck to take a quiz. Users get feedback immediately after answer any questions, and score at the end of quiz. 
Precondition: user has existing desk with cards. 
Postcondition:  The quiz is generated. Have correct answer for each question. Able to popup feedback after each answer. The system calculate and give back result at the end of quiz. 
Triggers: User selects the “TAKE QUIZ” then choose one of three quizzes to take.

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 3: UNDO edit of current video
Primary Actor: User 
Scope: ASL app 
Level: Any user 
Brief: The user chooses to edit a new video, then decides to UNDO this editing, and revert to the pre-edit state of the video.
Precondition: User has edited a video, and wants to UNDO
Postcondition:  If the user has not committed the video (by hitting OK), they can undo the video edit, which will revert the video to its state before the edit
Triggers: User selects “UNDO” button?

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 4: Create a Card/Video
Primary Actor: User 
Scope: ASL app 
Level: Any user 
Brief: The user records a video of a sign language word or phrase to be used for practice. 
Precondition: None
Postcondition: User will have access to a new card/video and will be prompted to crop the video immediately after filming. Video will automatically be stored into the default deck and may be manually stored into others.
Triggers: User selects “MANAGE CARDS” and “CREATE” buttons.

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 5: Share a video (sending)
Primary Actor: User (sender) 
Scope: Single ASL app
Level: Any user 
Brief: Videos or cards may be shared via connection between phones using a QR code as a key. Receiving phone will scan a QR code produced by the sending phone and a connection will be made to send the video. Multiple videos may be shared at once. Multiple users may receive videos at the same time.
Precondition: User has a video ready to be sent. 
Postcondition: Once a video(s) is sent, connection will be severed and a completion prompt will pop up on the screen.
Triggers: User selects “SHARE” and the “SEND” button.

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 6: Sharing a video (Receiving) 
Primary Actor: User (receiving) 
Scope: Two devices with the ASL app 
Level: Any user 
Brief: Users may receive a video(s) from a sending phone after scanning the sending device’s QR code and establishing a connection. 
Precondition: None
Postcondition:  User will now have a new video(s) which will automatically be added to the default deck.
Triggers: User selects “SHARE” and “RECEIVE” buttons.

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 7: Delete a Deck
Primary Actor: User 
Scope: ASL app 
Level: Any user 
Brief: User has the ability to delete decks they have created. Default deck cannot be deleted.
Precondition: User no longer wants a deck they created
Postcondition: Selected deck no longer exists.
Triggers: User selects “MANAGE DECK” and “DELETE” buttons.

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 8: Take Quiz, Multiple Choice
Primary Actor: User 
Scope: Quizzes 
Level: Any user 
Brief: The multiple choice quiz runs shows the user a predetermined amount of questions. The question will show the user one video from the selected deck and present four possible translations in written english. User then chooses one answer. After every question the user will be shown the correct answer.
Precondition: User has at minimum one card in the default deck.
Postcondition: User is prompted with the accuracy of their answers.
Triggers: User selects “TAKE QUIZ” and “MULTIPLE CHOICE” buttons.

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 9: Take Quiz, Fill in the Blank
Primary Actor: User 
Scope: Quizzes
Level: Any user 
Brief: A fill in the blank quiz will prompt the user with a predetermined number of questions based on the deck chosen. Users will be shown a video from the deck and the user must type in the correct translation. The correct answer will be shown to the user after submission.
Precondition: At least one card in one deck exists. 
Postcondition: App presents user with a score of how well they did on the quiz.
Triggers: User selects “TAKE QUIZ” and “FILL IN THE BLANK” buttons?

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 10: Take Quiz, Flash Cards
Primary Actor: User 
Scope: Quizzes
Level: Any user 
Brief: Quiz presents user with a word and requests user to practice signing the word. User may then hit the next button to view the correct video. User then moves on to the next card. User may then check if they answered correctly or not.
Precondition: At least one card in one deck exists.
Postcondition: None
Triggers: User selects “TAKE QUIZ” and “FLASH CARD” buttons?

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - 
### Use Case 11: Share a video (Email)
Primary Actor: User (sender) 
Scope: Single ASL app
Level: Any user 
Brief: Videos or cards may be shared via email between users. The receiving phone will simply unpack the sent file and add it to the app’s system. Multiple videos may be shared at once by sending decks. Multiple users may receive videos at the same time via mass email.
Precondition: User has a video ready to be sent. 
Postcondition: Once a video(s) is sent, a small confirmation of it being sent will be posted to the screen.
Triggers: User selects “SHARE” and the “EMAIL” button.

-- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- - - - - -- - - - - - - -- -  
### Use Case 6: Sharing a video (Receiving) 
Primary Actor: User (receiving) 
Scope: A devices with the ASL app and a user that has received an email with an attachment. 
Level: Any user 
Brief: Users may receive a video(s) from an email after receiving an Email.
Precondition: User receives card(s) via E-mail
Postcondition:  User will now have a new card or deck which will automatically be added to the default deck or will receive an error message if the attachment is not of the correct format.
Triggers: User receives and opens a deck attachment created by Case 11. 


## 2.2 Administrative Functions
System will be entirely self administered once the download is complete. There will be no administrators as this is a capstone project and once it is complete, it will be left alone. That being said, there will not be any account information created or stored for an administrator or users.

## 2.3 Error Handling
Video Corruption
If a card is unplayable for any reason then: 
A message will be sent to user upon saving or loading the card if it has been corrupted and is unplayable. 
Card will promptly be deleted after corruption 
Sharing Failure
If a Memory error occurs when receiving device does not have enough memory to store an incoming card; The user whose device is full will be alerted.
If any other errors occur a general error message will be displayed.
 After transfer Message will tell how many cards were successfully transferred so the sharing user can check against expected numbers
Request to try again will be displayed if there are any errors.
Incorrect signing/language
No functionality to support this
Network Error
If when receiving device cannot connect to the sender
Then Network error message displays, alerting the user that they were unable to connect.
Permissions Error
If the User has disabled any permissions that this app needs 
Then the user will be prompted to re-enable them when they are required or the app will skip over the functionality and back to the main menu, after alerting the user.

## 2.4 Security
QR codes will be used to handle video sharing between two parties. A QR code will contain information necessary for receivers/senders to share sign videos (cards). Once the code has been verified, sharing will be allowed between the devices. All cards (sign videos) sent and received will be monitored and verified by the users themselves. There is no support for protection against sending inappropriate cards.

## 2.5 User Interface
Using Android Studio to create the UI. No tutorial will be provided for use of UI, however it will be simple and self explanatory. UI will include the following options on the main menu (subject to change):
Create cards
Delete card
Create deck
Delete deck
Sort deck (alphabetically, by time) 
Take Quiz
Multiple Choice
Fill in the blank
Flashcards
Share Card/deck

## 2.6 Boundary Conditions
Videos
30 seconds maximum
1 Second minimum
Decks
Maximum number of videos: unlimited (until device memory runs out)
Minimum of 2 videos per deck
Maximum number of decks: unlimited (until device memory runs out)
There will be no memory constraints on videos or decks. This app will support as much information as the phone’s memory can hold. The phone will notify the user when it’s memory is at full. 

### Distance
Two devices sharing will need to be within a predetermined distance to share the cards/decks 

### Access
Application is limited to users that have access to the project repo or access to the android store.

### Updates
Application will be limited to release version only, no plans on updating to any new ones.


## 2.7 Platforms
This application will be designed to work with Android phones exclusively. Minimum Android version to run this application will be API 23.

## 2.8 Maintenance and Support
Application will be receiving no further maintenance or support after official release onto the Android Play Store.
