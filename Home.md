Welcome to the automatic-octo-fiesta wiki!

| Applications |
| ------------ |
| [RecepieApp](https://github.com/devrath/automatic-octo-fiesta/wiki#recepieapp) |
| [RobotPatternLoginFlow](https://github.com/devrath/automatic-octo-fiesta/wiki#robotpatternloginflow) |
| [MovieGridFakeTestDemo](https://github.com/devrath/automatic-octo-fiesta/wiki#moviegridfaketestdemo) |
| [UserRegistration](https://github.com/devrath/automatic-octo-fiesta/wiki#userregistration) |


| **`Useful Test Libraries`** | **`Description`** | **`Online link`** |
| --------------------- | ----------- | ------------------------------|
| **Google fluent assertions** | `Truth - Fluent assertions for Java and Android` | [website](https://truth.dev/) |
| **MockWebServer** | `This is used to simulate the remote API locally for instrumentation tests` | [website](https://github.com/square/okhttp/tree/master/mockwebserver) |
| **MockK** | `Helpful for writing unit tests similar to espresso with pure kotlin based DSL` | [website](https://mockk.io/ANDROID.html) |


| About Unit Testing | Test doubles | Templates in test | Test Patterns | Code coverage |
| ------- | ------- | ------- | -------- | -------- |
| [Why testing is Essential](https://github.com/devrath/automatic-octo-fiesta/wiki/Why-testing-is-Essential) | [What is a test double, why we need it](https://github.com/devrath/automatic-octo-fiesta/wiki/What-is-a-test-double,-why-we-need-it) | [**`AAA-Templete`**](https://github.com/devrath/automatic-octo-fiesta/wiki/AAA-Templete) | [Robot Pattern](https://github.com/devrath/automatic-octo-fiesta/wiki/Robot-Pattern) | [JaCoCo](https://github.com/devrath/automatic-octo-fiesta/wiki/JaCoCo) |
| [Testing Pyramid](https://github.com/devrath/automatic-octo-fiesta/wiki/Testing-Pyramid) | [What is mock](https://github.com/devrath/automatic-octo-fiesta/wiki/What-are-mocks) | | |
| [Segregating the tests in android](https://github.com/devrath/automatic-octo-fiesta/wiki/Segregating-the-tests-in-android) | [What is stub](https://github.com/devrath/automatic-octo-fiesta/wiki/What-is-stub) | | |
| [Good practices in testing](https://github.com/devrath/automatic-octo-fiesta/wiki/Good-practices-in-testing) | [What is fake](https://github.com/devrath/automatic-octo-fiesta/wiki/What-is-fake) | | |
| [Annotations Explained](https://github.com/devrath/automatic-octo-fiesta/wiki/Annotations-Explained) | [What is spying](https://github.com/devrath/automatic-octo-fiesta/wiki/What-is-spying) | | |

| Rules used in testing | Testing Coroutines | Using local server | Local DB |
| ------------ | ------------------ | ------------------ | ------------------------------ |
| [What is InstantTaskExecutorRule](https://github.com/devrath/automatic-octo-fiesta/wiki/What-is-InstantTaskExecutorRule) | [Using runBlockingTest](https://github.com/devrath/automatic-octo-fiesta/wiki/Using-runBlockingTest) | [MockWebServer](https://github.com/devrath/automatic-octo-fiesta/wiki/MockWebServer-for-instrumentation-tests) | [Unit tests on RoomDB](https://github.com/devrath/automatic-octo-fiesta/wiki/Unit-tests-on-RoomDB) |
| [What is ActivityTestRule](https://github.com/devrath/automatic-octo-fiesta/wiki/What-is-ActivityTestRule) | [Using TestCoroutineDispatcher](https://github.com/devrath/automatic-octo-fiesta/wiki/Using-TestCoroutineDispatcher) |  

| About MockK | Espresso |
| ------- | ------- |
| [Official Website of MockK](https://mockk.io/ANDROID.html) | [Espresso concepts](https://github.com/devrath/automatic-octo-fiesta/wiki/Espresso-concepts) |
| [Checking if the function call in the view model is invoked](https://github.com/devrath/automatic-octo-fiesta/wiki/Checking-if-the-function-call-in-the-view-model-is-invoked) | [Annotations in espresso](https://github.com/devrath/automatic-octo-fiesta/wiki/Annotations-in-espresso) |
| [Checking if a method in the API interface is called](https://github.com/devrath/automatic-octo-fiesta/wiki/Checking-if-a-method-in-the-API-interface-is-called) | [Espresso Settings](https://github.com/devrath/automatic-octo-fiesta/wiki/Espresso-settings) |
| [Boilerplate code to make threading work on the coroutines in the mockK](https://github.com/devrath/automatic-octo-fiesta/wiki/Boiler-plate-code-to-make-threading-work-on-the-coroutines-in-the-mockK) | [Espresso Cheat Sheet](https://github.com/devrath/automatic-octo-fiesta/wiki/Espresso-Cheat-sheet) |
| [How to mock classes that are not built using the dependency injection principles](https://github.com/devrath/automatic-octo-fiesta/wiki/How-to-mock-classes-that-are-not-built-using-the-dependency-injection-principles) | [Hamcrest Cheat Sheet](https://github.com/devrath/automatic-octo-fiesta/wiki/Hamcrest-Cheat-sheet) |
| | [Espresso test Recorder](https://github.com/devrath/automatic-octo-fiesta/wiki/Espresso-Test-Recorder) | 


## Applications

### *`RecepieApp`*

`Description`: In this application, There are some recipes in assets, we need to parse the recipes and display them in a list view, and on click of each row in the recipe list we need to display a detailed screen of that recipe and we can set the recipe as favorite and store the selection in shared preferences.

* In this application, we learn how to use the espresso tool both in Instrumentation and unit test
* How to set up a custom test runner
* How to use the robot pattern
* How to test function elements that involve context

### *`RobotPatternLoginFlow`*

`Description`: In this application, we have a `login screen` that takes `email` and `password` as input, There are few validations present in it based on proper input of `user-name` and `password` the user is allowed to the home page. For these scenarios, we have written `robot-pattern` based test cases. 
* Here we basically demonstrate how to use the `robot-pattern` for writing the test cases.

### *`MovieGridFakeTestDemo`*
`Description`: In this application, We are listing the list of movies in a grid view by fetching it from the server. We will be using the concept of fakes to demonstrate how to use unit testing for testing the service layers
* Here we are using the mock server from espresso to run an instrumentation test. This is helpful to run tests without having a dependency on the external server.

### *`UserRegistration`*
`Description`: In this application, we are unit testing a form and we have a certain number of validations for successful registration. There is no UI for this but their util file for which we are writing the unit test cases here.
* We have used the google truth assertions for checking our assertions.


***