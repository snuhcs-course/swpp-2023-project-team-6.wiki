## Project Abstract
There are some people in our society who have impairments in production of speaking language. Our main goal is to design a service that implements AAC(Augmentative and Alternative Communication), so that such people can get assistance and communicate with others more easily. Our service SpeechBuddy has mainly two features. First, it provides a fixed set of words and symbols. Users can also add their own word-symbol pairs and manage 'favorites'. Users can choose word-symbol pairs sequentially, so that they can express their thoughts to others by showing the combination of words displayed on the screen. And most importantly they can get recommendations(predictions) of what word they would choose to speak in the context based on their history. Second, users can also type text manually and let the TTS speak. In these ways, SpeechBuddy helps both types of users; people who have difficulty in processing linguistic thoughts, and people who can write what they think properly but have trouble with speaking.
## Document Revision History

## Customer
- People who have difficulty in processing linguistic thoughts
- People who can write what they think properly but have trouble with speaking
## Competitive Landscape
There exists mobile apps that feature AAC, but apps that support Korean are rare. Also, though some apps provide word prediction, they basically rely on fixed weights.
Our service SpeechBuddy supports Korean, and features personalization through adding new symbols and performing dynamic weight updates that are used in the recommendation algorithm.
## Functional Requirements

### Use Cases
- Communicate using symbols

| | |
|---|---|
| Goal | Patron wishes to communicate with other people using symbols |
| Primary Actor | Patron |
| Scope | The service to choose symbols |
| Level | User |
| Precondition | Patron is at the screen choosing whether to sign up or to use guest mode |
| Success End | Patron expresses his/her thoughts properly |
| Failure End | Patron cannot express his/her thoughts properly |
| Trigger | Patron logs into app(guest mode is okay too) |
| Main Success Scenario | Patron registers for the account with email address, nickname, and password.<br />System verifies and creates the account.<br />Patron accesses the main screen.<br />Patron selects symbol list page.<br />Patron selects a sequence of symbols and show it to others. |
| Extensions(Error Scenarios) | Password is incorrect.<br />Email address is invalid.|
| Variations(Alternative Scenarios) | |

- Communicate using TTS

| | |
|---|---|
| Goal | Patron wishes to communicate with other people using the service that reads aloud the written text |
| Primary Actor | Patron |
| Scope | TTS service |
| Level | User |
| Precondition | Patron is at the screen choosing whether to sign up or to use guest mode |
| Success End | TTS reads aloud the user-written-text properly |
| Failure End | TTS cannot read the user-written-text properly |
| Trigger | Patron logs into app(guest mode is okay too) |
| Main Success Scenario | Patron registers for the account with email address, nickname, and password.<br />System verifies and creates the account.<br />Patron accesses the main screen.<br />Patron selects TTS page.<br />Patron writes down some text and presses the TTS speak button.<br />TTS reads aloud the text successfully. |
| Extensions(Error Scenarios) | Password is incorrect.<br />Email address is invalid.|
| Variations(Alternative Scenarios) | |

- Change profile

| | |
|---|---|
| Goal | Patron wishes to change his/her profile |
| Primary Actor | Patron |
| Scope | Setting Page |
| Level | User |
| Precondition | Patron is at the setting page |
| Success End | The personal information of the patron is updated to the server |
| Failure End | The patron fails to update the personal information |
| Trigger | Patron enters the email address and verification number |
| Main Success Scenario | Patron enters the email address and verification number.<br />System verifies and allows him/her to modify personal information.<br />Patron changes personal information.<br />The modified information is updated to the server. |
| Extensions(Error Scenarios) | Verification number is wrong.<br />Email address is invalid.|
| Variations(Alternative Scenarios) | |

### User Stories

## Non-functional Requirements

## User Interface Requirements

