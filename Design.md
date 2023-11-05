## Document Revision History
> | Version   | Date            | Message                                                               |
> |-----------|-----------------|-----------------------------------------------------------------------|
> | 1.0       | 2023-10-08      | initial                                                               |
> | 1.1       | 2023-10-18      | edit class diagram and data models                                    |
> | 1.2       | 2023-10-20      | edit API                                                              |
> | 1.3       | 2023-11-05      | edit system design and testing plan                                   |

## System Design

### Tech Stack
![tech_stack](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/100818542/1c9500c3-6a6e-4549-8871-d7efbf74bcdb)

### System Architecture
![system_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/100818542/6e810ee8-a75d-480e-b2f0-24f82ab60c78)

### Class Diagrams and Data Models
![frontend_class_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/29268973/52960bac-4365-4597-8a97-e073171480b3)

![backend_class_diagram](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/488afa5c-300b-47a7-908c-8f9cba37b378)

![data_models](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/29268973/6fa84996-1d29-4bdc-a2e2-5bc38e1e062f)

## Implementation Details
### API Specifications

SpeechBuddy uses RESTful API for communication between the client and the server. Implementation details can be found in [a dedicated wiki page](https://github.com/snuhcs-course/swpp-2023-project-team-6/wiki/API-Specifications) for RESTful API design.

## Testing Plan

We aim to maintain a test coverage of at least 80% for both frontend and backend parts of our project. The framework to be used are:
* Frontend (Android)
  * JUnit4
  * MockK (Mocking library for Kotlin)
* Backend (Django)
  * Django Unit Test Framework

### Integration Test

We plan to employ UI testing to our project as a type of integration test. We will use the [ComposeTestRule](https://developer.android.com/jetpack/compose/testing), a set of APIs provided by compose, to test the various interactions and behaviors of our app's UI layer.

### User Acceptance Test

1. Related Features : 
* User Acceptance Criteria
  * (Given) 
  * (When) 
  * (Then) 

2. Related Features : 
* User Acceptance Criteria
  * (Given) 
  * (When) 
  * (Then) 

 
