write test case for NUnit in c#
***
Of course! Writing NUnit tests is a fundamental skill for any C# developer. Here is a complete guide, starting with a simple example and moving to more advanced, real-world techniques.

### The Core Concept: AAA (Arrange, Act, Assert)

A good unit test is structured in three clear parts:
1.  **Arrange:** Set up all the necessary preconditions and inputs. This includes creating objects, preparing data, etc.
2.  **Act:** Execute the single method or piece of code that you are testing.
3.  **Assert:** Verify that the outcome of the "Act" step is what you expected. If the assertion is true, the test passes; otherwise, it fails.

---

### Step 1: The Class We Want to Test

First, let's create a simple `Calculator` class. This will be our "System Under Test" (SUT).

**`Calculator.cs`**
```csharp
namespace MyProject
{
    public class Calculator
    {
        public int Add(int a, int b)
        {
            return a + b;
        }

        public int Subtract(int a, int b)
        {
            return a - b;
        }

        public int Divide(int a, int b)
        {
            if (b == 0)
            {
                throw new DivideByZeroException("Cannot divide by zero.");
            }
            return a / b;
        }
    }
}
```

### Step 2: Setting Up the NUnit Test Project

In Visual Studio, you would typically add a new "NUnit Test Project" to your solution. This automatically includes the necessary NUnit packages. If you're adding tests to an existing project, ensure you have these NuGet packages installed:
*   `NUnit`
*   `NUnit3TestAdapter`
*   `Microsoft.NET.Test.Sdk`

### Step 3: Writing the Test Class and Basic Test Cases

Now, let's write the test class. By convention, it's often named after the class it's testing, with a "Tests" suffix.

**`CalculatorTests.cs`**
```csharp
using NUnit.Framework; // Import the NUnit framework
using MyProject;       // Import the namespace of the class you are testing

namespace MyProject.Tests
{
    [TestFixture] // This attribute marks the class as a suite of tests
    public class CalculatorTests
    {
        private Calculator _calculator;

        [SetUp] // This attribute marks a method that runs BEFORE each test method
        public void Setup()
        {
            // Arrange: This setup is common for all tests, so we do it here.
            _calculator = new Calculator();
        }

        [Test] // This attribute marks a method as a single test case
        public void Add_ShouldReturnCorrectSum()
        {
            // Arrange
            int a = 5;
            int b = 10;
            int expectedResult = 15;

            // Act
            int actualResult = _calculator.Add(a, b);

            // Assert
            // Assert.That() is the modern, flexible way to write assertions.
            Assert.That(actualResult, Is.EqualTo(expectedResult));

            // You can also use the older, classic model if you prefer:
            // Assert.AreEqual(expectedResult, actualResult);
        }

        [Test]
        public void Subtract_ShouldReturnCorrectDifference()
        {
            // Arrange
            int a = 20;
            int b = 8;
            
            // Act
            int result = _calculator.Subtract(a, b);

            // Assert
            Assert.That(result, Is.EqualTo(12));
        }

        [Test]
        public void Divide_ByZero_ShouldThrowException()
        {
            // This test checks that our code correctly throws an exception
            // when it's supposed to.
            
            // Arrange & Act & Assert
            // Assert.Throws<T> checks that the code inside the lambda
            // expression throws an exception of the specified type.
            Assert.Throws<DivideByZeroException>(() => _calculator.Divide(10, 0));
        }
    }
}
```

### Key NUnit Attributes Explained

*   **`[TestFixture]`**: Declares that a class contains NUnit tests.
*   **`[Test]`**: Identifies a method as a single, runnable test.
*   **`[SetUp]`**: A method with this attribute runs *before each* test method in the fixture. It's perfect for shared setup code to avoid duplication.
*   **`[TearDown]`**: A method with this attribute runs *after each* test. Useful for cleanup (e.g., closing file streams, resetting databases).

---

### Advanced: Parameterized Tests with `[TestCase]`

Writing a separate method for every single input is tedious. NUnit provides the `[TestCase]` attribute to run the same test method multiple times with different data.

This is extremely powerful for covering multiple scenarios with minimal code.

```csharp
[TestFixture]
public class CalculatorTests
{
    private Calculator _calculator;

    [SetUp]
    public void Setup()
    {
        _calculator = new Calculator();
    }

    // This single method replaces multiple individual test methods.
    // It will be run 4 times, once for each [TestCase] attribute.
    [Test]
    [TestCase(5, 10, 15)]       // Test case 1: Positive numbers
    [TestCase(-5, -10, -15)]    // Test case 2: Negative numbers
    [TestCase(-5, 5, 0)]        // Test case 3: Mixed signs
    [TestCase(0, 0, 0)]         // Test case 4: Zeros
    public void Add_WithVariousInputs_ShouldReturnCorrectSum(int a, int b, int expectedResult)
    {
        // Act
        int actualResult = _calculator.Add(a, b);

        // Assert
        Assert.That(actualResult, Is.EqualTo(expectedResult));
    }
}
```

### How to Run the Tests

In Visual Studio, open the **Test Explorer** window (**Test > Test Explorer**).
*   It will automatically discover all methods marked with `[Test]`.
*   You can click "Run All Tests" to execute the entire suite.
*   You can also right-click on individual tests or fixtures to run them selectively.
*   The Test Explorer will show green checkmarks for passed tests and red X's for failed tests, along with error messages and stack traces.

### Quick Reference of Common Assertions

NUnit's `Assert.That()` with its constraint model is very readable.

| Assertion | C# Example | What it Checks |
| :--- | :--- | :--- |
| Equality | `Assert.That(actual, Is.EqualTo(expected));` | If two values are equal. |
| Not Equal | `Assert.That(actual, Is.Not.EqualTo(unexpected));` | If two values are not equal. |
| Null | `Assert.That(myObject, Is.Null);` | If an object is null. |
| Not Null | `Assert.That(myObject, Is.Not.Null);` | If an object is not null. |
| Boolean | `Assert.That(myBool, Is.True);` or `Is.False` | If a boolean is true or false. |
| Throws Exception | `Assert.Throws<ArgumentNullException>(() => DoWork(null));` | If a specific exception type is thrown. |
| String Contains | `Assert.That(myString, Does.Contain("substring"));` | If a string contains a specific substring. |
| Collection Contains|`Assert.That(myList, Does.Contain(expectedItem));` | If a collection contains a specific item. |
| Collection Empty | `Assert.That(myList, Is.Empty);` | If a collection is empty. |