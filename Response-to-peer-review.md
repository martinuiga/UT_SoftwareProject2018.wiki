Response to peer review got from Muhu Liha tulundusühistu veebipood.

Comments and advices got from the team who peer reviewed our project are marked in lighter grey sections. Answers will not be added to their comments that mark everything working as should. We will respond to the advices they gave or if there were any issues that occured.

## Comments
> The UI looks rather dull. Recommend adding some colours to at least the buttons. Also a backround colour to questions. Answering can be skipped also by leaving the answer empty and clicking the answer button.

The UI looks are rather dull because our application will not be used as a component on its own but it will be integrated into client's page. This means that as client's page looks simple and the usage of colors is small then our component should fit well into their page. That is why no colors will not be added and the looks will be kept simple.

Leaving answer empty and having the possibility to 'save' it will be reviewed by us. We have made sure that the empty answer will not harm our database as it will not be saved but we will find a solution for front end handling it also.

## Code review
> Code has very few comments, but is still easily understandable. Files are well structured.

## Installation test
> All the instructions were in the readme file.
> Only thing to add would be that Node.js should be installed on the machine beforehand and commands to be used in cmd or some other command interface.
> Otherwise no problems with getting the app up and running.
> Downloaded the repository, did the necessary commands that were written in the readme file and the application was up.

We will include the requirement of installing Node.js to the readme file to clarify installation. Commands as in how to use command interface will not be added because this is really not a place where to include tutorials how to use commands. This knowledge should be learned individually based on the system used.

## Acceptance test
> Note: Acceptance test is being run based on release notes and functional requirements/use cases. Also functional requirements 6 and 7 will not be tested as they are connected to client's WordPress and access is prohibited.

As the wordpress side is run on client's wordpress then no access to it was not given. Just for safety reasons and so that accidentally by looking through our logic they would not accidentally mess something up that could impact the whole server.

**1.As a user, I want the possibility to skip questions, so that I would not have to answer to all questions. (UC-1)**
> Were on questions form with more questions to be answered.
> Pressed the skip button. Saw the statistics of the answers. Share button was still available. Pressed the skip button again and got to the next question. All good.

**2.As a user, I want the possibility to fill the questions set multiple times, so that when I get new ideas then I can share my opinion again. (UC-2)**

> Tried to get to the "Answer again" button, but did not find it. Answered many questions multiple times as they kept repeating but that button did not show up.
> Perhaps it is not enabled yet as it is said on postconditions that user gets redirected to the welcome page after clicking it, but the welcome page is not released yet.

This functionality is considered as a minor one so it was not implemented with core use cases. It will be implemented by the end of iteration 4.

**3.As a user, I want to see the answers that other people have given to the question, so that I could get more new ideas and knowledge. (UC-3)**

> Answers were visible after doing the right steps. See below.

**3.1 As a user, I want the previous answers of an open text question to be visible right away, so that I could get inspiration for my own answer.**

> Were on an open text question and the previous answers were visible. All good.

**3.2 As a user, I want the previous answers to a multiple choice or single choice question to appear after I have given my own opinion, so that my answers wouldn’t be biased.**

> Were on a multiple choice question and a single choice question. Did not see any previous answers before I had given an answer of my own or skipped the question. Previous answers were visible after skipping or giving an answer. Also was not able to answer after pressing the skip button. All good.

**3.3 As a user, I want to see other users’ answers for multiple choice or yes/no questions if I choose not to answer to the question, so that I could get new knowledge and ideas.**

> Were on a multiple choice question and a single choice question. Skipped answering the question or left the answer empty and saw other users answers. All good. Not sure if an empty answer should go through though.

This is answered already in the Comments section above.

**4.As a user, I want the questions to appear on the screen one by one, so that I could concentrate on one question at a time. (UC-4)**

> Answered multiple questions. The questions appeared on the screen one by one. All good.

**5.As a user, I want to be able to share the questions on social media, so that I could discuss them with my friends. (UC-5)**

> The social media share button worked. Also after skipping an answer. All good.

**8.As the client, I want all the answers to be censored using a "gray list" to avoid profanities. (UC-8)**

> Tried a bad word, the censoring did not work although the word was in the "gray list". The answer just went through, there was no warning message or the availability to answer again as was written in the use case.

This functionality was working fine but as we can see then some bug has occured. This has also been taken into implementation and will be fixed in upcoming days. The problem was in the function 'contains' from Ramda.js library not always working as it should. Will be replaced with other functions.

**9.As the client, I want the users to be able to share questions on social media, so that more people would become aware of the project. (UC-9)**

> Same answer as to requirement nr 5.

## Release notes not covered by previous:
> 1. Limit short text answer length
> Text answer length is limited, it is also visible how long can it be. All good.

> 2. Ask for confirmation when skipping question with data not saved.
> Were on a multiple question form and a single choice question. Added an answer and then pressed skip. Ask for > confirmation pop-up appeared. All good.
> Were on a short text answer question. Added an answer and then pressed skip. Ask for confirmation pop-up appeared. Can confirm the bug issue #74. The next question appeared in the backround.

This issue has also been fixed by now (05.12.2018)

> 3.Continuous Integration
> Is working as seen from here: https://circleci.com/gh/martinuiga/UT_SoftwareProject2018