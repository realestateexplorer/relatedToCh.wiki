Of course! Here are a series of C# coding exercises designed to help you learn and master GitHub Copilot. These exercises progress from basic completion to more advanced, real-world scenarios.

The key to using Copilot effectively is not just accepting its first suggestion, but learning how to *prompt* it with good comments, function signatures, and context.

### Prerequisites and Setup

1.  **.NET SDK:** Ensure you have the .NET 6, 7, or 8 SDK installed.
2.  **IDE:** Visual Studio 2022 or Visual Studio Code.
3.  **Copilot Extension:** Install the **GitHub Copilot** extension in your IDE.
4.  **Active Subscription:** You need an active GitHub Copilot subscription.
5.  **New Project:** Create a new C# Console Application for these exercises. You can name it `CopilotExercises`.

---

### Beginner Level: The Fundamentals

These exercises focus on the core features: code completion and comment-to-code generation.

#### Exercise 1: Basic Function Generation

**Goal:** Learn how Copilot can complete an entire function body based on its signature.

1.  **Setup:** In your `Program.cs` file, clear out the default code.
2.  **Instructions:** Type the following function signature and opening brace `{`. Then, pause for a moment.
3.  **Code to Type:**
    ```csharp
    int Factorial(int n)
    {
    ```
4.  **Expected Copilot Suggestion:** Copilot should suggest the complete implementation of the factorial function. It will likely look like this (press `Tab` to accept it):
    ```csharp
    int Factorial(int n)
    {
        if (n == 0)
        {
            return 1;
        }
        return n * Factorial(n - 1);
    }
    ```
5.  **Bonus Challenge:** Try writing a different signature like `bool IsPrime(int number)` and see what Copilot generates.

---

#### Exercise 2: Comment-to-Code

**Goal:** Understand how to write a descriptive comment to generate a block of code.

1.  **Setup:** In your `Program.cs` file.
2.  **Instructions:** Write the comment below, then press `Enter`. Copilot should suggest the code that fulfills the comment's request.
3.  **Comment to Type:**
    ```csharp
    // function to find the maximum value in a list of integers
    ```
4.  **Expected Copilot Suggestion:** Copilot will likely suggest a complete function.
    ```csharp
    public int FindMaxValue(List<int> numbers)
    {
        if (numbers == null || numbers.Count == 0)
        {
            throw new ArgumentException("Input list cannot be null or empty.");
        }
        return numbers.Max();
    }
    ```
    *(Note: It might suggest a version with a traditional `for` loop as well. Both are correct!)*

---

#### Exercise 3: Generating a Simple Class

**Goal:** Use Copilot to quickly scaffold a data class (POCO - Plain Old C# Object).

1.  **Setup:** Create a new file named `Person.cs`.
2.  **Instructions:** In the new file, write a comment describing the class you want.
3.  **Comment to Type:**
    ```csharp
    // A class representing a Person with properties for FirstName, LastName, and Age.
    // Include a constructor that takes all three properties.
    // Also include a method to get the full name.
    ```
4.  **Expected Copilot Suggestion:** Copilot should generate the entire class structure.
    ```csharp
    public class Person
    {
        public string FirstName { get; set; }
        public string LastName { get; set; }
        public int Age { get; set; }

        public Person(string firstName, string lastName, int age)
        {
            FirstName = firstName;
            LastName = lastName;
            Age = age;
        }

        public string GetFullName()
        {
            return $"{FirstName} {LastName}";
        }
    }
    ```

---

### Intermediate Level: Real-World Scenarios

These exercises involve more complex logic, refactoring, and interaction with the .NET BCL (Base Class Library).

#### Exercise 4: Generating Unit Tests

**Goal:** Learn how Copilot can significantly speed up the tedious process of writing unit tests.

1.  **Setup:**
    *   Add a new **xUnit** or **NUnit** Test Project to your solution.
    *   Add a project reference from your test project to your `CopilotExercises` console project.
    *   In your `CopilotExercises` project, create a new class `StringUtilities.cs`.
2.  **Instructions (Part 1):** In `StringUtilities.cs`, ask Copilot to create a method.
    ```csharp
    // A method to check if a string is a palindrome. It should ignore case and non-alphanumeric characters.
    ```
    *(Accept the generated palindrome method.)*
3.  **Instructions (Part 2):** Now, go to your test project. In a test file, write a comment describing the tests you need.
4.  **Comment to Type (in your test file):**
    ```csharp
    // Unit tests for the StringUtilities.IsPalindrome method
    // Test with a simple palindrome
    // Test with a mixed-case palindrome
    // Test with a palindrome containing punctuation
    // Test with a non-palindrome string
    // Test with an empty string
    // Test with a null string
    ```
5.  **Expected Copilot Suggestion:** Copilot will generate a series of test methods (using `[Fact]` for xUnit or `[Test]` for NUnit) that cover the cases you described.

---

#### Exercise 5: Refactoring with Copilot

**Goal:** Use Copilot to improve or modernize existing code.

1.  **Setup:** In your `Program.cs`, add the following method. It's deliberately written in an older style.
    ```csharp
    public List<string> GetLongNames(List<Person> people)
    {
        var longNames = new List<string>();
        foreach (var person in people)
        {
            if (person.GetFullName().Length > 10)
            {
                longNames.Add(person.GetFullName().ToUpper());
            }
        }
        return longNames;
    }
    ```
2.  **Instructions:**
    *   Highlight the entire `GetLongNames` method.
    *   Open the Copilot Chat view (or use the inline chat feature).
    *   Type the following prompt into the chat: **"Refactor this method to use LINQ."**
3.  **Expected Copilot Suggestion:** Copilot will provide a new version of the method using a LINQ query, which is more concise and declarative.
    ```csharp
    public List<string> GetLongNames(List<Person> people)
    {
        return people
            .Select(p => p.GetFullName())
            .Where(fullName => fullName.Length > 10)
            .Select(fullName => fullName.ToUpper())
            .ToList();
    }
    ```

---

### Advanced Level: Complex Tasks

These exercises demonstrate Copilot's ability to handle domain-specific or complex code generation.

#### Exercise 6: Generating a Minimal API Endpoint

**Goal:** See how Copilot can generate modern ASP.NET Core code.

1.  **Setup:**
    *   Create a new project using the **ASP.NET Core Minimal API** template.
    *   In `Program.cs`.
2.  **Instructions:** Add the `Person` class you created earlier to this project. Then, in `Program.cs`, write a comment describing the API you want.
3.  **Comment to Type:**
    ```csharp
    // create a list of sample people
    var people = new List<Person>
    {
        new Person("Bruce", "Wayne", 35),
        new Person("Clark", "Kent", 34),
        new Person("Diana", "Prince", 3000)
    };

    // Add a GET endpoint to return all people
    // Add another GET endpoint to return a person by their first name, returning 404 if not found
    ```
4.  **Expected Copilot Suggestion:** Copilot will generate the `MapGet` calls for your endpoints.
    ```csharp
    app.MapGet("/people", () => people);

    app.MapGet("/people/{firstName}", (string firstName) =>
    {
        var person = people.FirstOrDefault(p => p.FirstName.Equals(firstName, StringComparison.OrdinalIgnoreCase));
        return person is not null ? Results.Ok(person) : Results.NotFound();
    });
    ```
---

#### Exercise 7: Generating Complex Regular Expressions

**Goal:** Offload the difficult task of writing and testing regular expressions to Copilot.

1.  **Setup:** Back in your original console project's `Program.cs`.
2.  **Instructions:** Write a comment that clearly defines the requirements for a regular expression.
3.  **Comment to Type:**
    ```csharp
    // a regex to validate a strong password.
    // It must be at least 8 characters long.
    // It must contain at least one uppercase letter, one lowercase letter, one number, and one special character.
    ```
4.  **Expected Copilot Suggestion:** Copilot will provide a `[GeneratedRegex]` attribute (a modern C# feature) or a `static readonly Regex` field.
    ```csharp
    // C# 7+ Source Generator version
    [GeneratedRegex("^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^\\da-zA-Z]).{8,}$", RegexOptions.Compiled)]
    private static partial Regex StrongPasswordRegex();

    // Or a classic version
    private static readonly Regex _strongPasswordRegex = new Regex("^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^\\da-zA-Z]).{8,}$");
    ```
5.  **Bonus Challenge:** Ask Copilot to write a function that uses this regex to validate a password string.

### Tips for Success

*   **Be Descriptive:** The more detail you put in your comments, the better the result. Instead of `// sort list`, write `// sort the list of people by age in descending order`.
*   **Review Everything:** Copilot is an *assistant*. It can make mistakes or generate suboptimal code. Always review, understand, and test the code it produces.
*   **Use Copilot Chat:** For refactoring, explaining code, or asking questions, the chat interface is often more powerful than inline suggestions.
*   **Iterate:** If the first suggestion isn't quite right, modify your comment or the generated code slightly and see how Copilot adapts.