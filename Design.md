## Document Revision History

> | Version | Date       | Message                             |
> | ------- | ---------- | ----------------------------------- |
> | 1.0     | 2023-10-08 | initial                             |
> | 1.1     | 2023-10-18 | edit class diagram and data models  |
> | 1.2     | 2023-10-20 | edit API                            |
> | 1.3     | 2023-11-05 | edit system design and testing plan |
> | 1.4     | 2023-11-12 | update user stories and user acceptance criteria |
> | 1.5     | 2023-11-15 | update backend class diagram and DB schema | 
> | 1.6     | 2023-11-19 | update frontend class diagram | 
> | 1.7     | 2023-12-03 | update class diagrams, DB schema |
> | 1.8     | 2023-12-10 | update class diagrams, DB schema, testing details |
> |1.9|      2023-12-10  | update backend test coverage |

## System Design

### Tech Stack

![tech_stack](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/100818542/1c9500c3-6a6e-4549-8871-d7efbf74bcdb)

### System Architecture

![system_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/100818542/6e810ee8-a75d-480e-b2f0-24f82ab60c78)

### Class Diagrams and Data Models

Frontend Class Diagram<br>
![FE class diagram](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/abc21c84-0573-43a6-b3b3-69ce448d04ee)


Backend Class Diagram<br>
![image](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/d9178cb3-654f-48f5-a277-906f01e7d536)

Database Schema<br>
![image](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/06ea40e4-446a-4e13-8359-9480a33b2764)

## Implementation Details

### API Specifications

SpeechBuddy uses RESTful API for communication between the client and the server. Implementation details can be found in [a dedicated wiki page](https://github.com/snuhcs-course/swpp-2023-project-team-6/wiki/API-Specifications) for RESTful API design.

## Testing Plan

### Unit Test

We aim to maintain a test coverage of at least 75% for both frontend and backend parts of our project, testing functions of major components of the project.<br> 
For example, in SettingsRepositoryTest, we test whether dark mode is saved when setDarkMode is called with true.<br>
The framework to be used are:

- Frontend (Android)
  - JUnit4
  - MockK (Mocking library for Kotlin)
- Backend (Django)
  - Django Unit Test Framework

### Integration Test

We plan to employ UI testing to our project as a type of integration test. Integration tests include UI test, covering correct behavior of application that can be tested on each screens.<br>
For example, in LoginScreenTest, we test whether wrong email error message is displayed when invalid email given. <br>
We used the [ComposeTestRule](https://developer.android.com/jetpack/compose/testing), a set of APIs provided by compose, to test the various interactions and behaviors of our app's UI layer.

### Coverage

Backend coverage: 87%
  

<img width="575" alt="스크린샷 2023-12-10 오후 10 26 11" src="https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/65206075/f5c72650-78fb-44d0-84e0-44d70a824672">
  


Frontend coverage:
  
  

The displayed coverage below is lower than the actual number because androidTests(including integration tests) are not included in the coverage.<br><br>
Example coverage for remote data components
![image](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/272b310e-6dda-4073-98fd-92da3f3f8e2f)

> | Component | Class Coverage   |  Method Coverage   |  Line Coverage   | 
> | -------   | ---------------- |  ----------------- | ---------------- |
> | local data models        | 100% | 93% | 94% |
> | remote data models       | 84% | 57% | 61% |
> | remote data requests     | 87% | 87% | 88% |
> | domain models            | 100% | 100% | 100% |
> | domain utils             | 100% | 100% | 100% |
> | repository               | 52% | 66% | 67% |
> | service                  | 100% | 100% | 100% |
> | ui models                | 90% | 90% | 94% |
> | utils                    | 80% | 84% | 70% |
> | viewmodel                | 59% | 67% | 66% |

### User Acceptance Test

We plan to proceed the User Acceptance Test (UAT) with the five user stories and user acceptance criteria below.

1. Related Features : Symbol selection, Next word prediction <br>
As a user who relies on symbol selection for communication and faces challenges in promptly finding the next symbol, I can benefit from next-symbol recommendation algorithm based on my usage history, so that I can enjoy a faster and more efficient communication.<br>
  Scenario : Users should experience personalized next-symbol recommendations(predictions) to enhance communication efficiency<br>
  Given that a user has frequently selected "가져와주세요" after choosing "가방" to express "가방 가져와주세요"<br>
  When he/she selects "가방" to convey "가방 가져와주세요" again<br>
  Then he/she should observe "가져와주세요" positioned on top of the symbol list, followed by subsequent symbols that are arranged based on the recommendation algorithm.

2. Related Features : Symbol selection, Search <br>
As a user who wants to look for a specific symbol to choose subsequently, I can search for a particular symbol or category in mind by typing, so that I can find the optimum symbol for me.<br>
  Scenario : Users should be able to search and find a specific symbol to express their thoughts<br>
  Given a situation where a user tries to find "더워요" symbol<br>
  When the user types "더" to search for the "더워요" symbol<br>
  Then he/she must be able to easily find the symbol in the search result.

3. Related Features : Symbol selection, Add to favorites <br>
As a user who has frequently-used set of symbols, I can add those symbols to my favorites list, so that I can find them easily later.<br>
  Scenario : Symbols that are frequently used should be more easily accessible<br>
  Given a context where a user consistently utilizes a small set of symbols<br>
  When the user touches the heart icon on the upper right of the symbol, the symbol is added to his/her favorite list<br>
  Then the user should be able to conveniently find these preferred symbols by selecting the "show favorite symbols only" menu.

4. Related Features : Text-to-speech <br>
As a user who is physically unable to produce sounds, I can write down my thoughts and make them to be read aloud using TTS feature, so that I can convey my ideas to others, using sound.<br>
  Scenario : Those with speech impairment should be able to express themselves out loud<br>
  Given that a person who has difficulty in uttering needs to attract other's attention to inform that he/she needs help<br>
  When he/she writes “도와주세요” in TTS screen of our app<br>
  Then the app should read aloud the phrase on behalf of him/her.

5. Related Features : Symbol creation <br>
As a user who wants to express creative thoughts, I can add new symbols to the symbol list by uploading my own photos and have them converted into new symbols, so that I can freely express my own ideas using new symbols.<br>
  Scenario : Users should have the ability to personalize symbol lists based on their preferences<br>
  Given a context where the user tries to find a symbol in the list to express his/her thoughts but can’t find one<br>
  When the user navigates to the ‘symbol creation’ screen, uploads his/her own photo from the gallery, provides name and category for the photo, and have them converted into a new symbol to be added into the symbol list,<br>
  Then the new symbol should be displayed in the symbol list of ‘symbol selection’ screen.