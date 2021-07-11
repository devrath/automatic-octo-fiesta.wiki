| **`Contents`** |
| -------------- |
| [Creating a Fake repository](https://github.com/devrath/automatic-octo-fiesta/wiki/Application---ShoppingApp#creating-a-fake-repository) |





## Creating a Fake repository 
1. We create a fake repository when we can `swap` between a `real repository` and a `fake repository` depending on our usage.
2. We use a `real repository` when we are running our production code.
3. We use a `fake repository` when we are testing our test cases.
4. We inject the interface of the `repository` in the `view model` constructor.
5. Now we need to create classes of the repositories (`real repository`, `fake repository`) that implements the interface which we inject into the `view model`.
6. We. create the instance of the class that implements the interface using the hilt provides a method using dagger 

