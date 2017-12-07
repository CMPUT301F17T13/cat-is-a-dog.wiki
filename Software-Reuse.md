The Habits Tracker uses code from 3rd party libraries. Here are the libraries and their reason for usage:
* [Firebase](https://firebase.google.com/): the Google authentication and cloud data store is handled by Firebase. It is a cross-platform backend platform suited for mobile and web development.
* [JUnit](http://junit.org/): our unit tests for model classes are run with JUnit.
* [Espresso](https://developer.android.com/training/testing/espresso/index.html): our UI tests are run with Espresso, an Android tool.
* [Butterknife](http://jakewharton.github.io/butterknife/): we use Butterknife to simplify linkages between view IDs and View objects in code.
* [Joda Time](http://www.joda.org/joda-time/): we use Joda Time instead of Java date and time classes to handle storage and manipulation of date objects.
* [Weekdays Buttons Bar](https://github.com/TouchBoarder/weekdays-buttons-bar): a UI widget for selecting days of the week.
* [Android-GraphView](http://www.android-graphview.org/): a library for programmatically creating graphs, such as a line, bar, and scatter