# Code review

They have used a mix of English and Estonian in variable names (e.g inputSumma). It is not a good practice and I suggest using only English for writing the code.

I quite don't understand which classes they have fully written themselves as most of them have stackOverFlow link in comment at the top of the class. I assume that these are the 5 classes right under the math_app directory.

Classes shouldn't contain _ in them, e.g Interest_Calculator.java -> InterestCalculator.java

In MainActivity.java the "KLASS*" seem to be constants so they should be final to avoid issues in the future.

Random commented code blocks appear in the middle of a class and there should be some logging done to avoid debugging issues in the future.

In quadratic_calculator_activity there are access specifiers missing for the variables. What are variables x1 and x2? They should be described. System.out.print's are left into the code.

Instead of concatenating strings they should use StringBuilder which is much more efficient.

Overall code is easy to read and follow. 

# Installation test

**We were given these instructions from their Wiki page Iteration 3:**
* Application APK (app-release.apk) file is found in release source code (mathApp-iteration_3/app/release/app-release.apk).
* Alternatively it can be downloaded from [here](https://files.fm/u/g4mzrva6).
* Source code can be downloaded in mobile devices with RARLab application, which also gives access to APK file for execution.

In addition, they wrote us that the apk file can be run in an Android phone. Since none of us don't have an Android phone, we had to look for other options how to run the application. With the help of Google, one member of us downloaded Android Studio for Windows. The installation and setup took about 1 hour and we wish we had known it before we started the review.

Then the member had to follow these instructions from the site found when googled how to run apk files.
> Since there’s no Play Store, you need to do some file management. Take the APK you want to install (be it Google’s app package or something else) and drop the file into the tools folder in your SDK directory. Then use the command prompt while your AVD is running to enter (in that directory) adb install filename.apk. The app should be added to the app list of your virtual device.

Team didn't gave us any instructions how to get the apk file running and the instructions from the site weren't quite clear aswell as the member was struggling to find the correct directories.

Eventually got a lot of help from [here](https://stackoverflow.com/questions/17167636/how-to-install-an-apk-on-the-emulator-in-android-studio) and after that got the application running on Android Studio.

Alternatively, some of us used the page of appetize.io to test the application so we would not have to download any extra program to our computers.

# Acceptance test

We suggest adding units also behind 'summa' and 'periood' in 'intressi kalkulaator' because right now we don't understand whether to enter the period in months or years on in something else.

**UC-1: Solving a quadratic equation**
Everything works as described. Calculator calculates correct values for the x-s if values are inserted and shows message 'Lahendid puuduvad' in case any of the input values is missing.

**UC-2: Adding a definition to favourites**
It is a bit confusing where the definition should be placed that can be added to favourites. We searched for the heart button described but could not see it on any page we opened. Looking at the projects Issues we understand that this functionality is probably not yet implemented.

**UC-3: Reporting a problem**

_Using Nexus 5X, OS Oreo 8.1.0_

We don't know whether 'Saada' button does anything because no confirmation is shown and we are not redirected back to the definition page.

[Also the text is kind of floating above the text field line.](https://imgur.com/a/tbYJ2ek)

**UC-4: Open-source software notification**
For testing was used appetize.io app and Nexus 9 with android 9.0. No notification about the software being open-source showed up. Based on the project's wiki it is probably also not implemented.

**UC-5: Searching for definition**
The appetize.io app was used for testing. The use case was tested with Nexus-5 running Android 7.1. Everything worked as was described in the main scenario. When such a word was inserted into the search box, that didn't match any definitions, no results appeared underneath (as was expected) and when the search icon was clicked again, the search menu was closed and the user was once again on the main page. It might be good to notify the user, when the definition they were looking for doesn't exist on the app.

**UC-6: Using interest calculator**
The appetize.io app was used for testing. The use case was tested with Nexus-5 running Android 7.1. There seems to be a small error on their wiki page. Under the 4th step in the main scenario, the interest calculator is specified as "Ruutvõrrandite kalkulaator" rather than "Intressikalkulaator". 
Both calculators exist in the app so "Intressikalkulaator" was opened for testing. Everything worked according to the main scenario. Both calculated values appeared on the screen as soon as all fields had been filled. When comparing the results to other interest calculators found online, the numbers seemed to be correct. However, it is unclear, what the unit of the period is. It might be a good idea to specify, whether the period should be given in months/weeks/years etc.

**UC-7: Using menu on tablet**
Assuming that it is supposed to be UC-7 not 5 as marked on their wiki page.

This UC seems to be working but with some issues. When you search for "Skaala" and click to open it, it will open the "Plaanimõõt" sheet. If you try to open "plaanimõõt" from the search bar the application crashes or opens again a wrong sheet.