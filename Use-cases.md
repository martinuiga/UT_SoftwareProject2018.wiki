## UC-1 Questions can be skipped

### Related requirements
* 1

### Preconditions
* User is on questions form

* User has still 2 or more questions to be answered

### Primary actor
* User

### Actor's goal
* Leave the current question unanswered and move on to the next one without losing the possibility to see previous answers and share the question on social media.

### Main scenario
1. User reads the question
2. User does not write an answer and presses Skip button

### Alternative scenario(s)
* If user answers the question and presses Skip button then written answer will not be saved and user will be able to share the question on social media. In case of a multiple or single select answer, the user will also see the statistics for previous answers to that question.

### Postconditions
* In case of a multiple select or single select answer, the user will be shown the statistics for previous answers to that question.
* The user will have the chance to share the question on social media.


## UC-8 Answers are censored using a "gray list"

### Related requirements
* 8

### Preconditions
* User is on questions form

* User is answering question with open text form

* User has not yet written an answer

### Primary actor
* User

### Actor's goal
*

### Main scenario
1. User reads the question
2. User writes the answer to a text box using one or more words from the "gray list"
3. User presses Save button
4. Answer gets checked based on the "gray list"
5. User gets informed about the usage of bad words
6. User's answer will not be saved
7. User has the opportunity to modify previous answer
8. If user still uses bad words then scenario continues from (3), otherwise answer will be saved.

### Alternative scenario(s)
* If user does not use words from the "gray list" then answer gets saved straight away.

* If user leaves the page without saving then written answer will disappear.

* User skips the question without answering

### Postconditions
*