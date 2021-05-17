| Topic |
| ----- |
| [Adding an instrumentation runner](https://github.com/devrath/automatic-octo-fiesta/wiki/Espresso-blocks#adding-an-instrumentation-runner) |
| [Adding the espresso dependency](https://github.com/devrath/automatic-octo-fiesta/wiki/Espresso-blocks#adding-the-espresso-dependency) |

### Adding an instrumentation runner

`testInstrumentationRunner "androidx.test.runner.AndroidJUnitRunner"`

* This is the default runner we will be using to exercise the UI, It means `performing click`, `performing swipe` Etc.. 

### Adding the espresso dependency

`androidTestImplementation 'androidx.test.espresso:espresso-core:3.3.0'`

* Above line is the dependency needed for running the espresso tests.