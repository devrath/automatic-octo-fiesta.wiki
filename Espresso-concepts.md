| Title |
| ----- |
| [The espresso formulae](https://github.com/devrath/automatic-octo-fiesta/wiki/Annotations-in-espresso#the-espresso-formulae) |
| [Why to use `onView` instead of `findViewById`](https://github.com/devrath/automatic-octo-fiesta/wiki/Espresso-concepts#why-to-use-onview-instead-of-findviewbyid) |

### The espresso formulae

* The espresso formulae consist of three parts **`ViewMatcher`**`<--->`**`ViewAction`**`<--->`**`ViewAssertion`**
````kotlin
onView(ViewMatcher)   // Locate a view on the screen. 
.perform(ViewAction)  // Perform a action on the screen like clicking, typing etc.
.check(Assertion)     // Also we can can check that whether it works as expected.
````

### Why to use `onView` instead of `findViewById`
