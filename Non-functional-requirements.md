Initial architectural choices are React.js + Redux (if needed) integrated into wordpress.

### Performance:
* The application should not crash while saving user's answers.
* Next question should be shown in under 2 seconds (Internet speed >15.0 Mbps).
* The application should support different web browsers (Chrome v53.0+ and Firefox v48.0+).
* Answer to the question should be saved in under 2 seconds (Internet speed >15.0 Mbps).
* Loading other users' answers should be done in under 5 seconds (Internet speed >15.0 Mbps).

### Scalability:
* The application should scale with following desktop and mobile screen sizes:
  * 1440x900px
  * 1920x1080px
  * Iphone 6/7/8 (375x667px)


### Usability:
* Client should be able to add new question in under 5 minutes**.
* Users should be able to learn*** the application in under 10 minutes.
* There should be a loader on the page while data is being loaded into the application.
* Application should show confirmation window when user tries to leave the page without saving done actions.

** Client already knows what the question and if needed possible answer choices will be. Client chooses the answers' type, inserts question and if needed possible answer choices and saves the new question.

*** User understands how to answer different types of questions (multiple answer, open text answer, etc), knows how to save the answers and how to look how other users have answered the same question. User understands how to move to the next question and how to share the questions with or without the answers in Facebook.
