## Defining
AAA - > Arrange Act Assert

```java
// System under test 
int Sum(int a,int b) {
  return a + b;
}
```

```java
@Test
fun `testing the sum of values`(){
    // ARRANGE
    int first_value = 10 , second_value = 20
    // ACT
    int result = Sum(first_value,second_value)
    // ASSERT
    ASSERT(30,result)
}
```