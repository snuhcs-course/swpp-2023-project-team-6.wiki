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
| | |
|---|---|
| Goal | Patron wishes to communicate with other people using symbols or the service that reads aloud the written text |
| Primary Actor | Patron |
| Scope | TTS service and the service to choose symbols |
| Level | User |
| Precondition | Patron is at the screen choosing whether to sign up or to use guest mode |
| Success End | Patron expresses his/her thoughts properly |
| Failure End | Patron cannot express his/her thoughts properly || Trigger | Patron logs into app(guest mode is okay too) |
| Main Success Scenario | Patron registers for the account with email address, nickname, and password.<br />System verifies and creates the account.|
| Extensions(Error Scenarios) | |
| Variations(Alternative Scenarios) | |

|   |   |
|---|---|
|__Bold Key__| Value1 |
| Normal Key | Value2 |
### User Stories

## Non-functional Requirements

## User Interface Requirements

