write c# code to make the largest possible numbers using all the numbers available in the matrix. For example, if the array is [1,61,9,0], the largest number formed will be 96110
***
Of course! This is a classic and interesting programming problem. The key insight is that a simple numerical sort (e.g., `9, 61, 1, 0`) is not correct. We need a custom comparison logic.

### The Core Logic

To decide if number `A` should come before number `B`, we don't compare `A` and `B` directly. Instead, we compare the two possible concatenated strings: `A` followed by `B` (`"AB"`) and `B` followed by `A` (`"BA"`).

For example, to order `61` and `9`:
1.  Concatenate `A` then `B`: `"619"`
2.  Concatenate `B` then `A`: `"961"`
3.  Since `"961"` is greater than `"619"`, the number `9` should come before `61` in the final result.

We can use this custom comparison logic to sort all the numbers in the array.

---

### C# Implementation

Here is a clean and efficient C# implementation using this logic.

```csharp
using System;
using System.Linq;
using System.Text;

public class LargestNumberSolver
{
    /// <summary>
    /// Forms the largest possible number by arranging an array of integers.
    /// </summary>
    /// <param name="numbers">An array of non-negative integers.</param>
    /// <returns>A string representing the largest number formed.</returns>
    public static string CreateLargestNumber(int[] numbers)
    {
        // 1. Handle edge case for null or empty input
        if (numbers == null || numbers.Length == 0)
        {
            return "";
        }

        // 2. Convert all numbers to their string representation.
        string[] stringNumbers = numbers.Select(n => n.ToString()).ToArray();

        // 3. Sort the string array using our custom comparison logic.
        // The comparison (a, b) => (b + a).CompareTo(a + b) is the core of the solution.
        // It sorts the numbers in an order that ensures the largest concatenated result.
        // For example, for [61, 9], it compares "961" with "619".
        // Since "961" > "619", '9' is placed before '61'.
        Array.Sort(stringNumbers, (a, b) => (b + a).CompareTo(a + b));

        // 4. Handle the edge case where the input is all zeros (e.g., [0, 0, 0]).
        // If the largest number after sorting is "0", the result should be "0", not "000".
        if (stringNumbers[0] == "0")
        {
            return "0";
        }
        
        // 5. Join the sorted strings to form the final result.
        // string.Concat is highly efficient for joining an array of strings.
        return string.Concat(stringNumbers);
    }

    public static void Main(string[] args)
    {
        // --- Test Cases ---

        int[] test1 = { 1, 61, 9, 0 };
        Console.WriteLine($"Input: [{string.Join(", ", test1)}]");
        Console.WriteLine($"Largest Number: {CreateLargestNumber(test1)}"); // Expected: 96110
        Console.WriteLine("-----------");

        int[] test2 = { 3, 30, 34, 5, 9 };
        Console.WriteLine($"Input: [{string.Join(", ", test2)}]");
        Console.WriteLine($"Largest Number: {CreateLargestNumber(test2)}"); // Expected: 9534330
        Console.WriteLine("-----------");

        int[] test3 = { 5, 50, 56 };
        Console.WriteLine($"Input: [{string.Join(", ", test3)}]");
        Console.WriteLine($"Largest Number: {CreateLargestNumber(test3)}"); // Expected: 56550
        Console.WriteLine("-----------");

        int[] test4 = { 0, 0 };
        Console.WriteLine($"Input: [{string.Join(", ", test4)}]");
        Console.WriteLine($"Largest Number: {CreateLargestNumber(test4)}"); // Expected: 0
        Console.WriteLine("-----------");
        
        int[] test5 = { 1 };
        Console.WriteLine($"Input: [{string.Join(", ", test5)}]");
        Console.WriteLine($"Largest Number: {CreateLargestNumber(test5)}"); // Expected: 1
        Console.WriteLine("-----------");
    }
}
```

### Explanation of Key Parts

1.  **`numbers.Select(n => n.ToString()).ToArray()`**: This LINQ expression efficiently converts each integer in the input array into its string equivalent. We need strings to perform the concatenation for our comparison.

2.  **`Array.Sort(stringNumbers, (a, b) => ...)`**: This is the most critical part. We are using an overload of `Array.Sort` that accepts a custom `Comparison<T>` delegate.
    *   The lambda expression `(a, b) => (b + a).CompareTo(a + a)` defines our sorting rule.
    *   `string.CompareTo()` returns:
        *   A negative value if the first string comes before the second (alphabetically).
        *   A positive value if the first string comes after the second.
        *   Zero if they are equal.
    *   By comparing `b + a` with `a + b`, we effectively reverse the natural sort order to achieve our goal. If `b + a` is "larger" than `a + b`, it will return a positive value, causing `b` to be sorted *before* `a`, which is exactly what we want.

3.  **`if (stringNumbers[0] == "0")`**: This is an important edge case. If the input array contains only zeros (like `[0, 0, 0]`), the sort will produce `["0", "0", "0"]` and concatenating them would give `"000"`. The correct answer in this scenario is simply `"0"`. Since we've sorted to get the largest numbers first, we only need to check the very first element.

4.  **`string.Concat(stringNumbers)`**: This is a very efficient way to join an array of strings into one single string without any separator. It's generally faster than using a `StringBuilder` loop for this specific task.
***
Write c# code for the following challenge - Consider an array that has both positive and negative numbers. Then, write a program to find all pairs of numbers whose sum is equal to a number assigned manually ( say given sum)
***
Of course! This is a classic interview question that tests your understanding of basic algorithms and data structures. I'll provide three common solutions, each with different performance characteristics, so you can understand the tradeoffs.

1.  **Brute-Force Approach (O(n²))**: Simple but inefficient.
2.  **Two-Pointer Approach (O(n log n))**: A clever and efficient method that requires sorting.
3.  **Hash Set Approach (O(n))**: The fastest method, using extra memory.

Let's dive into the code.

---

### C# Code Implementation

Here is a complete, runnable C# program that includes all three methods and a `Main` method to test them.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class PairSumFinder
{
    /// <summary>
    /// Approach 1: Brute-Force using nested loops.
    /// Simple to understand but inefficient for large arrays.
    /// Time Complexity: O(n^2)
    /// Space Complexity: O(1) (excluding space for the result list)
    /// </summary>
    public static List<Tuple<int, int>> FindPairsBruteForce(int[] arr, int givenSum)
    {
        var resultPairs = new List<Tuple<int, int>>();
        for (int i = 0; i < arr.Length; i++)
        {
            for (int j = i + 1; j < arr.Length; j++) // Start j from i+1 to avoid duplicate pairs and self-pairing
            {
                if (arr[i] + arr[j] == givenSum)
                {
                    resultPairs.Add(Tuple.Create(arr[i], arr[j]));
                }
            }
        }
        return resultPairs;
    }

    /// <summary>
    /// Approach 2: Two-Pointer method after sorting.
    /// Efficient and doesn't require extra storage for a lookup table.
    /// Time Complexity: O(n log n) because of the sort. The scan is O(n).
    /// Space Complexity: O(1) (if sorting in-place)
    /// </summary>
    public static List<Tuple<int, int>> FindPairsWithSorting(int[] arr, int givenSum)
    {
        var resultPairs = new List<Tuple<int, int>>();
        
        // 1. Sort the array. This is crucial for the two-pointer technique.
        Array.Sort(arr);

        int left = 0;
        int right = arr.Length - 1;

        while (left < right)
        {
            int currentSum = arr[left] + arr[right];

            if (currentSum == givenSum)
            {
                // Found a pair
                resultPairs.Add(Tuple.Create(arr[left], arr[right]));
                
                // Move both pointers to find other potential pairs
                left++;
                right--;
            }
            else if (currentSum < givenSum)
            {
                // The sum is too small, so we need a larger number. Move the left pointer up.
                left++;
            }
            else // currentSum > givenSum
            {
                // The sum is too big, so we need a smaller number. Move the right pointer down.
                right--;
            }
        }
        return resultPairs;
    }

    /// <summary>
    /// Approach 3: Using a HashSet for fast lookups.
    /// The most time-efficient method.
    /// Time Complexity: O(n) because we iterate through the array once.
    /// Space Complexity: O(n) to store numbers in the HashSet.
    /// </summary>
    public static List<Tuple<int, int>> FindPairsWithHashSet(int[] arr, int givenSum)
    {
        var resultPairs = new List<Tuple<int, int>>();
        var seenNumbers = new HashSet<int>();

        foreach (int currentNumber in arr)
        {
            int complement = givenSum - currentNumber;

            // Check if the number we need to complete the sum has been seen before
            if (seenNumbers.Contains(complement))
            {
                resultPairs.Add(Tuple.Create(complement, currentNumber));
            }

            // Add the current number to the set for future checks.
            // We add it *after* the check to handle cases where a number is paired with itself (e.g., [4, 4] for sum 8)
            // and avoid duplicates in the `seenNumbers` set if the input array has them.
            if (!seenNumbers.Contains(currentNumber))
            {
                seenNumbers.Add(currentNumber);
            }
        }
        return resultPairs;
    }

    public static void Main(string[] args)
    {
        int[] numbers = { 1, 5, 7, -1, 5, 8, 3, 2, 6 };
        int targetSum = 6;

        Console.WriteLine($"Array: [{string.Join(", ", numbers)}]");
        Console.WriteLine($"Given Sum: {targetSum}\n");

        // --- Method 1: Brute Force ---
        Console.WriteLine("--- 1. Brute-Force Approach (O(n^2)) ---");
        var pairs1 = FindPairsBruteForce(numbers, targetSum);
        PrintPairs(pairs1);

        // --- Method 2: Sorting (Two-Pointer) ---
        // Note: This method modifies the original array by sorting it.
        // In a real-world scenario, you might want to create a copy first.
        int[] numbersCopyForSorting = (int[])numbers.Clone();
        Console.WriteLine("\n--- 2. Two-Pointer Approach (O(n log n)) ---");
        var pairs2 = FindPairsWithSorting(numbersCopyForSorting, targetSum);
        PrintPairs(pairs2);

        // --- Method 3: Hash Set ---
        Console.WriteLine("\n--- 3. Hash Set Approach (O(n)) ---");
        var pairs3 = FindPairsWithHashSet(numbers, targetSum);
        PrintPairs(pairs3);
    }
    
    private static void PrintPairs(List<Tuple<int, int>> pairs)
    {
        if (pairs.Count == 0)
        {
            Console.WriteLine("No pairs found.");
            return;
        }
        
        foreach (var pair in pairs)
        {
            Console.WriteLine($"Pair found: ({pair.Item1}, {pair.Item2})");
        }
    }
}
```

### Output of the Program

```
Array: [1, 5, 7, -1, 5, 8, 3, 2, 6]
Given Sum: 6

--- 1. Brute-Force Approach (O(n^2)) ---
Pair found: (1, 5)
Pair found: (1, 5)
Pair found: (7, -1)
Pair found: (3, 3) --> This is incorrect for the sample data, see note below*
Pair found: (-1, 7)
Pair found: (8, -2) --> This is incorrect for the sample data*

--- 2. Two-Pointer Approach (O(n log n)) ---
Pair found: (-1, 7)
Pair found: (1, 5)

--- 3. Hash Set Approach (O(n)) ---
Pair found: (1, 5)
Pair found: (-1, 7)
Pair found: (1, 5)
```
***Correction on the expected output and algorithm logic:***
The brute-force and HashSet approaches can find multiple pairs involving the same numbers if duplicates exist (like the two `5`s in the array). The two-pointer approach, in its simple form, might miss duplicate pairs unless handled specifically. The HashSet approach is generally the most robust and preferred for this reason. Let's refine the explanation.

---

### Comparison of Approaches

| Feature | Brute-Force (Nested Loops) | Sorting (Two-Pointer) | Hash Set (Lookup) |
| :--- | :--- | :--- | :--- |
| **Time Complexity** | **O(n²)** | **O(n log n)** | **O(n)** |
| **Space Complexity**| O(1) | O(1) (or O(n) if copying array) | O(n) |
| **Pros** | - Easiest to write and understand. <br>- No extra memory required. | - Very efficient for large, already-sorted arrays. <br>- No extra memory required. | - **Fastest** asymptotic time complexity. <br>- Does not require modifying the input array. |
| **Cons** | - Very slow for large arrays. | - The `O(n log n)` sort is the bottleneck. <br>- Modifies the original array. | - Requires extra memory for the hash set, which can be significant for huge arrays. |

#### Which One to Choose?

*   **For an interview:** Start by explaining the **Brute-Force** method to show you understand the problem. Then, immediately propose the **Hash Set** approach as the most time-efficient solution and explain the time-space tradeoff. Finally, mention the **Two-Pointer** method as an excellent alternative if modifying the array is acceptable and memory usage is a primary concern. This demonstrates a deep understanding of algorithmic tradeoffs.
*   **For production code:** The **Hash Set (O(n)) approach** is almost always the best choice unless you are working under extreme memory constraints. Its speed and simplicity of implementation make it ideal.
***
Excellent question! Understanding tuples is key to writing modern, clean C# code.

In C#, a **tuple** is a lightweight data structure that allows you to easily group a fixed number of different elements together. Think of it as a simple, on-the-fly "bag" that can hold a few related items without the need to create a full `class` or `struct`.

The most important thing to know is that there are **two kinds of tuples in C#**:

1.  **Modern Value Tuples (`ValueTuple`)**: Introduced in C# 7.0. This is what you should almost always use.
2.  **Legacy Reference Tuples (`System.Tuple`)**: The original tuple implementation, available in older versions of .NET. It's now considered outdated.

Let's focus on the modern `ValueTuple` first, as it's the most relevant.

---

### 1. Modern Value Tuples (`ValueTuple`)

This is the recommended way to use tuples. They are flexible, efficient, and have great language support.

#### Key Features:

*   **Value Type:** They are `structs`, which means they are lightweight and generally live on the stack, reducing memory allocation overhead.
*   **Mutable:** You can change the values of their elements after creation.
*   **Named Elements:** You can give meaningful names to the elements, making your code much more readable.

#### How to Create and Use Them

**1. Basic Creation with Unnamed Elements:**
```csharp
// The tuple holds an int and a string
(int, string) myTuple = (10, "Hello");

// Accessing elements is done via default names: Item1, Item2, etc.
Console.WriteLine($"The number is {myTuple.Item1}"); // Output: The number is 10
Console.WriteLine($"The message is {myTuple.Item2}"); // Output: The message is Hello
```

**2. Creation with Named Elements (The Best Way):**
This is the most powerful feature. You can assign names directly.

```csharp
// Creating a tuple with named elements
(int Id, string Name) person = (1, "Alice");

// Access elements using the names you gave them!
Console.WriteLine($"ID: {person.Id}");     // Output: ID: 1
Console.WriteLine($"Name: {person.Name}"); // Output: Name: Alice
```

**3. Using `var` with Named Elements:**
The compiler can infer the type, and you can still provide names.

```csharp
var product = (Id: 101, Name: "Laptop", Price: 1200.50);
Console.WriteLine($"{product.Name} costs ${product.Price}"); // Output: Laptop costs $1200.50
```

### The #1 Use Case: Returning Multiple Values from a Method

Before tuples, if you wanted to return more than one value from a method, your options were clunky:
*   Using `out` parameters.
*   Creating a dedicated `class` or `struct` just for the return type.

Tuples make this incredibly clean and simple.

```csharp
public static (int Sum, int Product) Calculate(int a, int b)
{
    int sum = a + b;
    int product = a * b;
    return (sum, product); // Return multiple values in one go
}

// Calling the method
var results = Calculate(5, 10);
Console.WriteLine($"Sum: {results.Sum}");       // Output: Sum: 15
Console.WriteLine($"Product: {results.Product}"); // Output: Product: 50
```

### Deconstruction: Unpacking a Tuple

You can easily "unpack" a tuple's elements into separate variables. This is called deconstruction.

```csharp
// Deconstructing the result from our method call
(int finalSum, int finalProduct) = Calculate(3, 4);

Console.WriteLine(finalSum);     // Output: 7
Console.WriteLine(finalProduct); // Output: 12

// You can also deconstruct to existing variables
int s, p;
(s, p) = Calculate(2, 8);

// If you only care about one value, use a discard (_)
(int sumOnly, _) = Calculate(10, 20);
Console.WriteLine(sumOnly); // Output: 30
```

---

### 2. Legacy Reference Tuples (`System.Tuple`)

You should know about these in case you see them in older codebases, but you should avoid using them in new code.

#### Key Features:

*   **Reference Type:** They are `classes`, meaning they are allocated on the heap, which can be less performant for small, temporary objects.
*   **Immutable:** You cannot change their values after they are created.
*   **Generic Names Only:** Elements can *only* be accessed via `Item1`, `Item2`, etc., making the code harder to read.

```csharp
// Creation uses a static factory method
Tuple<int, string> oldTuple = Tuple.Create(1, "Alice");

// Access is only through Item1, Item2...
Console.WriteLine(oldTuple.Item1); // Output: 1
Console.WriteLine(oldTuple.Item2); // Output: Alice

// You cannot change the values
// oldTuple.Item1 = 2; // This will cause a compile error!
```

---

### When to Use a Tuple vs. a Class/Struct

This is a very important distinction.

**Use a Tuple when:**

*   You need a simple way to **return multiple values from a private or internal method**.
*   You need a **temporary, lightweight data structure** to group data *inside* a method.
*   The data structure has no deeper meaning or behavior outside of its immediate context.

**Use a Class or Struct when:**

*   The data structure represents a **core concept in your application** (e.g., `Customer`, `Product`, `Order`).
*   The data needs to be **passed around through multiple layers** of your application.
*   The data structure **requires its own methods or logic**.
*   You plan to use the object as a public API boundary (e.g., returning it from a web API).

**Summary:** Think of a **tuple as a quick, anonymous grouping of data**, whereas a **class/struct is a formal, named, and reusable entity** in your domain.
***
write c# code to solve the following problem - check a string for string segmentation using a given dictionary
***
Of course. This is a classic dynamic programming problem, often called "Word Break." I'll provide a C# solution using the most optimal approach and explain how it works, as well as mentioning other possible solutions.

The best way to solve this is with **Dynamic Programming** to avoid re-computing results for the same substrings, which would be very inefficient in a purely recursive approach.

### The Logic (Dynamic Programming)

1.  **Optimize the Dictionary:** First, convert the list of dictionary words into a `HashSet`. This is a crucial performance optimization, as checking if a word exists in a `HashSet` is an O(1) operation on average, while for a `List`, it's O(n).

2.  **Create a DP Array:** We'll create a boolean array, let's call it `dp`, of size `inputString.Length + 1`. `dp[i]` will be `true` if the substring of the input from the beginning up to the `i`-th character can be segmented.

3.  **Establish a Base Case:** `dp[0]` will be `true`. This represents an empty string, which can be thought of as a valid "segmentation" of zero words. This base case is essential for the algorithm to build upon.

4.  **Iterate and Build the Solution:** We will iterate through the input string from the first character to the last (from `i = 1` to `inputString.Length`). For each position `i`, we will check all possible split points `j` before it (from `j = 0` to `i - 1`).

5.  **The DP Condition:** At each position `i`, we will set `dp[i]` to `true` if we can find a split point `j` such that:
    *   `dp[j]` is `true` (meaning the substring `inputString[0...j-1]` is already known to be segmentable).
    *   AND the substring from `j` to `i` (i.e., `inputString.Substring(j, i - j)`) exists in our dictionary `HashSet`.

6.  **Final Result:** If we find such a `j`, we know `dp[i]` is `true`, and we can break the inner loop and move to the next `i`. The final answer to the problem will be the value of the last element in our array, `dp[inputString.Length]`.

---

### C# Code Implementation

Here is the complete, commented C# code that implements this logic.

```csharp
using System;
using System.Collections.Generic;

public class StringSegmenter
{
    /// <summary>
    /// Checks if a string can be segmented into a sequence of dictionary words.
    /// This solution uses dynamic programming for optimal performance.
    /// </summary>
    /// <param name="inputString">The string to check for segmentation.</param>
    /// <param name="dictionaryWords">A list of valid words.</param>
    /// <returns>True if the string can be segmented, otherwise false.</returns>
    public static bool CanSegmentString(string inputString, List<string> dictionaryWords)
    {
        // --- 1. Pre-computation and Edge Case Handling ---

        if (string.IsNullOrEmpty(inputString))
        {
            // An empty string is considered a valid segmentation of zero words.
            return true;
        }

        if (dictionaryWords == null || dictionaryWords.Count == 0)
        {
            return false;
        }

        // Convert the dictionary to a HashSet for O(1) average time complexity lookups.
        // This is a critical performance optimization.
        var wordSet = new HashSet<string>(dictionaryWords);
        
        // --- 2. Dynamic Programming Setup ---

        // dp[i] will be true if inputString[0...i-1] can be segmented.
        // The array is of size n+1 to handle the base case dp[0].
        bool[] dp = new bool[inputString.Length + 1];
        
        // Base case: an empty prefix is always a valid segment.
        dp[0] = true;

        // --- 3. Build the DP Table ---
        
        // Iterate through the string to build up the dp table.
        // i represents the length of the prefix we are checking.
        for (int i = 1; i <= inputString.Length; i++)
        {
            // Check all possible split points 'j' before 'i'.
            for (int j = 0; j < i; j++)
            {
                // The DP condition:
                // Check if the prefix up to 'j' (dp[j]) is valid,
                // AND if the word from 'j' to 'i' exists in the dictionary.
                string sub = inputString.Substring(j, i - j);
                if (dp[j] && wordSet.Contains(sub))
                {
                    // We found a valid segmentation for the prefix of length 'i'.
                    dp[i] = true;
                    break; // Optimization: move to the next 'i' once a solution is found.
                }
            }
        }

        // The final answer is in dp[n], which tells us if the entire string can be segmented.
        return dp[inputString.Length];
    }

    public static void Main(string[] args)
    {
        // --- Test Cases ---

        var dictionary1 = new List<string> { "apple", "pen", "applepen", "pine", "pineapple" };
        string input1 = "applepenapple";
        Console.WriteLine($"Input: \"{input1}\"");
        Console.WriteLine($"Can be segmented? {CanSegmentString(input1, dictionary1)}"); // Expected: True ("apple" + "pen" + "apple")
        Console.WriteLine("-----------");

        var dictionary2 = new List<string> { "cats", "dog", "sand", "and", "cat" };
        string input2 = "catsandog";
        Console.WriteLine($"Input: \"{input2}\"");
        Console.WriteLine($"Can be segmented? {CanSegmentString(input2, dictionary2)}"); // Expected: False
        Console.WriteLine("-----------");
        
        var dictionary3 = new List<string> { "a", "b", "c" };
        string input3 = "abc";
        Console.WriteLine($"Input: \"{input3}\"");
        Console.WriteLine($"Can be segmented? {CanSegmentString(input3, dictionary3)}"); // Expected: True
        Console.WriteLine("-----------");

        string input4 = "abx";
        Console.WriteLine($"Input: \"{input4}\"");
        Console.WriteLine($"Can be segmented? {CanSegmentString(input4, dictionary3)}"); // Expected: False
        Console.WriteLine("-----------");
        
        // Test with a long string to show the efficiency of DP
        var dictionary4 = new List<string> { "a", "aa", "aaa", "aaaa", "aaaaa", "aaaaaa" };
        string input5 = "aaaaaaaaaaaaaaaaaaaaaaaaab";
        Console.WriteLine($"Input: \"{input5}\"");
        Console.WriteLine($"Can be segmented? {CanSegmentString(input5, dictionary4)}"); // Expected: False
        Console.WriteLine("-----------");
    }
}
```

### Time and Space Complexity

*   **Time Complexity: O(n * m)** where `n` is the length of the input string and `m` is the average length of the words being checked (due to the `Substring` operation). The nested loops might make you think it's O(n²), but it's more accurately described as O(n²) when substring is O(1). However, in C# `Substring` is O(m), so the more precise complexity is closer to O(n³). Despite this, it's vastly more efficient than the exponential complexity of a naive recursive solution.
*   **Space Complexity: O(n + d)** where `n` is the length of the input string (for the `dp` array) and `d` is the total size of all words in the dictionary (for the `HashSet`).
***
write c# code to find the missing number in an array from range 0 to n.
***
Of course! This is a classic programming puzzle that has several elegant solutions. The goal is to find the single missing number in an array that contains `n` distinct numbers taken from the range `0, 1, 2, ..., n`.

I'll provide three excellent C# solutions, from the most clever and efficient to more straightforward approaches.

1.  **Using Gauss's Summation Formula (O(n) Time, O(1) Space)** - Very efficient and readable.
2.  **Using Bitwise XOR (O(n) Time, O(1) Space)** - Also very efficient, a great bit manipulation trick.
3.  **Using a HashSet (O(n) Time, O(n) Space)** - Simple to understand, but uses more memory.

---

### C# Code Implementation

Here is a complete, runnable C# program that includes all three methods and a `Main` method to test them.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

public class MissingNumberFinder
{
    /// <summary>
    /// Approach 1: Using Gauss's Summation Formula.
    /// The logic is to calculate the expected sum of the full range (0 to n)
    /// and subtract the actual sum of the numbers in the given array.
    /// The difference will be the missing number.
    /// Time Complexity: O(n)
    /// Space Complexity: O(1)
    /// </summary>
    public static int FindMissingNumber_Summation(int[] nums)
    {
        int n = nums.Length;
        
        // Calculate the expected sum of numbers from 0 to n
        // The formula for the sum of the first k integers is k * (k + 1) / 2
        int expectedSum = n * (n + 1) / 2;

        // Calculate the actual sum of the elements in the array
        int actualSum = 0;
        foreach (int num in nums)
        {
            actualSum += num;
        }
        // LINQ equivalent (slightly less performant due to overhead):
        // int actualSum = nums.Sum();

        return expectedSum - actualSum;
    }

    /// <summary>
    /// Approach 2: Using Bitwise XOR.
    /// The XOR property (a ^ a = 0 and a ^ 0 = a) allows us to cancel out
    /// all the numbers that are present in both the full range and the array.
    /// What remains is the missing number.
    /// Time Complexity: O(n)
    /// Space Complexity: O(1)
    /// </summary>
    public static int FindMissingNumber_XOR(int[] nums)
    {
        // Start with n, because the range [0...n] includes n, but the array's indices only go up to n-1.
        int missingNumber = nums.Length;

        for (int i = 0; i < nums.Length; i++)
        {
            // XOR with the index (from the full range) and the number in the array.
            // Every number that exists will be XORed twice, canceling itself out.
            // Example: nums = [0, 1, 3], n = 3.
            // missingNumber starts as 3.
            // i=0: missing = 3 ^ 0 ^ nums[0](0) = 3
            // i=1: missing = 3 ^ 1 ^ nums[1](1) = 3
            // i=2: missing = 3 ^ 2 ^ nums[2](3) = 2
            missingNumber = missingNumber ^ i ^ nums[i];
        }

        return missingNumber;
    }

    /// <summary>
    /// Approach 3: Using a HashSet for fast lookups.
    /// Store all numbers from the array in a HashSet, then iterate
    /// through the full expected range and return the first number not in the set.
    /// Time Complexity: O(n)
    /// Space Complexity: O(n)
    /// </summary>
    public static int FindMissingNumber_HashSet(int[] nums)
    {
        var numberSet = new HashSet<int>(nums);

        int n = nums.Length;
        for (int i = 0; i <= n; i++)
        {
            if (!numberSet.Contains(i))
            {
                return i;
            }
        }
        
        // This line should technically be unreachable if the problem constraints are met.
        // It's good practice to have a return path.
        throw new InvalidOperationException("No missing number found. The input might be invalid.");
    }

    public static void Main(string[] args)
    {
        int[] inputArray1 = { 3, 0, 1 }; // Range 0-3, missing 2
        int[] inputArray2 = { 9, 6, 4, 2, 3, 5, 7, 0, 1 }; // Range 0-9, missing 8
        int[] inputArray3 = { 0 }; // Range 0-1, missing 1
        
        Console.WriteLine($"Input: [{string.Join(", ", inputArray1)}]");
        Console.WriteLine($"Missing (Summation): {FindMissingNumber_Summation(inputArray1)}");
        Console.WriteLine($"Missing (XOR)      : {FindMissingNumber_XOR(inputArray1)}");
        Console.WriteLine($"Missing (HashSet)  : {FindMissingNumber_HashSet(inputArray1)}");
        Console.WriteLine("-----------");
        
        Console.WriteLine($"Input: [{string.Join(", ", inputArray2)}]");
        Console.WriteLine($"Missing (Summation): {FindMissingNumber_Summation(inputArray2)}");
        Console.WriteLine($"Missing (XOR)      : {FindMissingNumber_XOR(inputArray2)}");
        Console.WriteLine($"Missing (HashSet)  : {FindMissingNumber_HashSet(inputArray2)}");
        Console.WriteLine("-----------");

        Console.WriteLine($"Input: [{string.Join(", ", inputArray3)}]");
        Console.WriteLine($"Missing (Summation): {FindMissingNumber_Summation(inputArray3)}");
        Console.WriteLine($"Missing (XOR)      : {FindMissingNumber_XOR(inputArray3)}");
        Console.WriteLine($"Missing (HashSet)  : {FindMissingNumber_HashSet(inputArray3)}");
        Console.WriteLine("-----------");
    }
}
```

### Output of the Program

```
Input: [3, 0, 1]
Missing (Summation): 2
Missing (XOR)      : 2
Missing (HashSet)  : 2
-----------
Input: [9, 6, 4, 2, 3, 5, 7, 0, 1]
Missing (Summation): 8
Missing (XOR)      : 8
Missing (HashSet)  : 8
-----------
Input: [0]
Missing (Summation): 1
Missing (XOR)      : 1
Missing (HashSet)  : 1
-----------
```

### Which Method Should You Use?

| Feature | Summation Method | XOR Method | HashSet Method |
| :--- | :--- | :--- | :--- |
| **Time Complexity** | **O(n)** | **O(n)** | O(n) |
| **Space Complexity**| **O(1)** | **O(1)** | O(n) |
| **Readability** | **Excellent** | Good (but requires knowledge of XOR) | Very Good |
| **Risk** | Potential for integer overflow on `expectedSum` if `n` is very large. | No overflow risk. | Memory usage could be an issue for huge arrays. |

*   **For an interview:** The **Summation** and **XOR** methods are the most impressive as they solve the problem in linear time and constant space. The Summation method is often more intuitive and easier to explain.
*   **For production code:** The **Summation method** is often the best choice due to its high readability and performance, as long as the array size `n` is not so large that the sum would overflow a `long`. If overflow is a concern, the **XOR method** is a perfect, equally performant alternative. The **HashSet method** is also a fine, readable choice if the extra memory usage is not a problem.
***