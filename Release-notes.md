# 2nd iteration

## Supported features of the system
* Questions are presented one by one
* System shows question text
* System shows answer options in case of a single select answer question
* System shows answer options in case of a multiple select answer question
* System shows text box in case of a short text answer question
* User can select only one answer choice in case of a single select answer question
* User can select multiple answer choices in case of a multiple select answer question
* User can write answer into the text box in case of a short text answer question
* Pressing 'Järgmine' button shows next question

## List of issues implemented
* [Set up CI environment](https://github.com/martinuiga/UT_SoftwareProject2018/issues/3)
* [Fetch data from WP api](https://github.com/martinuiga/UT_SoftwareProject2018/issues/2)
* [Implement Question component](https://github.com/martinuiga/UT_SoftwareProject2018/issues/25)
* [Create component for open text answer](https://github.com/martinuiga/UT_SoftwareProject2018/issues/11)
* [Create component for multiple answers](https://github.com/martinuiga/UT_SoftwareProject2018/issues/12)
* [Create separate component for single select answer](https://github.com/martinuiga/UT_SoftwareProject2018/issues/13)
* [Upgrade material-ui to version 3.1.2](https://github.com/martinuiga/UT_SoftwareProject2018/issues/26)
* [Improve main layout of QuestionForm](https://github.com/martinuiga/UT_SoftwareProject2018/issues/27)
* [QuestionForm renders correct component based on question type](https://github.com/martinuiga/UT_SoftwareProject2018/issues/29)
* [Data fetched from API structured into a variable](https://github.com/martinuiga/UT_SoftwareProject2018/issues/32)
* [Small fixes to customize project](https://github.com/martinuiga/UT_SoftwareProject2018/issues/33)
* [Include Ramda.js in project](https://github.com/martinuiga/UT_SoftwareProject2018/issues/35)
* [Limit short text answer length](https://github.com/martinuiga/UT_SoftwareProject2018/issues/49)
* [Implement next question button](https://github.com/martinuiga/UT_SoftwareProject2018/issues/23)

## List of problems/bugs detected and half implemented issues
No issue has been left half implemented. 

There is a problem with the herokuapp taking too long to load the webpage when entering it first time in the browser. Have to check whether this lack of speed has something to do with our application or it is the problem of the system itself and cannot be fixed from our side. [According issue](https://github.com/martinuiga/UT_SoftwareProject2018/issues/59)

## Bugs/problems fixed from previous iteration
As there were no bugs or problems detected in previous iteration, then no related fixes have been done.


# 3rd iteration

## List of issues implemented
* [Disable answer choices if skip button has been clicked](https://github.com/martinuiga/UT_SoftwareProject2018/issues/70)
* [Change application to listen to client's WP to fetch questions](https://github.com/martinuiga/UT_SoftwareProject2018/issues/60)
* [Herokuapp takes very long time to open ](https://github.com/martinuiga/UT_SoftwareProject2018/issues/59)
* [Open text box answer needs to be censored using the gray list](https://github.com/martinuiga/UT_SoftwareProject2018/issues/54)
* [Implement skip questions button](https://github.com/martinuiga/UT_SoftwareProject2018/issues/50)
* [Show previous answers for single select question](https://github.com/martinuiga/UT_SoftwareProject2018/issues/44)
* [Show previous answers for open text answer question](https://github.com/martinuiga/UT_SoftwareProject2018/issues/43)
* [Show previous answers for multiple select question](https://github.com/martinuiga/UT_SoftwareProject2018/issues/42)
* [Ask for confirmation when skipping question with data not saved](https://github.com/martinuiga/UT_SoftwareProject2018/issues/40)
* [Implement next question button](https://github.com/martinuiga/UT_SoftwareProject2018/issues/24)
* [Implement share question on social media button](https://github.com/martinuiga/UT_SoftwareProject2018/issues/21)
* [Load previous answers](https://github.com/martinuiga/UT_SoftwareProject2018/issues/19)
* [Send answers to wp, implement 'save answer' button](https://github.com/martinuiga/UT_SoftwareProject2018/issues/15)
* [Export database data as CSV file](https://github.com/martinuiga/UT_SoftwareProject2018/issues/55)

## List of problems/bugs detected and half implemented issues
* In case of a multiple select question, there isn't shown a confirmation window when user wants to skip question without saving answers. [Issue #73](https://github.com/martinuiga/UT_SoftwareProject2018/issues/73)
* In case of a short answer question, next question is shown already in the background if the confirmation window is shown when user wants to skip the question without saving answers. [Issue #74](https://github.com/martinuiga/UT_SoftwareProject2018/issues/74)

## Bugs/problems fixed from previous iteration
There were no certain bugs to be fixed.
We analyzed the situation of Heroku app loading a bit too long when opening the app for the first time. Explanation under the issue: [Herokuapp takes very long time to open ](https://github.com/martinuiga/UT_SoftwareProject2018/issues/59)

# 4th iteration

## List of issues implemented

* [Create descriptive welcome page for the questions set](https://github.com/martinuiga/UT_SoftwareProject2018/issues/39)
* [Create final page of questions set](https://github.com/martinuiga/UT_SoftwareProject2018/issues/45)
* [Previous answers should be shown after pressing 'Salvesta'](https://github.com/martinuiga/UT_SoftwareProject2018/issues/77)
* [New question is shown in background when skipping short answer question without answer saved](https://github.com/martinuiga/UT_SoftwareProject2018/issues/74)
* [Confirmation window doesn't show for multiple select question](https://github.com/martinuiga/UT_SoftwareProject2018/issues/73)
* [Alter curse words into a static list](https://github.com/martinuiga/UT_SoftwareProject2018/issues/85)
* [Fix showing warning when saving answer which includes inappropriate words](https://github.com/martinuiga/UT_SoftwareProject2018/issues/82)
* [Improve censoring open text answer to handle punctuation marks and uppercase words](https://github.com/martinuiga/UT_SoftwareProject2018/issues/87)
* [Change sharable link to client's page's link](https://github.com/martinuiga/UT_SoftwareProject2018/issues/80)
* [Use client's wordpress database for saving answers and loading answers and questions](https://github.com/martinuiga/UT_SoftwareProject2018/issues/78)
* [Client can download a csv file with database's information](https://github.com/martinuiga/UT_SoftwareProject2018/issues/55)
* [Fix encoding issues](https://github.com/martinuiga/UT_SoftwareProject2018/issues/75)
* [Safety: SQL statements shouldn't be insertable from text box](https://github.com/martinuiga/UT_SoftwareProject2018/issues/52)
* [Internal acceptance testing](https://github.com/martinuiga/UT_SoftwareProject2018/issues/57)
* [Non-functional requirements verification](https://github.com/martinuiga/UT_SoftwareProject2018/issues/58)

## List of problems/bugs detected and half implemented issues
* The button for sharing the application on facebook stopped working when the application was integrated into the client's wordpress page _(Uncaught (in promise) Error: Facebook is not initialized. Wait for isReady)_. [Issue #92](https://github.com/martinuiga/UT_SoftwareProject2018/issues/92)

## Bugs/problems fixed from previous iteration
* Fixed: In case of a multiple select question, there isn't shown a confirmation window when user wants to skip question without saving answers. [Issue #73](https://github.com/martinuiga/UT_SoftwareProject2018/issues/73)
* Fixed: In case of a short answer question, next question is shown already in the background if the confirmation window is shown when user wants to skip the question without saving answers. [Issue #74](https://github.com/martinuiga/UT_SoftwareProject2018/issues/74)