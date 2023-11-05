## Document Revision History

> | Version | Date       | Message           |
> | ------- | ---------- | ----------------- |
> | 1.0     | 2023-10-08 | initial           |
> | 1.1     | 2023-10-18 | edit use cases    |
> | 1.2     | 2023-11-05 | edit user stories |

## Project Abstract

Our main goal is to design a service that implements AAC(Augmentative and Alternative Communication), so that people with speech impairments can get assistance and communicate with others more easily. Our service, SpeechBuddy, has two main features. First, users can communicate with others via various symbols provided by our service. They can also add their own symbols with their own pictures. With this wide range of symbols, users can simply select symbols to generate long utterances in which they can express their own thoughts and feelings. SpeechBuddy also provides a 'favorite' option for symbols so that users can easily search for their most frequently used ones. Most importantly, SpeechBuddy also provides next symbol prediction based on personalized preference which will free the users from the cumbersome task of scrolling through the entire list of symbols to find one. Second, users can also type manually to use the text-to-speech service that SpeechBuddy provides. For users with speech impairments but with the perfectly fine ability to type on their mobile devices, this is the better option to go.

## Customers

- People with language disorders/impairments
- People with speech impairments (but capable of typing on mobile devices)

## Competitive Landscape

There are already multiple mobile apps that feature AAC, but apps that support Korean are rare. Plus, although some AAC apps provide next word prediction, they don't utilize personal preference to feed into the prediction algorithm.
SpeechBuddy supports Korean and features personalized next word prediction by performing dynamic weight updates that are maintained per user.

## Functional Requirements

### Use Cases

- Communicate using symbols

|                                   |                                                                                                                                                                                                                                                                         |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Goal                              | Patron wishes to communicate with others with symbols.                                                                                                                                                                                                                  |
| Primary Actor                     | Patron                                                                                                                                                                                                                                                                  |
| Scope                             | The service to choose symbols                                                                                                                                                                                                                                           |
| Level                             | User                                                                                                                                                                                                                                                                    |
| Precondition                      | Patron is at the screen choosing whether to sign up or to use guest mode.                                                                                                                                                                                               |
| Success End                       | Patron expresses his/her thoughts properly.                                                                                                                                                                                                                             |
| Failure End                       | Patron cannot express his/her thoughts properly.                                                                                                                                                                                                                        |
| Trigger                           | Patron logs into app(guest mode is okay too).                                                                                                                                                                                                                           |
| Main Success Scenario             | Patron registers for the account with email address, nickname, and password.<br />System verifies and creates the account.<br />Patron accesses the main screen.<br />Patron selects symbol list page.<br />Patron selects a sequence of symbols and show it to others. |
| Extensions(Error Scenarios)       | Password is incorrect. -> Patron is warned and tries again.<br />Email address is invalid. -> Patron is warned and tries again.                                                                                                                                         |
| Variations(Alternative Scenarios) |                                                                                                                                                                                                                                                                         |

- Communicate using TTS

|                                   |                                                                                                                                                                                                                                                          |
| --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Goal                              | Patron wishes to communicate with other people using the service that reads aloud the written text.                                                                                                                                                      |
| Primary Actor                     | Patron                                                                                                                                                                                                                                                   |
| Scope                             | TTS service                                                                                                                                                                                                                                              |
| Level                             | User                                                                                                                                                                                                                                                     |
| Precondition                      | Patron already has an account.                                                                                                                                                                                                                           |
| Success End                       | TTS reads aloud the user-written-text properly.                                                                                                                                                                                                          |
| Failure End                       | TTS cannot read the user-written-text properly.                                                                                                                                                                                                          |
| Trigger                           | Patron logs into app (guest mode is okay too).                                                                                                                                                                                                           |
| Main Success Scenario             | Patron launches the app.<br />App auto login to main page.<br />Patron clicks TTS menu at the bottom menu bar.<br />Patron types in sentence that he/she wants to express.<br />Patron presses speak button.<br />TTS reads aloud the text successfully. |
| Extensions(Error Scenarios)       |                                                                                                                                                                                                                                                          |
| Variations(Alternative Scenarios) |                                                                                                                                                                                                                                                          |

- Change profile

|                                   |                                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Goal                              | Patron wishes to change his/her profile.                                                                                                                                                                                                                                                                                                                                                            |
| Primary Actor                     | Patron                                                                                                                                                                                                                                                                                                                                                                                              |
| Scope                             | Setting Page                                                                                                                                                                                                                                                                                                                                                                                        |
| Level                             | User                                                                                                                                                                                                                                                                                                                                                                                                |
| Precondition                      | Patron already has an account.                                                                                                                                                                                                                                                                                                                                                                      |
| Success End                       | The personal information of the patron is updated to the server.                                                                                                                                                                                                                                                                                                                                    |
| Failure End                       | Patron fails to update the personal information.                                                                                                                                                                                                                                                                                                                                                    |
| Trigger                           | Patron goes to reset password page, and enters the email address and verification number.                                                                                                                                                                                                                                                                                                           |
| Main Success Scenario             | Patron launches the app.<br />App auto login to main page.<br />Patron clicks Settings menu at the bottom menu bar.<br />Patron enters the email address and password.<br />System verifies and allows him/her to modify personal information.<br />Patron changes personal information.<br />Email verification is carried out if needed.<br />The modified information is uploaded to the server. |
| Extensions(Error Scenarios)       | Previous password is wrong. -> Patron is warned and tries again.<br />Email address is invalid. -> Patron is warned and tries again.<br />The format of new password is invalid. -> Patron is warned and tries again.                                                                                                                                                                               |
| Variations(Alternative Scenarios) |                                                                                                                                                                                                                                                                                                                                                                                                     |

- Backup personal settings

|                                   |                                                                                                                                                                                           |
| --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Goal                              | Patron wishes to backup the personal setting to the server.                                                                                                                               |
| Primary Actor                     | Patron                                                                                                                                                                                    |
| Scope                             | Setting Page                                                                                                                                                                              |
| Level                             | User                                                                                                                                                                                      |
| Precondition                      | Patron is at the setting page.                                                                                                                                                            |
| Success End                       | The personal information of the patron is updated to the server.                                                                                                                          |
| Failure End                       | Patron fails to update the personal information.                                                                                                                                          |
| Trigger                           | Patron goes to backup page.                                                                                                                                                               |
| Main Success Scenario             | Patron successfully performs backup to the server by clicking the backup now button.                                                                                                      |
| Extensions(Error Scenarios)       | No internet connection -> Patron is warned about the internet connection.<br />Personal settings are not uploaded to the server -> Patron is warned that an error occurred and try again. |
| Variations(Alternative Scenarios) |                                                                                                                                                                                           |

### User Stories / User Acceptance Criteria

- As a registered user, I can authenticate my profile and change personal settings including display settings and created symbols. I can also backup my personal settings to the server as a registered user.<br>
  Scenario :
  Given a situation where the user has finished registration/is already a registered user, when the user logs in by typing in his/her email address and password, then the user must be able to navigate to the settings screen, where he/she can change personal settings or choose to backup to the server.

- As a user who is looking for the right symbol to choose next, I can search for the specific category/symbol in mind to find the symbol.<br>
  Scenario :
  Given a situation where the user tries to find a symbol in the list to express his/her thoughts, when the user types for a specific query to search for the symbol in mind, the user must be able to easily find it in the search result.

- As a user who cannot quickly think what I should say next, I want to receive recommendations of symbols depending on my history, so that I can get assistance in communicating with others.<br>
  Scenario :
  Given a situation where the user has some symbol selecting history, when he/she goes to the symbol selection sector, then he/she is able to see symbols sorted by the recommendation algorithm.

- As a user who frequently uses a small set of symbols, I can add those symbols to my favorite list and find them easily later.<br>
  Scenario :
  Given a context where the user only uses a small set of symbols frequently, when the user touches the heart icon on the upper right of the symbol, the user can add that symbol to his/her favorite list, and later find them easily by choosing the "show favorite symbols only" menu.

- As a person with speech impairment, I want to write down my thoughts and want them to be read aloud, so that I can convey my ideas to others, using sound.<br>
  Scenario : Those with speech impairment should be able to express themselves out loud given that a person who has difficulty in uttering needs to speak aloud “help me”, when he/she writes “help me” in our app using TTS feature then the app reads aloud the phrase on behalf of him/her.

- As a user who wants to express creative thoughts, I can add new symbols to the list by uploading my own photos that I took and have them converted into symbols.<br>
  Scenario :
  Given a context where the user tries to find a symbol in the list to express his/her thoughts, but can’t find one, when the user navigates to the ‘symbol creation’ screen, uploads his/her own photo from the gallery, converts it to a form of symbol, and chooses to add it the symbol list, then that new symbol should be displayed in the list of symbols in the ‘symbol selection’ screen.

- As a user who uses different devices, I want to be able to sync my data and personalized settings across all login devices, so that I do not have to waste time manually updating my profiles.<br>
  Scenario :
  Given a situation where the user is logged in to several different devices when the app is running, the app will send the user data to the server automatically according to the time interval. Then the server will store the user data. The user can access it through different devices and receive the uploaded data.

- As a user having difficulty trying to create my own account, I can proceed to use the application in guest mode. Even as a guest, I am still able to use its key features including symbol selection/text-to-speech communication among others.<br>
  Scenario :
  Given a user who has difficulties in understanding the registration procedure, or finds it hard to proceed, when the user instead chooses to use the app in guest mode (by simply touching the ‘guest mode’ button), then the user will be able to navigate to the ‘symbol selection’ or the ‘text-to-speech’ screen, being able to use their key features without further hindrance.

## Non-functional Requirements

- Readability : Symbols and their corresponding texts should be recognized easily.
- Security: Users cannot access and/or update other users' data.
- Accessibility: All buttons should be big and easy to find. All text should be not too small.

## User Interface Requirements

### Wireframe

![wireframe](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/caf51042-10ce-4ba3-8af5-8df5a357c46d)
