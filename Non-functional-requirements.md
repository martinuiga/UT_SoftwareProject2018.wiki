Initial architectural choices are React.js + Redux (if needed) integrated into wordpress.

### Performance:
* The application should not crash while saving user's answers.
* Next question should be shown in under 2 seconds.
* The application should support different web browsers (Chrome v53.0+ and Firefox v48.0+).
* Answer to the question should be saved in under 2 seconds.
* Loading other users' answers should be done in under 5 seconds.
* Client should be able to add new question in under 5 minutes**.

### Scalability:
* The application should scale 100% with desktop, tablet and mobile screen sizes.

### Usability:
* Users should be able to learn*** the application in under 10 minutes.
* There should be a loader on the page while data is being loaded into the application.
* Application should show confirmation window when user tries to leave the question without having saved the answer.

** Client already knows what the question and if needed possible answer choices will be. Client chooses the answers' type, inserts question and if needed possible answer choices and saves the new question.

*** User understands how to answer different types of questions (multiple answer, open text answer, etc), knows how to save the answers and how to look how other users have answered the same question. User understands how to move to the next question and how to share the questions with or without the answers in Facebook.
