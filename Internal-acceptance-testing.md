## Answering to multiple-/single-select questions

### Workflow:
1. Read the question
2. Select answer choice(s)
3. Press button 'Vasta'

### Results:
* Statistics for previous answers appear (if there are any).
* Answer choices and 'Jäta vahele' button are disabled.
* I can share the question on Facebook.

### Covered use cases:
[UC-3](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-3-previous-answers-are-shown-for-each-question), [UC-4](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-4-questions-appear-on-the-screen-one-by-one), [UC-5](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-5-questions-can-be-shared-on-social-media), [UC-9](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-9-questions-can-be-shared-on-social-media)

## Answering to short-answer questions (1)

### Workflow:
1. Read the question
2. Write an answer to the text box
3. Press button 'Vasta'

### Results:
* Text input is cleared and disabled.
* 'Jäta vahele' button is disabled.
* User can share the question on Facebook.
* User can read maximum of 4 randomly selected previous answers below the question (were also shown before answering).

### Covered use cases:
[UC-3](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-3-previous-answers-are-shown-for-each-question), [UC-4](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-4-questions-appear-on-the-screen-one-by-one), [UC-5](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-5-questions-can-be-shared-on-social-media), [UC-9](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-9-questions-can-be-shared-on-social-media)

## Answering to short-answer questions (2)

### Workflow:
1. Read the question
2. Write an answer that contains a word which is included in the grey list to the text box
3. Press button 'Vasta'

### Results:
* Warning appears on the screen 'Teie vastus sisaldas sobimatuid sõnu. Teie vastust ei salvestatud.'
* After pressing button 'Selge', user can modify the answer so it would not contain bad words and save the answer.
* User can share the question on Facebook.
* User can read maximum of 4 randomly selected previous answers below the question (were also shown before answering).

### Covered use cases:
[UC-3](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-3-previous-answers-are-shown-for-each-question), [UC-4](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-4-questions-appear-on-the-screen-one-by-one), [UC-5](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-5-questions-can-be-shared-on-social-media), [UC-8](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-8-answers-are-censored-using-a-gray-list), [UC-9](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-9-questions-can-be-shared-on-social-media)

## Skipping multiple-/single-select questions (1)

### Workflow:
1. Read the question
2. Press button 'Jäta vahele ja vaata vastuseid'

### Results:
* Statistics for previous answers appear (if there are any).
* Answer choices and 'Vasta' button are disabled.
* Button 'Jäta vahele' appears in place of 'Jäta vahele ja vaata vastuseid' button.
* User can share the question on Facebook.

### Covered use cases:
[UC-1](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-1-questions-can-be-skipped), [UC-3](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-3-previous-answers-are-shown-for-each-question), [UC-4](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-4-questions-appear-on-the-screen-one-by-one), [UC-5](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-5-questions-can-be-shared-on-social-media), [UC-9](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-9-questions-can-be-shared-on-social-media)

## Skipping multiple-/single-select questions (2)

### Workflow:
1. Read the question
2. Select answer choice(s)
3. Press button 'Jäta vahele ja vaata vastuseid'

### Results:
* Confirmation appears on the screen 'Vastus ei ole salvestatud. Kas olete kindel?'
* If user presses button 'Tühista', user can save the answer and/or share the question on Facebook.
* If user presses button 'Ok':
    * Statistics for previous answers appear (if there are any).
    * Answer choices and 'Vasta' button are disabled.
    * Button 'Jäta vahele' appears in place of 'Jäta vahele ja vaata vastuseid' button.
    * User can share the question on Facebook.

### Covered use cases:
[UC-1](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-1-questions-can-be-skipped), [UC-3](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-3-previous-answers-are-shown-for-each-question), [UC-4](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-4-questions-appear-on-the-screen-one-by-one), [UC-5](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-5-questions-can-be-shared-on-social-media), [UC-9](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-9-questions-can-be-shared-on-social-media)

## Skipping short-answer questions (1)

### Workflow:
1. Read the question
2. Press button 'Jäta vahele'

### Results:
* Next question is shown

### Covered use cases:
[UC-1](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-1-questions-can-be-skipped), [UC-4](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-4-questions-appear-on-the-screen-one-by-one)

## Skipping short-answer questions (2)

### Workflow:
1. Read the question
2. Write an answer to the text box
3. Press button 'Jäta vahele'

### Results:
* Confirmation appears on the screen 'Vastus ei ole salvestatud. Kas olete kindel?'
* If user presses button 'Ok', next question is shown.
* If user presses button 'Tühista':
    * User can read maximum of 4 randomly selected previous answers below the question
    * User can share the question on Facebook
    * User can save the answer by pressing button 'Vasta'

### Covered use cases:
[UC-1](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-1-questions-can-be-skipped), [UC-3](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-3-previous-answers-are-shown-for-each-question), [UC-4](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-4-questions-appear-on-the-screen-one-by-one), [UC-5](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-5-questions-can-be-shared-on-social-media), [UC-9](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-9-questions-can-be-shared-on-social-media)

## Answering questions multiple times

### Workflow:
1. Answer of skip all questions
2. On last page press button 'Uuesti vastama'

### Results:
* First page with introductory text appears again
* User can start answering questions

### Covered use cases:
[UC-2](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-2-question-set-can-be-answered-multiple-times)

## Saving answers to csv file

### Workflow:
1. User enters link 'http://terminoloogia.ee/wp-json/db-json/export' to address bar

### Results:
* Pop-up window appears on the screen where user can select a folder in the computer where to save the csv file.
* After saving, user can open the file with, for example, Excel.

### Covered use cases:
[UC-7](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-7-answers-can-be-saved)

## Adding new question

### Workflow:
1. Client logs in to the terminoloogia.ee WordPress admin page
2. Client chooses 'Questions' from the left menu
3. Client presses button 'Lisa uus'
4. Client fills in the field 'Sisesta siia pealkiri' with the text of the question
5. Client makes a tick to the checkbox in front of a choice about which type of answer should the question have
6. In case of multiple- or single-select questions client fills in the field 'Eralda vastusevariandid ";"' with the answer choices
7. Client presses button 'Avalda'

### Results:
* Added question can be seen in the questions list.
* Added question appears in the application in the questions set after refreshing the application page.

### Covered use cases:
[UC-6](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-6-questions-can-be-added-edited-and-deleted)

## Editing question

### Workflow:
1. Client logs in to the terminoloogia.ee WordPress admin page
2. Client chooses 'Questions' from the left menu
3. Client moves mouse over the wanted question
4. Client presses button 'Muuda'
5. Client can do actions described in points 4-6 under previous test
6. Client presses button 'Uuenda'

### Results:
* Edited question can be seen in the questions list.
* Edited question updates in the application in the questions set after refreshing the application page.

### Covered use cases:
[UC-6](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-6-questions-can-be-added-edited-and-deleted)

## Deleting question

### Workflow:
1. Client logs in to the terminoloogia.ee WordPress admin page
2. Client chooses 'Questions' from the left menu
3. Client moves mouse over the wanted question
4. Client presses button 'Prügikasti'

### Results:
* Deleted question is removed from the questions list.
* Deleted question dissapears from the application from the questions set after refreshing the application page.

### Covered use cases:
[UC-6](https://github.com/martinuiga/UT_SoftwareProject2018/wiki/Use-cases#uc-6-questions-can-be-added-edited-and-deleted)