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
***
provide examples of Entity Framework queries for ORDER database, PRODUCTS table
***
Of course. Here is a comprehensive set of Entity Framework Core query examples for a typical `Products` table in an e-commerce (Orders) database.

First, let's assume we have the following Entity Framework models and DbContext.

### The Models and DbContext

**Product.cs**
```csharp
public class Product
{
    public int ProductId { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
    public int StockQuantity { get; set; }

    // Foreign Key
    public int CategoryId { get; set; }
    // Navigation Property
    public Category Category { get; set; }
    
    // Navigation property to join with Orders
    public ICollection<OrderDetail> OrderDetails { get; set; }
}
```

**Category.cs**
```csharp
public class Category
{
    public int CategoryId { get; set; }
    public string Name { get; set; }
    public ICollection<Product> Products { get; set; }
}
```

**OrderDetail.cs (The join table between Orders and Products)**
```csharp
public class OrderDetail
{
    public int OrderDetailId { get; set; }
    public int OrderId { get; set; }
    public int ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; } // Price at the time of order

    public Order Order { get; set; }
    public Product Product { get; set; }
}
```

**OrderDbContext.cs**
```csharp
public class OrderDbContext : DbContext
{
    public DbSet<Product> Products { get; set; }
    public DbSet<Category> Categories { get; set; }
    public DbSet<OrderDetail> OrderDetails { get; set; }
    public DbSet<Order> Orders { get; set; } // Assuming an Order class exists

    // ... DbContext configuration ...
}
```

---

### EF Core Query Examples for the `Products` Table

All examples assume you have an instance of your `DbContext`: `var dbContext = new OrderDbContext();`

### 1. Basic Retrieval (SELECT)

#### Get All Products
Returns all products from the table.
```csharp
var allProducts = await dbContext.Products.ToListAsync();
```

#### Get a Single Product by its Primary Key
Uses `FindAsync()` which is optimized for finding by primary key. It first checks the local cache before querying the database.
```csharp
var product = await dbContext.Products.FindAsync(101); // Finds product with ProductId = 101
```
Alternatively, you can use `FirstOrDefaultAsync()` for more complex conditions.
```csharp
var productByName = await dbContext.Products
    .FirstOrDefaultAsync(p => p.Name == "Laptop Pro");
```

### 2. Filtering with `Where`

#### Find Products that Match a Condition
Find all products with a price greater than $100.
```csharp
var expensiveProducts = await dbContext.Products
    .Where(p => p.Price > 100.00m)
    .ToListAsync();
```

#### Find Products that are Out of Stock
```csharp
var outOfStockProducts = await dbContext.Products
    .Where(p => p.StockQuantity == 0)
    .ToListAsync();
```

#### Combine Multiple Filters (AND)
Find products that cost more than $50 AND have more than 10 in stock.
```csharp
var popularAndAffordable = await dbContext.Products
    .Where(p => p.Price > 50.00m && p.StockQuantity > 10)
    .ToListAsync();
```

#### Combine Filters with `OR`
Find products that are either very cheap (under $10) or very expensive (over $1000).
```csharp
var nicheProducts = await dbContext.Products
    .Where(p => p.Price < 10.00m || p.Price > 1000.00m)
    .ToListAsync();
```

#### Filtering based on a String (e.g., Search)
Find all products whose name contains "Gaming".
```csharp
string searchTerm = "Gaming";
var gamingProducts = await dbContext.Products
    .Where(p => p.Name.Contains(searchTerm))
    .ToListAsync();
```

### 3. Ordering (`OrderBy`) and Paging (`Skip`/`Take`)

#### Order Products by Price (Ascending)
```csharp
var sortedByPrice = await dbContext.Products
    .OrderBy(p => p.Price)
    .ToListAsync();
```

#### Order Products by Price (Descending)
```csharp
var sortedByPriceDesc = await dbContext.Products
    .OrderByDescending(p => p.Price)
    .ToListAsync();
```

#### Chain Sorting (Sort by Name, then by Price)
```csharp
var sortedByNameThenPrice = await dbContext.Products
    .OrderBy(p => p.Name)
    .ThenByDescending(p => p.Price)
    .ToListAsync();
```

#### Paging: Get the Second Page of Products (e.g., 10 items per page)
This is essential for any UI that displays lists of data.
```csharp
int pageNumber = 2;
int pageSize = 10;

var productsPage = await dbContext.Products
    .OrderBy(p => p.ProductId)
    .Skip((pageNumber - 1) * pageSize) // Skip the first 10 products
    .Take(pageSize)                   // Take the next 10 products
    .ToListAsync();
```

### 4. Projection (`Select`)

Projection is crucial for performance, as it lets you select only the columns you need.

#### Select into an Anonymous Type
Get just the name and price of each product.
```csharp
var productNamesAndPrices = await dbContext.Products
    .Select(p => new {
        ProductName = p.Name,
        p.Price // Property name is inferred
    })
    .ToListAsync();
```

#### Select into a DTO (Data Transfer Object)
This is a best practice for returning data from an API. First, define a DTO:
```csharp
public class ProductDto
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```
Then, project into it:
```csharp
var productDtos = await dbContext.Products
    .Select(p => new ProductDto
    {
        Id = p.ProductId,
        Name = p.Name,
        Price = p.Price
    })
    .ToListAsync();
```

### 5. Aggregate Functions

#### Count Products
Get the total number of products.
```csharp
int totalProductCount = await dbContext.Products.CountAsync();
```
Get the count of products matching a filter.
```csharp
int expensiveProductCount = await dbContext.Products.CountAsync(p => p.Price > 1000);
```

#### Sum, Average, Max, Min
```csharp
// Total value of all products in stock
decimal totalInventoryValue = await dbContext.Products.SumAsync(p => p.Price * p.StockQuantity);

// Average price of a product
decimal averagePrice = await dbContext.Products.AverageAsync(p => p.Price);

// The most expensive product's price
decimal maxPrice = await dbContext.Products.MaxAsync(p => p.Price);
```

### 6. Queries Using Navigation Properties (Joins)

EF Core makes joins easy using navigation properties.

#### Get Products Including their Category Information
Use `Include()` to load related data (this performs a JOIN in SQL).
```csharp
var productsWithCategory = await dbContext.Products
    .Include(p => p.Category) // Eagerly load the Category
    .ToListAsync();

// You can then access the category name:
// foreach (var product in productsWithCategory) {
//     Console.WriteLine($"{product.Name} is in category {product.Category.Name}");
// }
```

#### Find Products in a Specific Category
This is a filter on a related table.
```csharp
var electronics = await dbContext.Products
    .Where(p => p.Category.Name == "Electronics")
    .ToListAsync();
```

#### Find Products that have been Ordered at least Once
Use `.Any()` on the navigation collection.
```csharp
var soldProducts = await dbContext.Products
    .Where(p => p.OrderDetails.Any()) // Checks if there is at least one entry in OrderDetails
    .ToListAsync();
```

### 7. Grouping (`GroupBy`)

#### Group Products by Category and Get the Count for Each
```csharp
var productsPerCategory = await dbContext.Products
    .GroupBy(p => p.Category.Name) // Group by the category name
    .Select(g => new {
        CategoryName = g.Key,      // The key of the group (the category name)
        ProductCount = g.Count()   // The number of items in the group
    })
    .ToListAsync();

// Result might look like:
// { CategoryName = "Electronics", ProductCount = 52 }
// { CategoryName = "Books", ProductCount = 110 }
```
***
how to define relationships between tables in Entity Framework core
***
Of course. Defining relationships is one of the most powerful features of Entity Framework Core. It allows you to navigate between related objects in your code, and EF Core handles the complex SQL joins for you.

You can define relationships in three main ways, from simplest to most explicit:
1.  **By Convention (The "Magic" Way):** EF Core automatically detects relationships if your classes follow standard naming conventions.
2.  **Using Data Annotations:** Attributes you place on your entity properties to be more explicit.
3.  **Using the Fluent API:** The most powerful and flexible method, where you configure relationships in your `DbContext`'s `OnModelCreating` method.

Let's explore each of the three primary relationship types: **One-to-Many**, **One-to-One**, and **Many-to-Many**.

---

### Core Concepts You Need to Know

*   **Navigation Property:** A property on an entity that points to another related entity or a collection of entities. Examples: `public Blog Blog { get; set; }` or `public ICollection<Post> Posts { get; set; }`. These are what you use to "navigate" between related objects.
*   **Foreign Key (FK):** The property in the "dependent" entity that stores the primary key value of the "principal" entity it's related to. Example: A `Post` entity has a `BlogId` property.

---

### 1. One-to-Many Relationship

This is the most common relationship.
**Scenario:** A `Blog` can have many `Post`s. A `Post` belongs to exactly one `Blog`.

**Entities:**
```csharp
public class Blog
{
    public int BlogId { get; set; }
    public string Url { get; set; }

    // Navigation property: A Blog has a collection of Posts
    public ICollection<Post> Posts { get; set; }
}

public class Post
{
    public int PostId { get; set; }
    public string Title { get; set; }
    public string Content { get; set; }

    // Foreign Key property
    public int BlogId { get; set; }
    
    // Navigation property: A Post belongs to one Blog
    public Blog Blog { get; set; }
}
```

#### Method 1: By Convention
The code above works **as-is**. EF Core is smart enough to figure this out because:
*   The `Post` entity has a `BlogId` property, which matches the primary key of the `Blog` entity by convention (`<PrincipalEntityName>Id`).
*   The navigation properties (`ICollection<Post>` and `Blog`) link the two entities.

#### Method 2: Data Annotations
Use this if your foreign key has a different name (e.g., `OwnerBlogId`).

```csharp
using System.ComponentModel.DataAnnotations.Schema;

public class Post
{
    public int PostId { get; set; }
    // ...
    
    [ForeignKey("Blog")] // Attribute points to the navigation property
    public int OwnerBlogId { get; set; } // Non-standard FK name
    
    public Blog Blog { get; set; }
}
```

#### Method 3: Fluent API
This is the most explicit and recommended way for complex models. You configure it in your `DbContext`.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Post>()
        .HasOne(p => p.Blog)      // A Post has one Blog...
        .WithMany(b => b.Posts)   // ...a Blog has many Posts
        .HasForeignKey(p => p.BlogId); // The foreign key is BlogId
}
```

---

### 2. One-to-One Relationship

**Scenario:** A `Student` has one `StudentAddress`. A `StudentAddress` belongs to one `Student`.

**Entities:**
```csharp
public class Student
{
    public int StudentId { get; set; }
    public string Name { get; set; }

    // Navigation property
    public StudentAddress Address { get; set; }
}

public class StudentAddress
{
    [ForeignKey("Student")] // The primary key is ALSO the foreign key
    public int StudentAddressId { get; set; }

    public string Street { get; set; }
    public string City { get; set; }
    
    // Navigation property
    public Student Student { get; set; }
}
```

#### Method 1: By Convention
This is tricky for one-to-one. EF Core needs to know which entity is the "principal" and which is the "dependent". The dependent's primary key should also be its foreign key. Annotations or Fluent API are generally clearer here.

#### Method 2: Data Annotations
As shown above, using `[ForeignKey("Student")]` on the `StudentAddressId` tells EF Core that `StudentAddress` is the dependent entity and its PK is the FK.

#### Method 3: Fluent API
This makes the relationship extremely clear.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Student>()
        .HasOne(s => s.Address)           // A Student has one Address...
        .WithOne(ad => ad.Student)        // ...an Address has one Student
        .HasForeignKey<StudentAddress>(ad => ad.StudentAddressId); // The FK is on StudentAddress
}
```

---

### 3. Many-to-Many Relationship

**Scenario:** A `Post` can have many `Tag`s. A `Tag` can be applied to many `Post`s.

This relationship requires a third table in the database, called a **join table** (or linking table).

#### The Modern Way (EF Core 5.0 and newer)

EF Core can now create the join table for you implicitly. You just need to define collection navigation properties on both sides.

**Entities:**
```csharp
public class Post
{
    public int PostId { get; set; }
    public string Title { get; set; }
    
    // Navigation property to a collection of Tags
    public ICollection<Tag> Tags { get; set; }
}

public class Tag
{
    public int TagId { get; set; }
    public string Name { get; set; }

    // Navigation property to a collection of Posts
    public ICollection<Post> Posts { get; set; }
}
```

#### Method 1: By Convention
The code above is all you need! EF Core will see the `ICollection<Tag>` and `ICollection<Post>` and automatically create a `PostTag` join table in the database with `PostId` and `TagId` columns.

#### Method 2: Fluent API (For more control)
You can use the Fluent API to configure aspects of the implicit join table, like its name.

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<Post>()
        .HasMany(p => p.Tags)
        .WithMany(t => t.Posts)
        .UsingEntity(j => j.ToTable("PostTag_LinkingTable")); // Customize join table name
}
```

#### The "Old" Way: Explicit Join Entity

Sometimes you need to store extra data in the join table (e.g., the date a tag was added). In this case, you must create an explicit entity for the join table. This approach still works and is necessary for "payloads" on the relationship.

**Entities:**
```csharp
public class Post
{
    public int PostId { get; set; }
    public ICollection<PostTag> PostTags { get; set; }
}

public class Tag
{
    public int TagId { get; set; }
    public ICollection<PostTag> PostTags { get; set; }
}

// The explicit join entity
public class PostTag
{
    public int PostId { get; set; } // Composite primary key part 1
    public Post Post { get; set; }
    
    public int TagId { get; set; }  // Composite primary key part 2
    public Tag Tag { get; set; }
    
    public DateTime TaggedDate { get; set; } // Extra data on the relationship
}
```
**Fluent API Configuration (Required for this):**
```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    // Configure the composite primary key for the join table
    modelBuilder.Entity<PostTag>()
        .HasKey(pt => new { pt.PostId, pt.TagId });

    // Configure the one-to-many from Post to PostTag
    modelBuilder.Entity<PostTag>()
        .HasOne(pt => pt.Post)
        .WithMany(p => p.PostTags)
        .HasForeignKey(pt => pt.PostId);

    // Configure the one-to-many from Tag to PostTag
    modelBuilder.Entity<PostTag>()
        .HasOne(pt => pt.Tag)
        .WithMany(t => t.PostTags)
        .HasForeignKey(pt => pt.TagId);
}
```

### Summary: Which Method to Choose?

| Method | Pros | Cons | Best For... |
| :--- | :--- | :--- | :--- |
| **Convention** | Clean models, no extra code. | Can be confusing if conventions aren't known. Less flexible. | Simple projects and prototypes where naming standards are strictly followed. |
| **Data Annotations** | Explicit and clear right in the model. | Mixes configuration with domain logic. Less powerful than Fluent API. | Simple, explicit overrides like renaming a foreign key. |
| **Fluent API** | **Most powerful and flexible**. Separates configuration from models. Keeps models clean (POCO). | Can make the `DbContext` file large and complex. | **Recommended for most production applications**, especially with complex schemas. |

After defining your relationships in code, remember to create and apply a migration to update your database schema:
```shell
dotnet ef migrations add AddedRelationships
dotnet ef database update
```
***
Entity Framework Core transactions
***
Excellent question. Understanding how to manage transactions is critical for maintaining data integrity in any database application. Entity Framework Core provides robust, easy-to-use mechanisms for handling transactions.

Here’s a complete guide, covering how EF Core handles them automatically and how you can take explicit control.

### The Foundation: ACID and Data Integrity

A transaction is a single unit of work that must be completed entirely or not at all. It guarantees the **ACID** properties (Atomicity, Consistency, Isolation, Durability), which are essential for preventing data corruption.

A classic example is a bank transfer: debiting one account and crediting another must either **both succeed** or **both fail**. You can never have one happen without the other.

---

### 1. The Automatic Way: Implicit Transactions in `SaveChanges()`

This is how EF Core works by default, and it covers 90% of use cases.

> **Every single call to `DbContext.SaveChanges()` or `DbContext.SaveChangesAsync()` is automatically wrapped in a transaction.**

When you call `SaveChanges()`, EF Core does the following:
1.  Starts a database transaction.
2.  Executes all the necessary `INSERT`, `UPDATE`, and `DELETE` commands based on the changes you've tracked in the `DbContext`.
3.  If **all** commands succeed, it **commits** the transaction.
4.  If **any** command fails, it **rolls back** the entire transaction, ensuring the database is left in its original state.

**Example:**
Imagine you are adding a new blog and its first post.

```csharp
public async Task CreateBlogWithFirstPost(string blogUrl, string postTitle)
{
    // All changes are tracked by the DbContext
    var blog = new Blog { Url = blogUrl };
    var post = new Post { Title = postTitle, Blog = blog };

    _dbContext.Blogs.Add(blog);
    _dbContext.Posts.Add(post);

    // This ONE call is a single, atomic transaction.
    // If adding the post fails for some reason (e.g., a NOT NULL constraint),
    // the creation of the blog will also be rolled back.
    await _dbContext.SaveChangesAsync();
}
```
**Key Takeaway:** As long as you can group all your changes into a single `SaveChanges()` call, you don't need to do anything extra. EF Core handles it for you.

---

### 2. The Manual Way: Explicit Transactions

You need to manage transactions explicitly when your unit of work involves:
*   Multiple `SaveChanges()` calls.
*   Mixing EF Core operations with other database work (e.g., raw SQL queries, Dapper calls).
*   A business process that requires multiple, distinct steps that must all succeed or fail together.

#### Method 1: Using `DbContext.Database.BeginTransaction()` (Recommended)

This is the standard, most direct way to control transactions within EF Core.

**Scenario:** You need to deduct inventory for a product and create an order record. These are two separate updates, but they must be atomic.

```csharp
public async Task<bool> PlaceOrderAsync(int productId, int quantity)
{
    // Use a 'using' block to ensure the transaction is properly disposed.
    using (var transaction = await _dbContext.Database.BeginTransactionAsync())
    {
        try
        {
            // Step 1: Find the product and update its stock.
            var product = await _dbContext.Products.FindAsync(productId);
            if (product == null || product.StockQuantity < quantity)
            {
                // Not enough stock, no need to rollback yet as nothing is saved.
                return false; 
            }
            product.StockQuantity -= quantity;
            // First save, still part of our transaction.
            await _dbContext.SaveChangesAsync();


            // Step 2: Create the order record.
            var order = new Order { ProductId = productId, Quantity = quantity, OrderDate = DateTime.UtcNow };
            _dbContext.Orders.Add(order);
            // Second save, also part of the same transaction.
            await _dbContext.SaveChangesAsync();


            // If we get here, both operations were successful.
            // Commit the transaction to the database.
            await transaction.CommitAsync();
            return true;
        }
        catch (Exception ex)
        {
            // Something went wrong. Log the error.
            Console.WriteLine($"An error occurred: {ex.Message}");

            // Roll back all changes made during this transaction.
            await transaction.RollbackAsync();
            return false;
        }
    }
}
```
**Best Practices Shown Above:**
*   **`using` block:** Guarantees that database resources are cleaned up.
*   **`try/catch` block:** The `try` block contains the work. The `catch` block is where you handle errors and explicitly call `RollbackAsync()`.
*   **`CommitAsync()`:** This is the final step. Only after this call are the changes permanently saved to the database.

#### Method 2: Using `TransactionScope` (For Distributed Transactions)

`TransactionScope` is a more powerful, ambient transaction manager from the `.NET` framework itself. It's useful when your transaction needs to span **multiple database connections** or even different technologies (e.g., EF Core and MSMQ).

**Important:** For async code, you must use the `TransactionScopeAsyncFlowOption.Enabled` option.

```csharp
using System.Transactions;

public async Task TransferFundsAsync(int fromAccountId, int toAccountId, decimal amount)
{
    // The `using` block and async flow option are critical.
    var scopeOptions = new TransactionOptions { IsolationLevel = IsolationLevel.ReadCommitted };
    using (var scope = new TransactionScope(TransactionScopeOption.Required, scopeOptions, TransactionScopeAsyncFlowOption.Enabled))
    {
        try
        {
            // You can even use two different DbContext instances if needed.
            using (var db1 = new BankDbContext())
            {
                var fromAccount = await db1.Accounts.FindAsync(fromAccountId);
                fromAccount.Balance -= amount;
                await db1.SaveChangesAsync();
            }

            using (var db2 = new BankDbContext())
            {
                var toAccount = await db2.Accounts.FindAsync(toAccountId);
                toAccount.Balance += amount;
                await db2.SaveChangesAsync();
            }

            // If all operations succeed, call Complete() to signal that the
            // transaction is ready to be committed.
            scope.Complete();
        }
        catch (Exception ex)
        {
            // If an exception occurs, Complete() is never called, and the
            // transaction is automatically rolled back when the 'using' block exits.
            Console.WriteLine($"Transaction failed: {ex.Message}");
            // No explicit rollback call is needed.
        }
    }
}
```
**Key Difference:** With `TransactionScope`, you call `scope.Complete()` on success. The absence of this call automatically triggers a rollback.

---

### Advanced Topics

#### Isolation Levels

You can specify the transaction isolation level to control how your transaction interacts with others. This helps prevent issues like dirty reads or non-repeatable reads.

```csharp
// Use an overload of BeginTransaction to specify the isolation level.
// Serializable is the highest (and most restrictive) level.
using (var transaction = await _dbContext.Database.BeginTransactionAsync(IsolationLevel.Serializable))
{
    // ... your work ...
    await transaction.CommitAsync();
}
```

#### Savepoints

Transactions support **savepoints**, which allow you to roll back a *part* of a transaction without canceling the whole thing.

```csharp
using (var transaction = await _dbContext.Database.BeginTransactionAsync())
{
    // ... do some initial work ...
    await _dbContext.SaveChangesAsync();

    // Create a savepoint before attempting a risky operation.
    transaction.CreateSavepoint("BeforeOptionalData");

    try
    {
        // Try to add some optional, secondary data.
        _dbContext.Audits.Add(new Audit { /* ... */ });
        await _dbContext.SaveChangesAsync();
    }
    catch (Exception)
    {
        // The optional part failed. Roll back to the savepoint
        // but keep the initial work.
        transaction.RollbackToSavepoint("BeforeOptionalData");
    }

    // This will commit the initial work but not the failed optional part.
    await transaction.CommitAsync();
}
```
***
