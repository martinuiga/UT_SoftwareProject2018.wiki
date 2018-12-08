## UC-1 Questions can be skipped

### Related requirements
FR1: As a user, I want the possibility to skip questions, so that I would not have to answer to all questions

### Preconditions
* User is on questions form
* User has still 2 or more questions to be answered

### Primary actor
* User

### Actor's goal
* Leave the current question unanswered and move on to the next one without losing the possibility to see previous answers and share the question on facebook.

### Main scenario
1. User reads the question
2. User does not write an answer and presses Skip button

### Alternative scenario(s)
* If user answers the question and presses Skip button then written answer will not be saved and user will be able to share the question on facebook. In case of a multiple or single select answer, the user will also see the statistics for previous answers to that question.

### Postconditions
* In case of a multiple select or single select answer, the user will be shown the statistics for previous answers to that question
* The user will have the chance to share the question on facebook
* The user can move on to the next question

### Corresponding [prototype](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Prototype) images
* Single/multiple select: images #2, #3
* Text answer: images #4, #5

### Related issues:
* [Implement skip question button](https://github.com/martinuiga/UT_SoftwareProject2018/issues/50)
* [Ask for confirmation when skipping question without data being saved](https://github.com/martinuiga/UT_SoftwareProject2018/issues/40)

<br>

## UC-2 Question set can be answered multiple times

### Related requirements
FR2: As a user, I want the possibility to fill the questions set multiple times, so that when I get new ideas then I can share my opinion again

### Preconditions
* User has completed answering the questions and is currently on the last page.

### Primary actor
* User

### Actor's goal
* Answer all or some of the questions from the same question set again.

### Main scenario
1. User clicks the "Answer again" button.

### Alternative scenario(s)
* If user changes his mind about answering the questions again, the user will close the question set.

### Postconditions
* The user gets redirected to the welcome page of the question set and can answer the questions again.

### Corresponding [prototype](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Prototype) images
* Image #8

### Related issues:
* [Create final page of questions set](https://github.com/martinuiga/UT_SoftwareProject2018/issues/45)

<br>

## UC-3 Previous answers are shown for each question

### Related requirements
FR3: As a user, I want to see the answers that other people have given to the question, so that I could get more new ideas and knowledge

  FR3.1: As a user, I want the previous answers of an open text question to be visible right away, so that I could 
   get inspiration for my own answer.

  FR3.2: As a user, I want the previous answers to a multiple choice or single choice question to appear after I 
   have given my own opinion, so that my answers wouldn’t be biased.

  FR3.3: As a user, I want to see other users’ answers if I choose not to answer to the question, so that I could 
   get new knowledge and ideas.

### Preconditions
* User is on the questions form
* User has been presented with a new question.

### Primary actor
* User

### Actor's goal
* See the answers that other people have previously given to that question.

### Main scenario
1. User reads the question

   3.1 In case of an open text answer type question, the user looks at the bottom of the page (scrolls if 
   necessary).

   3.2 In case of a multiple or single select question, the user clicks "Salvesta" button.

   3.3 User clicks "Jäta vahele ja vaata vastuseid" button.

### Alternative scenario(s)
None

### Postconditions
   3.1 The user sees four randomly selected previous answers in case of an open text type question.
   3.2 The user sees the statistics for previous answer in case on multiple or single select questions.
   3.3 User sees previous answers based on question type.

### Corresponding [prototype](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Prototype) images
* Single/multiple select: image #2
* Text answer: images #4, #5

### Related issues:
* [Show previous answers for single select question](https://github.com/martinuiga/UT_SoftwareProject2018/issues/44)
* [Show previous answers for open text answer question](https://github.com/martinuiga/UT_SoftwareProject2018/issues/43)
* [Show previous answers for multiple select question](https://github.com/martinuiga/UT_SoftwareProject2018/issues/42)
* [Load previous answers](https://github.com/martinuiga/UT_SoftwareProject2018/issues/19)

<br>

## UC-4 Questions appear on the screen one by one

### Related requirements
FR4: As a user, I want the questions to appear on the screen one by one, so that I could concentrate on one question at a time

### Preconditions
* User has opened the questions form
* User has at least one more question to answer

### Primary actor
* User

### Actor's goal
* Read (and answer) questions one by one so that other questions would not distract him/her.

### Main scenario
1.1 If user is on the welcome page, he will click the "Start answering" button.
1.2 If user is already viewing a question, he will click the "Save" or "Skip" and "Continue" buttons.

### Alternative scenario(s)
* If user has reached the end of the question set, then the ending page will be displayed, instead of a new question.

### Postconditions
* The previous question (or the welcome page) will disappear and the user will be redirected to a new question.

### Corresponding [prototype](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Prototype) images
* Images #1, #2

### Related issues:
* [Fetch data from WP api](https://github.com/martinuiga/UT_SoftwareProject2018/issues/2)
* [Data fetched from API needs to be structured into variable](https://github.com/martinuiga/UT_SoftwareProject2018/issues/32)
* [Implement Question component](https://github.com/martinuiga/UT_SoftwareProject2018/issues/25)
* [Improve main layout of QuestionForm](https://github.com/martinuiga/UT_SoftwareProject2018/issues/27)
* [Implement QuestionForm to render correct components based on question type](https://github.com/martinuiga/UT_SoftwareProject2018/issues/29)
* [Implement next question button](https://github.com/martinuiga/UT_SoftwareProject2018/issues/23)
* [Create component for open text answer](https://github.com/martinuiga/UT_SoftwareProject2018/issues/11)
* [Create component for multiple answers](https://github.com/martinuiga/UT_SoftwareProject2018/issues/12)
* [Create component for single select answer](https://github.com/martinuiga/UT_SoftwareProject2018/issues/13)

<br>

## UC-5 Questions can be shared on social media.

### Related requirements
FR5: As a user, I want to be able to share my answers on social media, so that I could discuss them with my friends

### Preconditions
* User is on questions form
* User has clicked either "Save your answer" or "Skip" button.

### Primary actor
* User

### Actor's goal
* Share a certain question on social media (facebook) without his or her own answer.

### Main scenario
1. User clicks the share on social media button.
2. User has to sign in to facebook in order to share
3. Facebook provides the possibility to share to own timeline, friends timeline, a group, an event or as a private message. Possible to add own custom message besides the sharable link.
4. User confirms sharing by clicking on the send/share button.
5. Pop-up window gets closed automatically
6. User can continue answering/skipping questions

### Alternative scenario(s)
* If the user does not want to share the question, he will click "Continue" and move on to the next question of finish answering the question set.

### Postconditions
* The question has been shared on social media (facebook).
* The user can click "Continue" and move on to the next question.

### Corresponding [prototype](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Prototype) images
* Single/multiple select: image #3
* Text answer: image #5

### Related issues:
* [Implement share question on social media button](https://github.com/martinuiga/UT_SoftwareProject2018/issues/21)

<br>

## UC-6 Questions can be added, edited and deleted.
***

### Related requirements
FR6: As the client, I want to be able to modify the questions in the program, so that I could replace old questions with new ones.
   FR 6.1 As the client, I want to be able to adjust the size of the questions set, so that I would not have to present same number of questions all the time.

   6.2 As the client, I want to be able to delete questions one by one, so that I would not have to delete the whole questions set if I only want to delete one question.

   6.3 As the client, I want to be able to create questions with different types of answering forms (yes/no, multiple choice, open text form), so that I could get the most relevant info from each answer.


### Preconditions
* User is logged in to the Wordpress admin panel.
* User is under the 'Questions' tab at the admin panel.

### Primary actor
* User

### Actor's goal
* Add/Change/Delete a certain question. 

### Main scenarios

**Add**
1. User clicks to add a new question.
2. User fills the form and submits the question.

**Change**
1. User clicks to edit a question.
2. User changes the fields and clicks to update.

**Delete**
1. User clicks to delete the question.
2. User clicks OK on the double-check of deleting the question.

### Alternative scenario(s)
* If the user doesn't want to add the question then they will press 'Discard' at the question form page.
* If the user doesn't want to delete the question then they will discard the deletion at the double-checking part.
* If the user doesn't want to change the question then they will press discard button at the changing part of the question.

### Postconditions
* Questions are updated.
* New questions are displayed on the page / deleted ones will dissapear / changed ones will be changed.

### Corresponding [prototype](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Prototype) images
* Questions addition/edit/delete: image #9

### Related issues:
* [Question creation configuration](https://github.com/martinuiga/UT_SoftwareProject2018/issues/7)

<br>

## UC-7 Answers can be saved
***

### Related requirements
FR7: As the client, I want all given answers to be saved, so that I could analyze them later on.


### Preconditions
* User is logged in to the Wordpress admin panel.
* User is under the database view.

### Primary actor
* User

### Actor's goal
* Save a .csv file with all the answers to the questions.

### Main scenario
1. User is at the database view and clicks 'Export'.
2. User chooses filetype of '.csv'.

### Alternative scenario(s)
* If something goes wrong a error message will be displayed.

### Postconditions
* A '.csv' file of all the questions and answers will be saved to users device.

### Corresponding [prototype](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Prototype) images
* Saving answers: image #10

### Related issues:
* [Saving all the answers](https://github.com/martinuiga/UT_SoftwareProject2018/issues/55)

<br>

## UC-8 Answers are censored using a "gray list"

### Related requirements
FR8: As the client, I want all the answers to be censored using a "gray list" to avoid profanities. 

### Preconditions
* User is on questions form
* User is answering question with open text form
* User has not yet written an answer

### Primary actor
* User

### Actor's goal
* Save an answer that contains profanities.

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
* The answer containing inappropriate language will not be saved
* The user can try to answer again or skip the question.

### Corresponding [prototype](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Prototype) images
* Images #6, #7

### Related issues:
* [Open text box answer needs to be censored using the gray list](https://github.com/martinuiga/UT_SoftwareProject2018/issues/54)

<br>

## UC-9 Questions can be shared on social media

### Related requirements
FR9: As the client, I want the users to be able to share questions on social media, so that more people would become aware of the project.

Further details same as in UC-5.