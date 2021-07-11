| **`Contents`** |
| -------------- |
| [Creating a Fake repository](https://github.com/devrath/automatic-octo-fiesta/wiki/Application---ShoppingApp#creating-a-fake-repository) |





## Creating a Fake repository 
1. We create a fake repository when we can `swap` between a `real repository` and a `fake repository` depending on our usage.
2. We use a `real repository` when we are running our production code.
3. We use a `fake repository` when we are testing our test cases.
4. We inject the interface of the `repository` in the `view model` constructor.
5. Now we need to create classes of the repositories (`real repository`, `fake repository`) that implements the interface which we inject into the `view model`.
6. We. create the instance of the class that implements the interface using the hilt provides a method using a dagger 


### *`Define the interface`*
***`ShoppingRepository.kt`*** -> *This is useful in swapping the implementation for both the production and test cases of repository implementation*
```kotlin
interface ShoppingRepository {
    suspend fun insertShoppingItem(shoppingItem: ShoppingItem)
    suspend fun deleteShoppingItem(shoppingItem: ShoppingItem)
    fun observeAllShoppingItems(): LiveData<List<ShoppingItem>>
    fun observeTotalPrice(): LiveData<Float>
    suspend fun searchForImage(imageQuery: String): Resource<ImageResponse>
}
```
***`DefaultShoppingRepository.kt`*** -> *This can be used in production code*
```kotlin
class DefaultShoppingRepository @Inject constructor(
    private val shoppingDao: ShoppingDao,
    private val pixabayAPI: PixabayAPI
) : ShoppingRepository {
    override suspend fun insertShoppingItem(shoppingItem: ShoppingItem) {}
    override suspend fun deleteShoppingItem(shoppingItem: ShoppingItem) {}
    override fun observeAllShoppingItems(): LiveData<List<ShoppingItem>> {}
    override fun observeTotalPrice(): LiveData<Float> {}
    override suspend fun searchForImage(imageQuery: String): Resource<ImageResponse> {}
}
```
***`FakeShoppingRepository.kt`*** -> *This can be used in testing unit tests*
```kotlin
class FakeShoppingRepository @Inject constructor(
    private val shoppingDao: ShoppingDao,
    private val pixabayAPI: PixabayAPI
) : ShoppingRepository {
    override suspend fun insertShoppingItem(shoppingItem: ShoppingItem) {}
    override suspend fun deleteShoppingItem(shoppingItem: ShoppingItem) {}
    override fun observeAllShoppingItems(): LiveData<List<ShoppingItem>> {}
    override fun observeTotalPrice(): LiveData<Float> {}
    override suspend fun searchForImage(imageQuery: String): Resource<ImageResponse> {}
}
```
***`AppModule.kt`*** -> *Here we will cast the interface to the repository making it return the repository, by doing so we can inject the interface and use the overridden methods used in repository*

```kotlin
@Module
@InstallIn(ApplicationComponent::class)
object AppModule {
    @Singleton
    @Provides
    fun provideDefaultShoppingRepository(
        dao: ShoppingDao,
        api: PixabayAPI
    ) = DefaultShoppingRepository(dao, api) as ShoppingRepository
}
```
