### copilot
[github.com/copilot](https://github.com/copilot)

[https://www.interviewcoder.co/](https://www.interviewcoder.co/)

[https://interviewsolver.com/signup](https://interviewsolver.com/signup)

***
Okay, here are questions and answers for the topics you listed.

---

**React**

1.  **Topic: React - Virtual DOM**
    *   **Q:** What is the Virtual DOM in React, and why is it used?
    *   **A:** The Virtual DOM (VDOM) is an in-memory representation or abstraction of the actual browser DOM. React uses it to optimize updates. When state changes, React first updates the VDOM, then compares ("diffs") the updated VDOM with a previous snapshot. It calculates the minimal set of changes needed and applies only those changes to the real DOM, improving performance by reducing direct and potentially costly DOM manipulations.

2.  **Topic: React - Keys**
    *   **Q:** Why are `keys` important when rendering lists of elements in React?
    *   **A:** `Keys` help React identify which items in a list have changed, been added, or been removed. They should be stable, unique among siblings, and predictable. Using keys allows React to efficiently update the UI by matching elements between the previous and current renders, preventing unnecessary re-renders, state loss in list items, and potential bugs. Index should generally be avoided as a key if the list order can change or items can be inserted/deleted.

3.  **Topic: React - State Management**
    *   **Q:** What is state management in React, and what are some common approaches?
    *   **A:** State management refers to managing data that changes over time within a React application and affects the UI. It involves how state is stored, accessed, and updated. Common approaches include:
        *   **Local Component State:** Using `useState` or `useReducer` for state confined to a single component or its immediate children.
        *   **Context API:** Built-in React mechanism for sharing state across the component tree without prop drilling. Often combined with `useReducer` for more complex state logic.
        *   **External Libraries:** Libraries like Redux, Zustand, MobX, or Recoil provide more robust solutions for managing complex, application-wide state, often with features like middleware, dev tools integration, and optimized updates.

4.  **Topic: React - Hooks**
    *   **Q:** What are React Hooks, and what problem do they solve?
    *   **A:** Hooks are functions (like `useState`, `useEffect`, `useContext`) that let you "hook into" React state and lifecycle features from functional components. They solve the problem of needing class components solely for state or lifecycle methods, allowing developers to use simpler functional components for almost all use cases. Hooks promote code reuse, composition, and make complex components easier to understand.

5.  **Topic: React - Lifecycle Methods**
    *   **Q:** Explain the main phases of a React class component's lifecycle and name a key method for each (or its Hook equivalent).
    *   **A:** Class components have three main lifecycle phases:
        *   **Mounting:** The component is being created and inserted into the DOM. Key Method: `componentDidMount()` (runs after mounting). Hook Equivalent: `useEffect(() => { /* setup */ return () => { /* cleanup */ }; }, [])`.
        *   **Updating:** The component is re-rendering due to changes in props or state. Key Method: `componentDidUpdate()` (runs after updating). Hook Equivalent: `useEffect(() => { /* effect for update */ }, [dependency1, dependency2])`.
        *   **Unmounting:** The component is being removed from the DOM. Key Method: `componentWillUnmount()` (runs just before unmounting). Hook Equivalent: The cleanup function returned from `useEffect`.

6.  **Topic: React - Components**
    *   **Q:** What are React Components, and what are the two main types?
    *   **A:** Components are the fundamental building blocks of React applications. They are independent, reusable pieces of UI. They accept inputs called "props" and return React elements describing what should appear on the screen. The two main types are:
        *   **Functional Components:** Simple JavaScript functions that accept props and return JSX. With Hooks, they can manage state and lifecycle effects. This is the modern, preferred way.
        *   **Class Components:** ES6 classes that extend `React.Component`. They have built-in state management (`this.state`) and lifecycle methods.

7.  **Topic: React - Form Validation**
    *   **Q:** How is form validation typically handled in React?
    *   **A:** Form validation in React is often handled using controlled components, where the component's state holds the form data. Validation logic can be implemented:
        *   **On Change:** Validate input as the user types.
        *   **On Blur:** Validate when a field loses focus.
        *   **On Submit:** Validate all fields when the user tries to submit the form.
        State is used to track input values and error messages, which are then conditionally rendered in the UI. Libraries like `Formik` or `React Hook Form` can simplify complex form handling and validation.

8.  **Topic: React - Code Review**
    *   **Q:** What are key aspects to look for during a React code review?
    *   **A:** Key aspects include:
        *   **Component Design:** Are components small, focused, and reusable? Is logic separated appropriately (e.g., UI vs. business logic)?
        *   **State Management:** Is state managed effectively? Is the chosen approach appropriate (local, context, library)? Is state being lifted unnecessarily or is prop drilling excessive?
        *   **Props:** Are prop types defined (PropTypes or TypeScript)? Are props destructured cleanly?
        *   **Keys:** Are keys used correctly and effectively in lists?
        *   **Hooks Usage:** Are Hooks used correctly (following rules of Hooks)? Is `useEffect` dependency array correct? Is cleanup handled?
        *   **Performance:** Are there potential performance bottlenecks (e.g., unnecessary re-renders, large computations in render)?
        *   **Readability & Consistency:** Is the code clean, well-formatted, and consistent with project conventions?
        *   **Testing:** Are there corresponding unit or integration tests?

---

**Node.js**

9.  **Topic: Node - Architecture**
    *   **Q:** Describe the basic architecture of Node.js.
    *   **A:** Node.js uses an event-driven, non-blocking I/O model built on Google's V8 JavaScript engine. It operates on a single main thread with an event loop. When an asynchronous I/O operation (like reading a file or making a network request) is initiated, Node.js delegates it to the underlying system (often using a worker thread pool like libuv) and continues executing other JavaScript code. When the I/O operation completes, a callback (or Promise resolution) is placed onto the event queue, which the event loop processes when the call stack is empty. This allows Node.js to handle many concurrent connections efficiently without needing multiple threads for each connection.

10. **Topic: Node - Dependencies**
    *   **Q:** How are dependencies managed in a Node.js project?
    *   **A:** Dependencies (external libraries or modules) are managed using a package manager, typically `npm` (Node Package Manager) or `yarn`.
        *   `package.json`: A manifest file listing project metadata, scripts, and dependencies (`dependencies`, `devDependencies`).
        *   `package-lock.json` (or `yarn.lock`): Automatically generated file that locks down the exact versions of all installed dependencies and their sub-dependencies, ensuring consistent installations across different environments.
        *   `node_modules` folder: Where the actual dependency code is downloaded and stored.
        Commands like `npm install <package>`, `npm uninstall <package>`, and `npm update` are used to manage packages.

11. **Topic: Node - Database**
    *   **Q:** How does a Node.js application typically interact with a database?
    *   **A:** Node.js applications interact with databases using database drivers or Object-Relational Mappers (ORMs) / Object-Document Mappers (ODMs).
        *   **Drivers:** Low-level libraries specific to a database (e.g., `pg` for PostgreSQL, `mysql2` for MySQL, `mongodb` for MongoDB) that provide methods to connect and execute raw queries/commands.
        *   **ORMs/ODMs:** Higher-level abstractions (e.g., Sequelize, Prisma, TypeORM for SQL; Mongoose for MongoDB) that map database tables/collections to JavaScript/TypeScript objects, simplifying data access, migrations, and validation.
        All database operations in Node.js are typically asynchronous, using callbacks, Promises (`async`/`await`), to avoid blocking the event loop.

12. **Topic: Node - nextTick**
    *   **Q:** What is `process.nextTick()` in Node.js, and how does it differ from `setImmediate()`?
    *   **A:** `process.nextTick()` defers the execution of a function until the *very next* phase of the event loop, immediately after the current operation completes but *before* any other I/O events or timers are processed. Callbacks passed to `nextTick` are executed before callbacks passed to `setImmediate`. `setImmediate()` schedules a callback to run in the "check" phase of the event loop, which occurs after the "poll" phase (I/O) and "timer" phases. Use `nextTick` sparingly, as recursive calls can starve the event loop, blocking I/O.

13. **Topic: Node - Static Files**
    *   **Q:** How are static files typically served in a Node.js application (e.g., using Express)?
    *   **A:** In frameworks like Express, static files (HTML, CSS, JavaScript, images) are typically served using built-in middleware. For Express, this is `express.static()`. You configure the middleware by providing the path to the directory containing the static assets (e.g., `app.use(express.static('public'))`). When a request comes in that matches a file in the specified directory, the middleware serves that file directly without hitting other routes.

14. **Topic: Node.js - Code Review**
    *   **Q:** What are important points to consider during a Node.js code review?
    *   **A:** Key points include:
        *   **Asynchronous Patterns:** Correct use of Callbacks, Promises, and especially `async`/`await`. Proper error handling in async operations.
        *   **Error Handling:** Robust error handling strategy (e.g., centralized error handling middleware, distinguishing operational vs. programmer errors). Are errors being logged appropriately?
        *   **Security:** Checking for common vulnerabilities like SQL injection, Cross-Site Scripting (XSS), insecure dependency usage, proper input validation, rate limiting.
        *   **Performance:** Avoiding blocking operations on the main thread, efficient database queries, proper use of streams, caching strategies.
        *   **Code Structure:** Modularity (separating concerns), adherence to project structure conventions, readability.
        *   **Dependency Management:** Using appropriate packages, keeping them updated, checking for known vulnerabilities (`npm audit`).
        *   **Testing:** Adequate test coverage (unit, integration, end-to-end).
        *   **Logging:** Sufficient and structured logging for monitoring and debugging.

---

**.NET**

15. **Topic: .NET - Entity Framework**
    *   **Q:** What is Entity Framework (EF) in .NET?
    *   **A:** Entity Framework (specifically EF Core in modern .NET) is an open-source Object-Relational Mapper (ORM) for .NET applications. It enables developers to work with databases using .NET objects, eliminating the need for most of the data-access code (like writing ADO.NET or raw SQL) they usually need to write. EF Core supports LINQ queries, change tracking, updates, and schema migrations.

16. **Topic: .NET Security**
    *   **Q:** What are some key security considerations in .NET application development?
    *   **A:** Key security considerations include:
        *   **Authentication:** Verifying user identity (e.g., using ASP.NET Core Identity, JWT, OAuth).
        *   **Authorization:** Controlling what authenticated users can access (e.g., using roles, policies, claims).
        *   **Input Validation:** Preventing injection attacks (SQL Injection, XSS) by validating and sanitizing all user input.
        *   **Data Protection:** Encrypting sensitive data both at rest and in transit (using HTTPS). Using .NET Data Protection APIs for sensitive application data like tokens.
        *   **Secret Management:** Storing sensitive configuration (API keys, connection strings) securely, not in source code (e.g., using User Secrets, Azure Key Vault, environment variables).
        *   **Cross-Site Request Forgery (CSRF) Protection:** Using anti-forgery tokens.
        *   **Dependency Security:** Regularly scanning dependencies for known vulnerabilities.
        *   **Secure Headers:** Configuring appropriate HTTP security headers (CSP, HSTS).

17. **Topic: .NET - Action Methods**
    *   **Q:** What is an Action Method in ASP.NET Core?
    *   **A:** An Action Method is a public method on a Controller class in an ASP.NET Core application (MVC or Web API) that handles incoming HTTP requests. Routing middleware typically maps a request's URL and HTTP verb (GET, POST, PUT, DELETE, etc.) to a specific action method. The method processes the request (often interacting with models or services), performs actions, and returns an `IActionResult` (or a type implicitly convertible to one), which represents the response (e.g., a View, JSON data, a status code, a redirect).

18. **Topic: .NET - Diffs** *(Assuming "Differences", e.g., in source control or object comparison)*
    *   **Q:** In the context of .NET development, where might you encounter the need to analyze "diffs" (differences)?
    *   **A:** Analyzing differences ("diffs") is common in several .NET development scenarios:
        *   **Source Control:** Comparing code changes between commits, branches, or local modifications using tools like Git (e.g., `git diff`).
        *   **Database Migrations:** EF Core Migrations generates code representing schema changes. Reviewing these migrations involves understanding the "diff" between the current model and the database schema. Tools can also compare database schemas directly.
        *   **Object Comparison:** Programmatically comparing two object instances to identify changes, often used in auditing, change tracking, or unit testing.
        *   **Configuration:** Comparing configuration files (`appsettings.json`, `web.config`) between environments or versions.
        *   **Code Review:** Review tools present changes as diffs for reviewers to analyze.

19. **Topic: .NET - Middleware**
    *   **Q:** What is Middleware in ASP.NET Core?
    *   **A:** Middleware refers to software components that are assembled into an application pipeline to handle requests and responses. Each component chooses whether to pass the request to the next component in the pipeline, potentially performing work before and after the next component executes. They are configured in the `Program.cs` (or `Startup.cs`) file. Examples include middleware for authentication, authorization, routing, static file serving, exception handling, logging, and CORS. The order of middleware registration is crucial as it defines the order in which they process requests and responses.

20. **Topic: .NET - Code Review**
    *   **Q:** What specific aspects should be focused on during a .NET code review?
    *   **A:** Focus areas for a .NET code review include:
        *   **Correctness & Logic:** Does the code fulfill the requirements accurately?
        *   **Async/Await Usage:** Proper use of `async` and `await`, avoiding blocking calls (`.Result`, `.Wait()`), configuring await (`ConfigureAwait(false)` where appropriate).
        *   **Dependency Injection (DI):** Correct registration and usage of services. Following DI principles (e.g., constructor injection). Lifetime management (`Singleton`, `Scoped`, `Transient`).
        *   **EF Core Usage:** Efficient LINQ queries (avoiding N+1 problems, using projections), correct change tracking usage, transaction management.
        *   **Error Handling & Logging:** Robust exception handling (`try-catch`), appropriate logging levels and content.
        *   **Security:** Checking for vulnerabilities (see .NET Security Q&A), proper use of security features.
        *   **Performance:** Identifying potential bottlenecks, inefficient algorithms or data structures, memory usage (e.g., large object allocations, disposal of `IDisposable` objects).
        *   **SOLID Principles & Design Patterns:** Adherence to good object-oriented design principles.
        *   **Readability & Conventions:** Following .NET naming conventions, code formatting, clear variable names, comments where necessary.
        *   **Testing:** Is the code testable? Are there sufficient unit/integration tests?

---

**T-SQL**

21. **Topic: T-SQL - Filter**
    *   **Q:** How do you filter rows in a T-SQL query?
    *   **A:** You filter rows in T-SQL using the `WHERE` clause in a `SELECT`, `UPDATE`, or `DELETE` statement. The `WHERE` clause specifies a condition that must be true for a row to be included in the result set or affected by the operation. Conditions can involve comparisons (`=`, `>`, `<`, `<>`, `!=`), logical operators (`AND`, `OR`, `NOT`), range checks (`BETWEEN`), list checks (`IN`), pattern matching (`LIKE`), and checking for nulls (`IS NULL`, `IS NOT NULL`).

22. **Topic: T-SQL - SPA** *(Assuming Stored Procedures / Functions, not Single Page App)*
    *   **Q:** What are Stored Procedures and User-Defined Functions in T-SQL, and why use them?
    *   **A:**
        *   **Stored Procedures (SPs):** Pre-compiled collections of one or more T-SQL statements stored in the database. They can accept input parameters, perform operations (queries, data modifications), and return output parameters or result sets.
        *   **User-Defined Functions (UDFs):** Routines that accept parameters, perform an action (like a complex calculation or query), and return the result of that action as a value (scalar UDF) or a table (table-valued UDF). UDFs generally cannot modify database state.
        *   **Why Use Them:** Encapsulation of logic, reusability, improved performance (SPs can have cached execution plans), enhanced security (granting permissions on the SP/UDF instead of underlying tables), reduced network traffic (multiple statements executed on the server).

23. **Topic: T-SQL - HAVING**
    *   **Q:** What is the purpose of the `HAVING` clause in T-SQL?
    *   **A:** The `HAVING` clause is used to filter groups based on a specified condition *after* aggregation has been performed using the `GROUP BY` clause. While `WHERE` filters individual rows *before* they are grouped and aggregated, `HAVING` filters the grouped results based on aggregate functions (like `COUNT()`, `SUM()`, `AVG()`, `MIN()`, `MAX()`).

24. **Topic: T-SQL - JOINS**
    *   **Q:** Explain the purpose of `JOIN` clauses in T-SQL and name common types.
    *   **A:** `JOIN` clauses are used to combine rows from two or more tables based on a related column between them. They allow you to retrieve data spread across multiple tables in a single result set. Common types include:
        *   `INNER JOIN`: Returns only rows where the join condition is met in both tables.
        *   `LEFT JOIN` (or `LEFT OUTER JOIN`): Returns all rows from the left table and the matched rows from the right table. If there's no match, NULLs are returned for columns from the right table.
        *   `RIGHT JOIN` (or `RIGHT OUTER JOIN`): Returns all rows from the right table and the matched rows from the left table. If there's no match, NULLs are returned for columns from the left table.
        *   `FULL OUTER JOIN`: Returns all rows when there is a match in either the left or the right table. Returns NULLs for columns where there is no match in the corresponding table.
        *   `CROSS JOIN`: Returns the Cartesian product of the two tables (all possible combinations of rows).

25. **Topic: T-SQL - Transaction**
    *   **Q:** What is a Transaction in T-SQL, and why is it important?
    *   **A:** A transaction is a sequence of T-SQL operations performed as a single logical unit of work. It ensures that all operations within the unit either complete successfully (`COMMIT`) or are entirely undone (`ROLLBACK`) if any single operation fails. Transactions guarantee the ACID properties (Atomicity, Consistency, Isolation, Durability), which are crucial for maintaining data integrity, especially during complex operations involving multiple statements or tables. Key commands are `BEGIN TRANSACTION`, `COMMIT TRANSACTION`, and `ROLLBACK TRANSACTION`.

26. **Topic: T-SQL - OPTIMIZE**
    *   **Q:** What are some common ways to optimize T-SQL query performance?
    *   **A:** Common optimization techniques include:
        *   **Indexing:** Creating appropriate indexes (Clustered, Non-Clustered, Covering, Filtered) on columns used in `WHERE` clauses, `JOIN` conditions, and `ORDER BY` clauses.
        *   **Efficient Query Writing:** Avoiding `SELECT *`, using specific column names. Writing SARGable (Search ARGumentable) predicates in `WHERE` clauses so indexes can be used effectively.
        *   **Analyzing Execution Plans:** Using SQL Server Management Studio (SSMS) or other tools to view graphical or XML execution plans to identify bottlenecks like table scans, costly joins, or missing indexes.
        *   **Minimizing Data Transfer:** Filtering data as early as possible (`WHERE` vs. `HAVING`).
        *   **Updating Statistics:** Ensuring database statistics are up-to-date so the query optimizer can make good choices.
        *   **Avoiding Cursors/Loops:** Using set-based operations instead of row-by-row processing where possible.
        *   **Appropriate Data Types:** Using the most efficient data types for columns.

27. **Topic: T-SQL - CODE REVIEW**
    *   **Q:** What should you look for when reviewing T-SQL code (queries, SPs, functions)?
    *   **A:** Key areas for T-SQL code review:
        *   **Correctness:** Does the code produce the intended results? Does it handle edge cases and NULLs correctly?
        *   **Performance:** Are queries efficient? Are appropriate indexes likely available/used? (Check execution plans if possible). Are SARGable predicates used? Are cursors or loops used unnecessarily? Is `NOLOCK` used appropriately (or inappropriately)?
        *   **Readability & Formatting:** Is the code well-formatted, consistently styled, and easy to understand? Are aliases used effectively?
        *   **Security:** Is the code vulnerable to SQL Injection (especially if constructing dynamic SQL)? Are permissions handled correctly?
        *   **Error Handling:** Is `TRY...CATCH` used appropriately in Stored Procedures? Is transaction handling correct (`COMMIT`/`ROLLBACK`)?
        *   **Maintainability:** Is the code modular (using SPs/UDFs)? Are comments used where logic is complex? Are naming conventions followed?
        *   **Best Practices:** Avoiding deprecated features, using appropriate data types, consistency with project standards.

---

**General Software Development**

28. **Topic: GENERAL - REST**
    *   **Q:** What is REST (Representational State Transfer)?
    *   **A:** REST is an architectural style, not a protocol or standard, for designing networked applications, primarily web services. It relies on a stateless, client-server communication model where resources (identified by URIs) are manipulated using a uniform interface. Key principles include:
        *   **Client-Server Separation:** Clients and servers evolve independently.
        *   **Statelessness:** Each request from client to server must contain all information needed to understand and process the request. The server does not store client context between requests.
        *   **Cacheability:** Responses must implicitly or explicitly define themselves as cacheable or not.
        *   **Uniform Interface:** Using standard methods (HTTP verbs like GET, POST, PUT, DELETE, PATCH), resource identification (URIs), resource representations (like JSON, XML), and hypermedia (HATEOAS - links in responses to guide the client).
        *   **Layered System:** Clients cannot ordinarily tell whether they are connected directly to the end server or an intermediary.

29. **Topic: General - Microservices**
    *   **Q:** Describe the Microservices architectural style.
    *   **A:** Microservices is an architectural style that structures an application as a collection of small, autonomous, loosely coupled services. Each service:
        *   Focuses on a specific business capability.
        *   Runs in its own process.
        *   Is independently deployable and scalable.
        *   Communicates with other services over a network, often using lightweight protocols like HTTP/REST or asynchronous messaging.
        *   Can be developed, deployed, and managed independently by small, focused teams.
        *   Can use different technology stacks.
        Benefits include improved scalability, resilience, faster development cycles, and technology diversity. Challenges include operational complexity, distributed transactions, inter-service communication overhead, and monitoring.

30. **Topic: General - Micro frontends**
    *   **Q:** What are Micro frontends?
    *   **A:** Micro frontends are an architectural approach to frontend web development inspired by microservices. The idea is to decompose a large, monolithic frontend application into smaller, more manageable, semi-independent "micro apps" or fragments. Each micro frontend can be developed, tested, and deployed independently by different teams, potentially using different technologies or frameworks, and then composed together into a cohesive user experience at runtime (e.g., via client-side or server-side composition). This allows for greater team autonomy, scalability of development, and easier upgrades or technology migrations.

31. **Topic: General - Function** *(Assuming context of FaaS/Serverless)*
    *   **Q:** In a modern cloud or distributed systems context, what does "Function" often refer to?
    *   **A:** In modern contexts, particularly cloud computing, "Function" often refers to **Function-as-a-Service (FaaS)** or **serverless functions**. These are small, single-purpose pieces of code deployed to a cloud platform (like AWS Lambda, Azure Functions, Google Cloud Functions) that run in response to events (e.g., HTTP requests, database changes, file uploads). The platform manages the underlying infrastructure (servers, scaling, patching). Developers only provide the code, and typically pay only for the execution time and resources consumed. They are stateless and event-driven by nature.

32. **Topic: General - Circuit Breaker**
    *   **Q:** What is the Circuit Breaker pattern?
    *   **A:** The Circuit Breaker is a design pattern used in distributed systems to improve resilience when calling remote services. It acts like an electrical circuit breaker, monitoring calls to a service. It has three states:
        *   **Closed:** Calls pass through normally. If failures exceed a threshold within a certain time, the breaker trips to the Open state.
        *   **Open:** Calls fail immediately without attempting to contact the service. A timeout period starts.
        *   **Half-Open:** After the timeout, the breaker allows a limited number of test calls through. If they succeed, the breaker resets to Closed. If they fail, it returns to Open.
        This pattern prevents an application from repeatedly trying to execute an operation that's likely to fail, saving resources and preventing cascading failures across the system.
***
Certainly! Here’s a simple example of how you might structure a Codility test using an API in C#. This example will demonstrate how to create a basic API and a test function that interacts with it.

Step 1: Create a Basic API

First, let's create a simple API using ASP.NET Core.

Copy the code
***
    using Microsoft.AspNetCore.Builder;
    using Microsoft.AspNetCore.Hosting;
    using Microsoft.AspNetCore.Http;
    using Microsoft.Extensions.DependencyInjection;
    using Microsoft.Extensions.Hosting;

    public class Startup
    {
        public void ConfigureServices(IServiceCollection services)
        {
            services.AddControllers();
        }

        public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
        {
            if (env.IsDevelopment())
            {
                app.UseDeveloperExceptionPage();
            }

            app.UseRouting();

            app.UseEndpoints(endpoints =>
            {
                endpoints.MapControllers();
            });
        }
    }

     public class WeatherForecastController : ControllerBase
    {
        [HttpGet("weather")]
        public IActionResult GetWeather()
        {
            var weatherData = new { Temperature = 72, Condition = "Sunny" };
            return Ok(weatherData);
        }
    }

Step 2: Create a Codility Test Function

Next, let's create a function that will call this API and process the response.

Copy the code
***
    using System;
    using System.Net.Http;
    using System.Threading.Tasks;

    public class CodilityTest
    {
        private static readonly HttpClient client = new HttpClient();

        public async Task<string> GetWeatherAsync()
        {
            HttpResponseMessage response = await client.GetAsync("http://localhost:5000/weather");
            response.EnsureSuccessStatusCode();
            string responseBody = await response.Content.ReadAsStringAsync();
            return responseBody;
        }

        public void RunTest()
        {
            var weatherTask = GetWeatherAsync();
            weatherTask.Wait();
            string weatherData = weatherTask.Result;
            Console.WriteLine($"Weather Data: {weatherData}");
        }
    }

Step 3: Run the Application

To run this application:

Ensure you have the .NET SDK installed.
Create a new ASP.NET Core project and replace the Startup.cs and WeatherForecastController.cs files with the code provided.
Create a new console application for the Codility test and add the CodilityTest class.
Run the API project and ensure it is listening on http://localhost:5000.
Run the console application to see the test in action.

This example demonstrates a simple API and a test function that interacts with it. You can expand this by adding more complex logic and additional endpoints as needed.

***
    // Define an interface
    public interface IVehicle
    {
        string Brand { get; }
        int Speed { get; }
        void Drive();
    }

    // Implement the interface in a class
    public class Car : IVehicle
    {
        public string Brand { get; private set; }
        public int Speed { get; private set; }

        // Constructor
        public Car(string brand, int speed)
        {
            Brand = brand;
            Speed = speed;
        }

        // Implementing the interface method
        public void Drive()
        {
            Console.WriteLine($"The {Brand} car is driving at {Speed} km/h.");
        }
    }

    // Example usage
    class Program
    {
        static void Main()
        {
            IVehicle myCar = new Car("Toyota", 100);
            myCar.Drive();
        }
    }

We'll now implement a while loop to traverse the matrix. This loop will continue until we have covered all the cells in the matrix. As we "visit" each cell, we'll add the value in the cell to our array.
***
    class Solution {
        public static int[] ColumnTraverse(int[,] matrix) {
            int rows = matrix.GetLength(0);
            int cols = matrix.GetLength(1);
            string direction = "up";
            int row = rows - 1;
            int col = cols - 1;
            int[] output = new int[rows * cols];
            int index = 0;

            while (index < rows * cols) {
                output[index++] = matrix[row, col];

                if (direction == "up") {
                    if (row - 1 < 0) {
                        direction = "down";
                        col -= 1;
                    } else {
                        row -= 1;
                    }
                } else {
                    if (row + 1 == rows) {
                        direction = "up";
                        col -= 1;
                    } else {
                        row += 1;
                    }
                }
            }

            return output;
        }

        public static void Main(string[] args) {
            int[,] matrix = {
                {1, 2, 3, 4},
                {5, 6, 7, 8},
                {9, 10, 11, 12}
            };

            int[] result = ColumnTraverse(matrix);
            foreach (int num in result) {
                Console.Write(num + " ");
            }
        }
    }
Here's how we can implement this reverse traversal:
***
    class Solution {
        public static int[] ReverseTraverse(int[,] matrix) {
            int rows = matrix.GetLength(0);
            int cols = matrix.GetLength(1);
            int[] output = new int[rows * cols];
            int index = 0;

            for (int row = rows - 1; row >= 0; --row) {
                for (int col = cols - 1; col >= 0; --col) {
                    output[index++] = matrix[row, col];
                }
            }

            return output;
        }

        public static void Main(string[] args) {
            int[,] matrix = {
                {1, 2, 3, 4},
                {5, 6, 7, 8},
                {9, 10, 11, 12}
            };

            int[] result = ReverseTraverse(matrix);
            foreach (int num in result) {
                Console.Write(num + " ");
            }
        }
    }
***
    using System;
    using System.Collections.Generic;

    class Program {
        public static void Main(string[] args) {
            int[,] library = {
                {1, 3, 5, 7},
                {2, 4, 6, 8},
                {9, 11, 13, 15}
            };

            int row = library.GetLength(0) - 1;
            int col = library.GetLength(1) - 1;
            bool goingUp = true;

            List<int> result = new List<int>();

            while (col >= 0) {
                result.Add(library[row, col]);
                if (goingUp) {
                    if (row == 0) {
                        goingUp = false;
                        col -= 1;
                    } else {
                        row -= 1;
                    }
                } else {
                    if (row == library.GetLength(0) - 1) {
                        goingUp = true;
                        col -= 1;
                    } else {
                        row += 1;
                    }
                }
            }

            foreach (int num in result) {
                Console.Write(num + " ");
            }
        }
    }
transposing the matrix. For every element in the original matrix, we want to move it from the ith row and jth column to the jth row and ith column of the transposed matrix. A straightforward nested for-loop can effortlessly execute this swap for all elements of the matrix.
***
    class Solution {

        public static int[,] TransformMatrix(int[,] matrix) {
            int rows = matrix.GetLength(0);
            int cols = matrix.GetLength(1);
            int[,] result = new int[cols, rows];

            for (int i = 0; i < rows; ++i) {
                for (int j = 0; j < cols; ++j) {
                    result[j, i] = matrix[i, j];
                }
            }
            return result;
        }

        public static void Main(string[] args) {
            // Initial matrix (2D array)
            int[,] matrix = {
                {1, 2, 3},
                {4, 5, 6}
            };

            // Call our function on the matrix and output the result
            int[,] transposed = TransformMatrix(matrix);
            for (int i = 0; i < transposed.GetLength(0); ++i) {
                for (int j = 0; j < transposed.GetLength(1); ++j) {
                    Console.Write(transposed[i, j] + " ");
                }
                Console.WriteLine();
            }
        }
    }
reflecting the original matrix over its secondary diagonal
***
    using System;

    class Program {

        public static int[,] ReflectOverSecondaryDiagonal(int[,] matrix) {
            int size = matrix.GetLength(0);
            int[,] newMatrix = new int[size, size];
            for (int i = 0; i < size; ++i) {
                // TODO: Complete the code to obtain the reflected square matrix in newMatrix.
                for (int j = 0; j < size ; ++j) {
                    newMatrix[i, j] = matrix[size-1-j, size-i-1];
                    newMatrix[size-1-j, size-i-1] = matrix[i, j];
            
                }
            
            }
            return newMatrix;
        }

        public static void Main(string[] args) {
            // Example square matrix to reflect over the secondary diagonal
            int[,] squareMatrix = {
                {1, 2, 3},
                {4, 5, 6},
                {7, 8, 9}
            };

            // TODO: Call the function on squareMatrix and store the result in transformedMatrix.
            // Print the transformed matrix.
            int[,] transformedMatrix = ReflectOverSecondaryDiagonal(squareMatrix);
            for (int i = 0; i < transformedMatrix.GetLength(0); ++i) {
                for (int j = 0; j <transformedMatrix.GetLength(1); ++j) {
                    Console.Write(transformedMatrix[i, j] + " ");
                }
                Console.WriteLine();
            }
        
        }
    }
***
     public static void Main()
        {
            int N = 10;
            for (int i =0; i <N; i++)
            {
            for (int j =0; j < N-i-1; j++)
            Console.Write(" ");
            for (int k=0; k < (2*i+1); k++)
            Console.Write("*");  
            Console.WriteLine();  
            }
        
        
        }
***
    using System.Collections.Generic;
    using System.Linq;
    using System;

    namespace Container
    {
      public class Container: IContainer
      {
       private List<int> numbers;
        public Container()
        {
          // write your code here
          numbers = new List<int>();
        }

        public void Add(int value)
        {
          // write your code here
          numbers.Add(value);
          Console.Writeline(numbers)      
        }

        public bool Delete(int value)
        {
          if(numbers.Contains(value)){
            return numbers.Remove(value);
          }
          // write your code here
          else
            return false;
        }

        public int GetMedian()
        {
          // write your code here
          if(numbers.Count == 0) {
            throw new Exception("Empty");
          }
          numbers.Sort();
          int mid = numbers.Count/2;
          return numbers[mid];
          //return 0;
        }
      }
    }
***
    <div class="container">
        <button id = "incrementButton">
            Click Me!
        </button>
        <div class="counter">
            <span class="counter-label">Times Clicked:</span>
            <span class="counter-value" id = "counter">0</span>
        </div>
    </div>
    <script>
        let count = 0;
        function increaseCounter(){
            count++;
            document.getElementById("counter").innerText = count;
        }
        document.addEventListener("DOMContentLoaded", function() {
            document.getElementById("incrementButton").addEventListener("click", increaseCounter)
        })
    </script>

***
    using System.Collections.Generic;
    using System;
    namespace Solution
    {
      public class IntegerContainer : IntegerContainerBase
      {
        private List<int> numbers = new List<int>();

      // TODO: implement interface methods here
        public override int Add(int value) {
      
          numbers.Add(value);
          Console.WriteLine($"Add value {value}");
          Console.WriteLine($"Add {numbers.Count}");
          return numbers.Count;
         }
     
         public override bool Delete(int value) {
          Console.WriteLine($"Delete value {value}");
          Console.WriteLine($"Delete {numbers.Count}");
          return numbers.Remove(value);
         }
      }
    }
***
    using System.Collections.Generic;
    using System;
    namespace Solution
    {
      public class IntegerContainer : IntegerContainerBase
      {
        private List<int> numbers = new List<int>();

      // TODO: implement interface methods here
        public override int Add(int value) {
  
          numbers.Add(value);
          Console.WriteLine($"Add value {value}");
          Console.WriteLine($"Add {numbers.Count}");
          return numbers.Count;
         }
 
         public override bool Delete(int value) {
          Console.WriteLine($"Delete value {value}");
          Console.WriteLine($"Delete {numbers.Count}");
          return numbers.Remove(value);
         }
     
         public override int? GetMedian() {
          // default implementation
          numbers.Sort();
      
          Console.WriteLine($"GetMedian count {numbers.Count}");
          foreach(var item in numbers) {
            Console.WriteLine($"GetMedian numbers {item}");
          }
          int mid;
          if(numbers.Count != 0) {
            if (numbers.Count % 2 !=0)
            mid = numbers.Count/2;
            else 
            mid = numbers.Count/2 -1;
            Console.WriteLine($"GetMedian mid {mid}");
            return numbers[mid];
          }
      
          else {
            Console.WriteLine($"GetMedian mid {null}");
            return null;
          }
      
        }
      }
    }

***
        //using System;
    //using System.Collections.Generic;

    //private HashSet<int> container = new HashSet<int>();

    string[] solution(string[][] queries) {

        //IntegerContainer container = new IntegerContainer();
            //HashSet<int> container = new HashSet<int>();
            List<int> container = new List<int>();
            List<string> results = new List<string>();

            foreach (var query in queries)
            {
                string command = query[0];
                string value = query[1];
            
                //Console.WriteLine($"{command} {value}");
                //foreach (var item in results) {
                    //Console.WriteLine($"{item}");
                //}

                if (command == "ADD") {
                    container.Add(int.Parse(value));
                    results.Add("");
                }
                else if (command == "REMOVE") {
                    var tmp = container.Remove(int.Parse(value));
                    results.Add(tmp ? "true" : "false");
                }    
                else if (command == "GET_NEXT") {
                    container.Sort();
                    string found = "";
                    foreach(var item in container){
                        if(item > int.Parse(value)){
                            found = item.ToString();
                            break;
                        }
                    }
                    results.Add(found);
                }
                else if (command == "EXISTS") {
                    results.Add(container.Contains(int.Parse(value)) ? "true" : "false");
                }
                //foreach (var item in results) {
                  //  Console.WriteLine($"{item}");
                //}
            }
        
            foreach (var item in results) {
                    Console.WriteLine($"{item}");
                }

            return results.ToArray();
    }
***
    function solution(line) {
      var atLeastOneDigit = false;
      if (line[line.length - 1] === '#') {
        var i = 0;
        var base = 0;
        while (i < line.length - 1 && '0' <= line[i] && line[i] <= '9') {
                base = base * 10 + (line.charCodeAt(i) - '0'.charCodeAt(0));
                i++;
            }
        if (base < 2 || base > 16) {
          return false;
        }
        i++;
        while (i < line.length - 1) {
          if (line[i] !== '_') {
            var digit = -1;
            if ('a' <= line[i] && line[i] <= 'f') {
              digit = line.charCodeAt(i) - 'a'.charCodeAt(0) + 10;
            }
            if ('A' <= line[i] && line[i] <= 'F') {
              digit = line.charCodeAt(i) - 'A'.charCodeAt(0) + 10;
            }
            if ('0' <= line[i] && line[i] <= '9') {
              digit = line.charCodeAt(i) - '0'.charCodeAt(0);
            }
            if (0 <= digit && digit < base) {
              atLeastOneDigit = true;
            }
            else {
              return false;
            }
          }
          i++;
        }
      }
      else {
        for (var i = 0; i < line.length; i++) {
          if (line[i] !== '_') {
            if ('0' <= line[i] && line[i] <= '9') {
              atLeastOneDigit = true;
            }
            else {
              return false;
            }
          }
        }
      }
      return atLeastOneDigit;
    }
***
    int solution(int n) {
        string nSt = n.ToString();
        int sum =0;
        foreach(char c in nSt){
            Console.WriteLine(c.ToString(), sum);
            sum += int.Parse(c.ToString());
        }
        return sum;
    }
***
    int[] solution(int[] heights) {
    
        List<int> highlightOrder = new List<int>();
        var heightsL = heights.ToList<int>();
    
        foreach (var item in heightsL)
        {
            List<int> highlights = GetHighlights(item);
            //foraech (var one in highlights ) {
                //Console.WriteLine(one);
            //}
        
            if (highlights.Count == 0)
            break;
        
            int minHighlightIndex = highlights[0];
            for (int i = 1; i < highlights.Count; i++){
                if(heights[highlights[i]] < heights[minHighlightIndex]){
                    minHighlightIndex = highlights[i];
                }
            }
            highlightOrder.Add(heights[minHighlightIndex]);
            heightsL.RemoveAt(minHighlightIndex);
            //return highlightOrder.ToArray();
        }
    //var sorted = heights.Sort();
        return highlightOrder.ToArray();
    }

    static List<int> GetHighlights(List<int> heights){
        List<int> highlights = new List<int>();
        int n = heights.Count;
        for(int i=0; i< n; i++){
            if((i==0 || heights[i] > heights[i-1]) && (i == n-1 || heights[i] > heights[i+1])){
                highlights.Add(i);
            }
        }
        return highlights;
    }

## 1. Arrays & Hashing

### [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/)
Given an integer array nums, return true if any value appears at least twice in the array, and return false if every element is distinct.
***
BRUT FORCE
***
    public class Solution {
        public bool HasDuplicate(int[] nums) {
            for (int i = 0; i < nums.Length; i++) {
                for (int j = i + 1; j < nums.Length; j++) {
                    if (nums[i] == nums[j]) {
                        return true;
                    }
                }
            }
            return false;
        }
    }

***
Sorting
***
    public class Solution {
        public bool HasDuplicate(int[] nums) {
            Array.Sort(nums);
            for (int i = 1; i < nums.Length; i++) {
                if (nums[i] == nums[i - 1]) {
                    return true;
                }
            }
            return false;
        }
    }
Hash Set
***
HashSet<int> set = new HashSet<int>();
set.Contains(x)
***

    public class Solution {
        public bool ContainsDuplicate(int[] nums) {
            HashSet<int> set = new HashSet<int>();
        
            foreach (int x in nums){
                if (set.Contains(x)) return true;
                set.Add(x);
            }
            return false;
        }
    }
Hash Set Length
***

    public class Solution {
         public bool HasDuplicate(int[] nums) {
             return new HashSet<int>(nums).Count < nums.Length;
         }
     }

***
### [Valid Anagram](https://leetcode.com/problems/valid-anagram/)
Given two strings s and t, return true if t is an anagram of s, and false otherwise.

An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
1. Sorting
***
    public class Solution {
        public bool IsAnagram(string s, string t) {
            if (s.Length != t.Length) {
                return false;
            }

            char[] sSort = s.ToCharArray();
            char[] tSort = t.ToCharArray();
            Array.Sort(sSort);
            Array.Sort(tSort);
            return sSort.SequenceEqual(tSort);
        }
    }
***
Hash Table
Dictionary<char, int> sCounts = new Dictionary<char, int>();
sCounts[s[i]] = 1 + (sCounts.ContainsKey(s[i]) ? sCounts[s[i]] : 0);
***
    public class Solution {
        public bool IsAnagram(string s, string t) {
           if (s.Length != t.Length) {
                return false;
           }

            Dictionary<char, int> countS = new Dictionary<char, int>();
            Dictionary<char, int> countT = new Dictionary<char, int>();
            for (int i = 0; i < s.Length; i++) {
                countS[s[i]] = countS.GetValueOrDefault(s[i], 0) + 1;
                countT[t[i]] = countT.GetValueOrDefault(t[i], 0) + 1;
            }
            return countS.Count == countT.Count && !countS.Except(countT).Any();
        }
    }

3. Hash Table (Optimal)
***
     public class Solution {
         public bool IsAnagram(string s, string t) {
             if (s.Length != t.Length) {
                 return false;
             }

             int[] count = new int[26];
             for (int i = 0; i < s.Length; i++) {
                 count[s[i] - 'a']++;
                 count[t[i] - 'a']--;
             }

             foreach (int val in count) {
                 if (val != 0) {
                     return false;
                 }
             }
             return true;
         }
     }

### [Two Sum](https://leetcode.com/problems/two-sum/)
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

You can return the answer in any order.

1. Brute Force
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            for (int i = 0; i < nums.Length; i++) {
                for (int j = i + 1; j < nums.Length; j++) {
                    if (nums[i] + nums[j] == target) {
                        return new int[]{i, j}; 
                    }
                }
            }
            return new int[0]; 
        }
    }

2. Sorting
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            List<int[]> A = new List<int[]>();
            for (int idx = 0; idx < nums.Length; idx++) {
                A.Add(new int[]{nums[idx], idx});
            }

            A.Sort((a, b) => a[0].CompareTo(b[0]));

            int i = 0, j = nums.Length - 1;
            while (i < j) {
                int cur = A[i][0] + A[j][0];
                if (cur == target) {
                    return new int[]{
                        Math.Min(A[i][1], A[j][1]), 
                        Math.Max(A[i][1], A[j][1])
                    };
                } else if (cur < target) {
                    i++;
                } else {
                    j--;
                }
            }
            return new int[0];
        }
    }

3. Hash Map (Two Pass)
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            // val -> index
            Dictionary<int, int> indices = new Dictionary<int, int>();  

            for (int i = 0; i < nums.Length; i++) {
                indices[nums[i]] = i;
            }

            for (int i = 0; i < nums.Length; i++) {
                int diff = target - nums[i];
                if (indices.ContainsKey(diff) && indices[diff] != i) {
                    return new int[]{i, indices[diff]};
                }
            }

            return new int[0];
        }
    }
Hash Map (One Pass)
***
Dictionary<int, int> indices = new Dictionary<int, int>();
indices.ContainsKey(diff)
***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            Dictionary<int, int> prevMap = new Dictionary<int, int>();

            for (int i = 0; i < nums.Length; i++) {
                var diff = target - nums[i];
                if (prevMap.ContainsKey(diff)) {
                    return new int[] {prevMap[diff], i};
                }
                prevMap[nums[i]] = i;
            }
            return null;
        }
    }

***
    public class Solution {
        public int[] TwoSum(int[] nums, int target) {
            Dictionary<int, int> indices = new Dictionary<int, int>();

            for (int i = 0; i < nums.Length; i++) {
                var diff = target - nums[i];
                if (indices.ContainsKey(diff)) {
                    return new int[] {indices[diff], i};
                }
                indices[nums[i]] = i;
            }
            return null;
        }
    }

### [Group Anagrams](https://leetcode.com/problems/group-anagrams/)
Given an array of strings strs, group the anagrams together. You can return the answer in any order.

An Anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
***
var groups = new Dictionary<string, IList<string>>();
char[] hash = new char[26];
***
    public class Solution {
        public IList<IList<string>> GroupAnagrams(string[] strs) {
            var groups = new Dictionary<string, IList<string>>();

            foreach (string s in strs) {
                char[] hash = new char[26];
                foreach (char c in s) {
                    hash[c - 'a']++;
                }
            
               string key = new string(hash);
                if (!groups.ContainsKey(key)) {
                    groups[key] = new List<string>();
                }
                groups[key].Add(s);
            }
            return groups.Values.ToList();
       }
    }

### [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
Given an integer array nums and an integer k, return the k most frequent elements. You may return the answer in any order.
***

    int[] arr = new int[k];
    var dict = new Dictionary<int, int>();
***

    public class Solution {
       public int[] TopKFrequent(int[] nums, int k) {
            int[] arr = new int[k];
            var dict = new Dictionary<int, int>();
            for (int i = 0; i < nums.Length; i++)
            {
                if (dict.ContainsKey(nums[i]))
                {
                    dict[nums[i]]++;
                }
                else
                {
                    dict.Add(nums[i], 1);    
                }
            }
        
            var pq = new PriorityQueue<int, int>();
            foreach (var key in dict.Keys)
            {
                pq.Enqueue(key, dict[key]);
                if (pq.Count > k) pq.Dequeue();
            }
            int i2 = k;
            while (pq.Count > 0) {
                arr[--i2] = pq.Dequeue();
            }
            return arr;
        }
    }

### [Product of Array Except Self](https://leetcode.com/problems/product-of-array-except-self/)
Given an integer array nums, return an array answer such that answer[i] is equal to the product of all the elements of nums except nums[i].

The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.

You must write an algorithm that runs in O(n) time and without using the division operation.
***
    int[] res = new int[nums.Length];    
***
    public class Solution {
        public int[] ProductExceptSelf(int[] nums) {
            int prefix = 1, postfix = 1;
            int[] res = new int[nums.Length];        
        
            for(int i = 0; i < nums.Length; i++){
                res[i] = prefix;
                prefix *= nums[i];             
            }
        
            for(int i = nums.Length-1; i>=0; i--){
                res[i] *= postfix;
                postfix *= nums[i];          
            }
            return res;
        }
    }

### [Encode and Decode Strings](https://www.lintcode.com/problem/659/)
Design an algorithm to encode a list of strings to a string. The encoded string is then sent over the network and is decoded back to the original list of strings.

Please implement encode and decode
***
    return string.Concat(strs.SelectMany(s=>  $"{s.Length}#{s}"));
    var res = new List<string>();
    int.TryParse(s.Substring(i, j-i), out var len);
***
    public class Codec {

       public string encode(IList<string> strs) {
          return string.Concat(strs.SelectMany(s=>  $"{s.Length}#{s}"));
       }

       public IList<string> decode(string s) {
          var res = new List<string>();
    
          var i = 0;
          while (i < s.Length) {
             var j = i;
             while (s[j] != '#') {
                ++j;
             }

             int.TryParse(s.Substring(i, j-i), out var len);
             j++;
             res.Add(s.Substring(j, len));
             i = j + len;
          }

          return res;
       }
    }

### [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/)
Given an unsorted array of integers nums, return the length of the longest consecutive elements sequence.

You must write an algorithm that runs in O(n) time.
***
    public class Solution {
        public int LongestConsecutive(int[] nums) {
            if (nums.Length < 2) return nums.Length;
        
            var set = new HashSet<int>(nums);
            var longest = 0;
            foreach (var n in set)
            {
                if (!set.Contains(n-1))
                {
                    var length = 0;
                    while (set.Contains(n+length))
                    {
                        length++;
                        longest = Math.Max(longest, length);
                    }
                }
            }
        
            return longest;
        }
    }


## 2. Two Pointers

### [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/)
A phrase is a palindrome if, after converting all uppercase letters into lowercase letters and removing all non-alphanumeric characters, it reads the same forward and backward. Alphanumeric characters include letters and numbers.

Given a string s, return true if it is a palindrome, or false otherwise.
***
    public class Solution {
        public bool IsPalindrome(string s) {
            int left = 0;
            int right = s.Length - 1;

            while (left < right) {
                if (!char.IsLetterOrDigit(s[left])) {
                    left++;
                } else if (!char.IsLetterOrDigit(s[right])) {
                    right--;
                } else {
                    if (char.ToLower(s[left]) != char.ToLower(s[right])) {
                        return false;
                    }
                    left++;
                    right--;
                }
            }
            return true;
        }
    }

### [3Sum](https://leetcode.com/problems/3sum/)
Given an integer array nums, return all the triplets [nums[i], nums[j], nums[k]] such that i != j, i != k, and j != k, and nums[i] + nums[j] + nums[k] == 0.

Notice that the solution set must not contain duplicate triplets.
***
    public class Solution {
        public IList<IList<int>> ThreeSum(int[] nums) {
            List<IList<int>> res = new List<IList<int>>();
            int left, right;
            Array.Sort(nums);
        
            for(int i = 0; i < nums.Length; i++){
                if(i > 0 && nums[i] == nums[i-1]){
                    continue;
                }
            
                left = i+1;
                right = nums.Length-1;
            
                while(left < right){
                    if(nums[i] + nums[left] + nums[right] > 0){
                        right--;                    
                    }else if(nums[i] + nums[left] + nums[right] < 0){
                        left++;
                    }else {
                        res.Add(new List<int> {nums[i], nums[left], nums[right]});
                        left++;
                        while(nums[left] == nums[left-1] && left < right){
                            left++;
                        }
                    }
                }
            }
            return res;
        }
    }

### [Container With Most Water](https://leetcode.com/problems/container-with-most-water/)
You are given an integer array height of length n. There are n vertical lines drawn such that the two endpoints of the ith line are (i, 0) and (i, height[i]).

Find two lines that together with the x-axis form a container, such that the container contains the most water.

Return the maximum amount of water a container can store.

Notice that you may not slant the container.
***
    public class Solution {
        public int MaxArea(int[] height) {
            int res = 0, area = 0, left = 0, right = height.Length-1;
        
            while (left < right){
           
                area = (Math.Min(height[left], height[right])) * (right - left);
                res = Math.Max(area, res);
            
                if(height[left] < height[right]){
                    left++;
                }else{
                    right--;
                }
            
            }
            return res;
        }
    }


## 3 Sliding Window
### [Best Time to Buy And Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/)
You are given an array prices where prices[i] is the price of a given stock on the ith day.

You want to maximize your profit by choosing a single day to buy one stock and choosing a different day in the future to sell that stock.

Return the maximum profit you can achieve from this transaction. If you cannot achieve any profit, return 0.

***

    public class Solution {
        public int MaxProfit(int[] prices) {
            int maxProfit = 0;
            int minPrice = prices[0];

            for (int i = 1; i < prices.Length; i++) {
                int currPrice = prices[i];
                minPrice = Math.Min(minPrice, currPrice);
                maxProfit = Math.Max(maxProfit, currPrice - minPrice);
            }
            return maxProfit;
        }
    }

### [Top K Frequent Elements](https://leetcode.com/problems/top-k-frequent-elements/)
Longest Substring Without Repeating Characters
https://leetcode.com/problems/longest-substring-without-repeating-characters/

Given a string s, find the length of the longest substring without repeating characters.
***

    public class Solution {
        public int LengthOfLongestSubstring(string s) {
            int leftPointer = 0, rightPointer = 0, maxLength = 0;
            HashSet<int> chars = new HashSet<int>();

            while (rightPointer < s.Length) {
                char currChar = s[rightPointer];
                if (chars.Contains(currChar)) { // Move left pointer until all duplicate chars removed
                    chars.Remove(s[leftPointer]);
                    leftPointer++;
                } else {
                    chars.Add(currChar);
                    maxLength = Math.Max(maxLength, rightPointer - leftPointer + 1);
                    rightPointer++;
                }
            }
            return maxLength;
        }
    }

### [Longest Repeating Character Replacement](https://leetcode.com/problems/longest-repeating-character-replacement/)
You are given a string s and an integer k. You can choose any character of the string and change it to any other uppercase English character. You can perform this operation at most k times.

Return the length of the longest substring containing the same letter you can get after performing the above operations.
***
    public class Solution {
        public int CharacterReplacement(string s, int k) {
            int left = 0, maxLength = 0;
            int mostFrequentLetterCount = 0; // Count of most frequent letter in the window
            int[] charCounts = new int[26]; // Counts per letter

            for (int right = 0; right < s.Length; right++) {
                charCounts[s[right] - 'A']++;
                mostFrequentLetterCount = Math.Max(mostFrequentLetterCount, charCounts[s[right] - 'A']);

                int lettersToChange = (right - left + 1) - mostFrequentLetterCount;
                if (lettersToChange > k) { // Window is invalid, decrease char count and move left pointer
                    charCounts[s[left] - 'A']--;
                    left++;
                }

                maxLength = Math.Max(maxLength, (right - left + 1));
            }
            return maxLength;
        }
    }

### [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)
Given two strings s and t of lengths m and n respectively, return the minimum window substring of s such that every character in t (including duplicates) is included in the window. If there is no such substring, return the empty string "".

The testcases will be generated such that the answer is unique.
***
    public class Solution
    {

        public string MinWindow(string s, string t)

        {
            if (string.IsNullOrEmpty(t)) return string.Empty;

            var countT = new Dictionary<char, int>();
            var window = new Dictionary<char, int>();

            foreach (var c in t)
            {
                AddCharToDictionary(c, countT);
            }

            var have = 0;
            var need = countT.Count;
            var left = 0;
            var res = new[] { -1, -1 };
            var resultLength = int.MaxValue;
            for (var right = 0; right < s.Length; right++)
            {
                var c = s[right];
                AddCharToDictionary(c, window);

                if (countT.ContainsKey(c) && window[c] == countT[c]) have++;

                while (have == need)
                {
                    // update our result
                    var windowSize = right - left + 1;
                    if (windowSize < resultLength)
                    {
                        res = new[] { left, right };
                        resultLength = windowSize;
                    }

                    // pop from the left of our window
                    window[s[left]]--;
                    if (countT.ContainsKey(s[left]) && window[s[left]] < countT[s[left]])
                    {
                        have--;
                    }

                    left++;
                }
            }

            return resultLength == int.MaxValue
               ? string.Empty
               : s.Substring(res[0], res[1] - res[0] + 1);
        }

        private void AddCharToDictionary(char c, IDictionary<char, int> dict)
        {
            if (dict.ContainsKey(c)) dict[c]++;
            else dict.Add(c, 1);
        }
    }

## 4. Stack

### [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/)
Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:

Open brackets must be closed by the same type of brackets.
Open brackets must be closed in the correct order.
Every close bracket has a corresponding open bracket of the same type.
***
    public class Solution {
        public bool IsValid(string s) {
            var stack = new Stack<char>();
            var pairs = new Dictionary<char, char>() {
                [')'] = '(',
                [']'] = '[',
                ['}'] = '{'
            };

            foreach (char c in s) {
                if (!pairs.ContainsKey(c)) {
                    stack.Push(c);
                } else if (stack.Count == 0 || stack.Pop() != pairs[c]) {
                    return false;
                }
            }

            return stack.Count == 0;
        }
    }

## 5. Binary Search
### [Find Minimum In Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
Suppose an array of length n sorted in ascending order is rotated between 1 and n times. For example, the array nums = [0,1,2,4,5,6,7] might become:

[4,5,6,7,0,1,2] if it was rotated 4 times.
[0,1,2,4,5,6,7] if it was rotated 7 times.
Notice that rotating an array [a[0], a[1], a[2], ..., a[n-1]] 1 time results in the array [a[n-1], a[0], a[1], a[2], ..., a[n-2]].

Given the sorted rotated array nums of unique elements, return the minimum element of this array.

You must write an algorithm that runs in O(log n) time.
***
    public class Solution {
        public int FindMin(int[] nums) {
            int left = 0, right = nums.Length - 1;
            while (left <= right) {
                if (nums[left] <= nums[right]) {
                    return nums[left];
                }
                int mid = (left + right) / 2;
                if (nums[mid] >= nums[left]) {
                    left = mid + 1;
                }
                else {
                    right = mid;
                }
            }
            return 0;
        }
    }

### [Search In Rotated Sorted Array](https://leetcode.com/problems/search-in-rotated-sorted-array/)
There is an integer array nums sorted in ascending order (with distinct values).

Prior to being passed to your function, nums is possibly rotated at an unknown pivot index k (1 <= k < nums.length) such that the resulting array is [nums[k], nums[k+1], ..., nums[n-1], nums[0], nums[1], ..., nums[k-1]] (0-indexed). For example, [0,1,2,4,5,6,7] might be rotated at pivot index 3 and become [4,5,6,7,0,1,2].

Given the array nums after the possible rotation and an integer target, return the index of target if it is in nums, or -1 if it is not in nums.

You must write an algorithm with O(log n) runtime complexity.
***
    public class Solution {
        public int Search(int[] nums, int target) {
            int low = 0;
            int high = nums.Length - 1;
        
            while(low <= high) {
                var mid = (low + high) / 2;
            
                if(nums[mid] == target) {
                    return mid;
                } else if(nums[low] <= nums[mid]) {
                    if(target > nums[mid] ||  target < nums[low]) 
                        low = mid + 1;
                    else high = mid - 1;
                } else {
                    if(target < nums[mid] || target > nums[high]) 
                        high = mid - 1;
                    else low = mid + 1;
                }
            }
        
        
            return -1;
        }
    }

## 6. Linked List
### [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/)
Given the head of a singly linked list, reverse the list, and return the reversed list.
***
    /**
     * Definition for singly-linked list.
     * public class ListNode {
     *     public int val;
     *     public ListNode next;
     *     public ListNode(int val=0, ListNode next=null) {
     *         this.val = val;
     *         this.next = next;
     *     }
     * }
     */
    public class Solution
    {
        public ListNode ReverseList(ListNode head)
        {
            ListNode prev = null, curr = head;

            while (curr != null)
            {
                var temp = curr.next;
                curr.next = prev;
                prev = curr;
                curr = temp;
            }
            return prev;
        }
    }
### [Merge Two Sorted Lists](https://leetcode.com/problems/merge-two-sorted-lists/)


You are given the heads of two sorted linked lists list1 and list2.

Merge the two lists in a one sorted list. The list should be made by splicing together the nodes of the first two lists.

Return the head of the merged linked list.
***
    /**
     * Definition for singly-linked list.
     * public class ListNode {
     *     public int val;
     *     public ListNode next;
     *     public ListNode(int val=0, ListNode next=null) {
     *         this.val = val;
     *         this.next = next;
     *     }
     * }
     */
    public class Solution {
        public ListNode MergeTwoLists(ListNode list1, ListNode list2) {
            var dummy = new ListNode();
            var tail = dummy;
        
            while(list1 is not null && list2 is not null) {
                if(list1.val < list2.val) {
                    tail.next = list1;
                    list1 = list1.next;
                }
                else {
                    tail.next = list2;
                    list2 = list2.next;
                }
                tail = tail.next;
            }
        
            if(list1 is not null)
                tail.next = list1;
            else if(list2 is not null)
                tail.next = list2;
        
            return dummy.next;
        }
    }

## 7. Trees
### [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
Given the root of a binary tree, invert the tree, and return its root.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution
    {
        public TreeNode InvertTree(TreeNode root)
        {
            if (root == null) return null;

            var tmp = root.left;
            root.left = root.right;
            root.right = tmp;

            InvertTree(root.left);
            InvertTree(root.right);

            return root;
        }
    }
### [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
Given the root of a binary tree, return its maximum depth.

A binary tree's maximum depth is the number of nodes along the longest path from the root node down to the farthest leaf node.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution
    {
        public int MaxDepth(TreeNode root)
        {
            if (root == null) return 0;

            return 1 + Math.Max(MaxDepth(root.left), MaxDepth(root.right));
        }
    }

### [Same Tree](https://leetcode.com/problems/same-tree/)
Given the roots of two binary trees p and q, write a function to check if they are the same or not.

Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution {
        public bool IsSameTree(TreeNode p, TreeNode q) {
            if (p == null || q == null)
                return p == q;
        
            return
                p.val == q.val &&
                IsSameTree(p.left, q.left) &&
                IsSameTree(p.right, q.right);
        }
    }
### [Subtree of Another Tree](https://leetcode.com/problems/subtree-of-another-tree/)
Given the roots of two binary trees root and subRoot, return true if there is a subtree of root with the same structure and node values of subRoot and false otherwise.

A subtree of a binary tree tree is a tree that consists of a node in tree and all of this node's descendants. The tree tree could also be considered as a subtree of itself.
***
    /**
     * Definition for a binary tree node.
     * public class TreeNode {
     *     public int val;
     *     public TreeNode left;
     *     public TreeNode right;
     *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
     *         this.val = val;
     *         this.left = left;
     *         this.right = right;
     *     }
     * }
     */
    public class Solution {
        public bool IsSubtree(TreeNode root, TreeNode subRoot) {
            if (root == null) return root == subRoot;
            if (root.val == subRoot?.val && IsSameTree(root, subRoot)) return true;

            return IsSubtree(root.left, subRoot) || IsSubtree(root.right, subRoot);
        }

        public bool IsSameTree(TreeNode p, TreeNode q) {
            if (p == null || q == null) return p == q;

            return p.val == q.val 
                && IsSameTree(p.left, q.left) 
                && IsSameTree(p.right, q.right);
        }
    }


## 8. Tries
## 9. Heap / Priority Queue
## 10. Backtracking
## 11. Graphs
## 12. Advanced Graphs
## 13. 1-D Dynamic Programming
## 14. 2-D Dynamic Programming

## 15. Bit Manipulation
### [Number of 1 Bits](https://leetcode.com/problems/number-of-1-bits/)
Write a function that takes the binary representation of an unsigned integer and returns the number of '1' bits it has (also known as the Hamming weight).

Note:

Note that in some languages, such as Java, there is no unsigned integer type. In this case, the input will be given as a signed integer type. It should not affect your implementation, as the integer's internal binary representation is the same, whether it is signed or unsigned.
In Java, the compiler represents the signed integers using 2's complement notation. Therefore, in Example 3, the input represents the signed integer. -3.
***
    public class Solution {
        public int HammingWeight(uint n) {
            var binary = Convert.ToString(n, 2);
            var hammingWeight = 0;
            for (int i = 0; i < binary.Length; i++)
            {
                hammingWeight += binary[i] - '0';
            }
            return hammingWeight;
        }
    }
[Contains Duplicate](https://github.com/realestateexplorer/relatedToCh/wiki#contains-duplicate)
### Contains Duplicate | Easy |  
### Valid Anagram | Easy |  
### Two Sum | Easy |  
### Group Anagrams | Medium |  
### Top K Frequent Elements | Medium |  
### Encode and Decode Strings | Medium |  
### Product of Array Except Self | Medium |  
### Valid Sudoku | Medium |
  
You are given a a 9 x 9 Sudoku board board. A Sudoku board is valid if the following rules are followed:

Each row must contain the digits 1-9 without duplicates.
Each column must contain the digits 1-9 without duplicates.
Each of the nine 3 x 3 sub-boxes of the grid must contain the digits 1-9 without duplicates.
Return true if the Sudoku board is valid, otherwise return false
Note: A board does not need to be full or be solvable to be valid.
***
    public class Solution {
        public bool IsValidSudoku(char[][] board) {
            for (int row = 0; row < 9; row++) {
                HashSet<char> seen = new HashSet<char>();
                for (int i = 0; i < 9; i++) {
                    if (board[row][i] == '.') continue;
                    if (seen.Contains(board[row][i])) return false;
                    seen.Add(board[row][i]);
                }
            }
        
            for (int col = 0; col < 9; col++) {
                HashSet<char> seen = new HashSet<char>();
                for (int i = 0; i < 9; i++) {
                    if (board[i][col] == '.') continue;
                    if (seen.Contains(board[i][col])) return false;
                    seen.Add(board[i][col]);
                }
            }
        
            for (int square = 0; square < 9; square++) {
                HashSet<char> seen = new HashSet<char>();
                for (int i = 0; i < 3; i++) {
                    for (int j = 0; j < 3; j++) {
                        int row = (square / 3) * 3 + i;
                        int col = (square % 3) * 3 + j;
                        if (board[row][col] == '.') continue;
                        if (seen.Contains(board[row][col])) return false;
                        seen.Add(board[row][col]);
                    }
                }
            }
        
            return true;
        }
    }
### Longest Consecutive Sequence | Medium |  
### Valid Palindrome | Easy |  
### Two Sum II Input Array Is Sorted | Medium |  
### 3Sum | Medium |  
### Container With Most Water | Medium |  
### Trapping Rain Water | Hard |
1. Brute Force
public class Solution {
    public int Trap(int[] height) {
        if (height == null || height.Length == 0) {
            return 0;
        }
        int n = height.Length;
        int res = 0;

        for (int i = 0; i < n; i++) {
            int leftMax = height[i];
            int rightMax = height[i];

            for (int j = 0; j < i; j++) {
                leftMax = Math.Max(leftMax, height[j]);
            }
            for (int j = i + 1; j < n; j++) {
                rightMax = Math.Max(rightMax, height[j]);
            }

            res += Math.Min(leftMax, rightMax) - height[i];
        }

        return res;
    }
}
2. Prefix & Suffix Arrays
public class Solution {
    public int Trap(int[] height) {
        int n = height.Length;
        if (n == 0) {
            return 0;
        }

        int[] leftMax = new int[n];
        int[] rightMax = new int[n];

        leftMax[0] = height[0];
        for (int i = 1; i < n; i++) {
            leftMax[i] = Math.Max(leftMax[i - 1], height[i]);
        }

        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = Math.Max(rightMax[i + 1], height[i]);
        }

        int res = 0;
        for (int i = 0; i < n; i++) {
            res += Math.Min(leftMax[i], rightMax[i]) - height[i];
        }
        return res;
    }
}
3. Stack
public class Solution {
    public int Trap(int[] height) {
        if (height.Length == 0) {
            return 0;
        }

        Stack<int> stack = new Stack<int>();
        int res = 0;

        for (int i = 0; i < height.Length; i++) {
            while (stack.Count > 0 && height[i] >= height[stack.Peek()]) {
                int mid = height[stack.Pop()];
                if (stack.Count > 0) {
                    int right = height[i];
                    int left = height[stack.Peek()];
                    int h = Math.Min(right, left) - mid;
                    int w = i - stack.Peek() - 1;
                    res += h * w;
                }
            }
            stack.Push(i);
        }
        return res;
    }
}
4. Two Pointers
public class Solution {
    public int Trap(int[] height) {
        if (height == null || height.Length == 0) {
            return 0;
        }

        int l = 0, r = height.Length - 1;
        int leftMax = height[l], rightMax = height[r];
        int res = 0;
        while (l < r) {
            if (leftMax < rightMax) {
                l++;
                leftMax = Math.Max(leftMax, height[l]);
                res += leftMax - height[l];
            } else {
                r--;
                rightMax = Math.Max(rightMax, height[r]);
                res += rightMax - height[r];
            }
        }
        return res;
    }
}

### Best Time to Buy And Sell Stock | Easy |  
### Longest Substring Without Repeating Characters | Medium |  
Given a string s, find the length of the longest substring without duplicate characters.

A substring is a contiguous sequence of characters within a string.

Example 1:

Input: s = "zxyzxyz"

Output: 3
Explanation: The string "xyz" is the longest without duplicate characters.

Example 2:

Input: s = "xxxx"

Output: 1
Constraints:

0 <= s.length <= 1000
s may consist of printable ASCII characters.
1. Brute Force
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        int res = 0;
        for (int i = 0; i < s.Length; i++) {
            HashSet<char> charSet = new HashSet<char>();
            for (int j = i; j < s.Length; j++) {
                if (charSet.Contains(s[j])) {
                    break;
                }
                charSet.Add(s[j]);
            }
            res = Math.Max(res, charSet.Count);
        }
        return res;
    }
}
2. Sliding Window
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        HashSet<char> charSet = new HashSet<char>();
        int l = 0;
        int res = 0;

        for (int r = 0; r < s.Length; r++) {
            while (charSet.Contains(s[r])) {
                charSet.Remove(s[l]);
                l++;
            }
            charSet.Add(s[r]);
            res = Math.Max(res, r - l + 1);
        }
        return res;
    }
}
3. Sliding Window (Optimal)
public class Solution {
    public int LengthOfLongestSubstring(string s) {
        Dictionary<char, int> mp = new Dictionary<char, int>();
        int l = 0, res = 0;
        
        for (int r = 0; r < s.Length; r++) {
            if (mp.ContainsKey(s[r])) {
                l = Math.Max(mp[s[r]] + 1, l);
            }
            mp[s[r]] = r;
            res = Math.Max(res, r - l + 1);
        }
        return res;
    }
}
### Longest Repeating Character Replacement | Medium |
You are given a string s consisting of only uppercase english characters and an integer k. You can choose up to k characters of the string and replace them with any other uppercase English character.

After performing at most k replacements, return the length of the longest substring which contains only one distinct character.

Example 1:

Input: s = "XYYX", k = 2

Output: 4
Explanation: Either replace the 'X's with 'Y's, or replace the 'Y's with 'X's.

Example 2:

Input: s = "AAABABB", k = 1

Output: 5
Constraints:

1 <= s.length <= 1000
0 <= k <= s.length
1. Brute Force
public class Solution {
    public int CharacterReplacement(string s, int k) {
        int res = 0;
        for (int i = 0; i < s.Length; i++) {
            Dictionary<char, int> count = new Dictionary<char, int>();
            int maxf = 0;
            for (int j = i; j < s.Length; j++) {
                if (count.ContainsKey(s[j])) {
                    count[s[j]]++;
                } else {
                    count[s[j]] = 1;
                }
                maxf = Math.Max(maxf, count[s[j]]);
                if ((j - i + 1) - maxf <= k) {
                    res = Math.Max(res, j - i + 1);
                }
            }
        }
        return res;
    }
}
2. Sliding Window
public class Solution {
    public int CharacterReplacement(string s, int k) {
        int res = 0;
        HashSet<char> charSet = new HashSet<char>(s);

        foreach (char c in charSet) {
            int count = 0, l = 0;
            for (int r = 0; r < s.Length; r++) {
                if (s[r] == c) {
                    count++;
                }

                while ((r - l + 1) - count > k) {
                    if (s[l] == c) {
                        count--;
                    }
                    l++;
                }

                res = Math.Max(res, r - l + 1);
            }
        }
        return res;
    }
}
3. Sliding Window (Optimal)
public class Solution {
    public int CharacterReplacement(string s, int k) {
        Dictionary<char, int> count = new Dictionary<char, int>();
        int res = 0;

        int l = 0, maxf = 0;
        for (int r = 0; r < s.Length; r++) {
            if (count.ContainsKey(s[r])) {
                count[s[r]]++;
            } else {
                count[s[r]] = 1;
            }
            maxf = Math.Max(maxf, count[s[r]]);

            while ((r - l + 1) - maxf > k) {
                count[s[l]]--;
                l++;
            }
            res = Math.Max(res, r - l + 1);
        }

        return res;
    }
}
### Permutation In String | Medium |
You are given two strings s1 and s2.

Return true if s2 contains a permutation of s1, or false otherwise. That means if a permutation of s1 exists as a substring of s2, then return true.

Both strings only contain lowercase letters.

Example 1:

Input: s1 = "abc", s2 = "lecabee"

Output: true
Explanation: The substring "cab" is a permutation of "abc" and is present in "lecabee".

Example 2:

Input: s1 = "abc", s2 = "lecaabee"

Output: false
Constraints:

1 <= s1.length, s2.length <= 1000
1. Brute Force
public class Solution {
    public bool CheckInclusion(string s1, string s2) {
        char[] s1Arr = s1.ToCharArray();
        Array.Sort(s1Arr);
        string sortedS1 = new string(s1Arr);

        for (int i = 0; i < s2.Length; i++) {
            for (int j = i; j < s2.Length; j++) {
                char[] subStrArr = s2.Substring(i, j - i + 1).ToCharArray();
                Array.Sort(subStrArr);
                string sortedSubStr = new string(subStrArr);

                if (sortedSubStr == sortedS1) {
                    return true;
                }
            }
        }
        return false;
    }
}
2. Hash Table
public class Solution {
    public bool CheckInclusion(string s1, string s2) {
        Dictionary<char, int> count1 = new Dictionary<char, int>();
        foreach (char c in s1) {
            if (count1.ContainsKey(c)) {
                count1[c]++;
            } else {
                count1[c] = 1;
            }
        }

        int need = count1.Count;
        for (int i = 0; i < s2.Length; i++) {
            Dictionary<char, int> count2 = new Dictionary<char, int>();
            int cur = 0;
            for (int j = i; j < s2.Length; j++) {
                char c = s2[j];
                if (count2.ContainsKey(c)) {
                    count2[c]++;
                } else {
                    count2[c] = 1;
                }

                if (!count1.ContainsKey(c) || count1[c] < count2[c]) {
                    break;
                }

                if (count1[c] == count2[c]) {
                    cur++;
                }

                if (cur == need) {
                    return true;
                }
            }
        }
        return false;
    }
}
3. Sliding Window
public class Solution {
    public bool CheckInclusion(string s1, string s2) {
        if (s1.Length > s2.Length) {
            return false;
        }

        int[] s1Count = new int[26];
        int[] s2Count = new int[26];
        for (int i = 0; i < s1.Length; i++) {
            s1Count[s1[i] - 'a']++;
            s2Count[s2[i] - 'a']++;
        }

        int matches = 0;
        for (int i = 0; i < 26; i++) {
            if (s1Count[i] == s2Count[i]) {
                matches++;
            }
        }

        int l = 0;
        for (int r = s1.Length; r < s2.Length; r++) {
            if (matches == 26) {
                return true;
            }

            int index = s2[r] - 'a';
            s2Count[index]++;
            if (s1Count[index] == s2Count[index]) {
                matches++;
            } else if (s1Count[index] + 1 == s2Count[index]) {
                matches--;
            }

            index = s2[l] - 'a';
            s2Count[index]--;
            if (s1Count[index] == s2Count[index]) {
                matches++;
            } else if (s1Count[index] - 1 == s2Count[index]) {
                matches--;
            }
            l++;
        }

        return matches == 26;
    }
}

### Minimum Window Substring | Hard |  
### Sliding Window Maximum | Hard |  
### Valid Parentheses | Easy |
You are given a string s consisting of the following characters: '(', ')', '{', '}', '[' and ']'.

The input string s is valid if and only if:

Every open bracket is closed by the same type of close bracket.
Open brackets are closed in the correct order.
Every close bracket has a corresponding open bracket of the same type.
Return true if s is a valid string, and false otherwise.

Example 1:

Input: s = "[]"

Output: true
Example 2:

Input: s = "([{}])"

Output: true
Example 3:

Input: s = "[(])"

Output: false
Explanation: The brackets are not closed in the correct order.

Constraints:

1 <= s.length <= 1000
1. Brute Force
public class Solution {
    public bool IsValid(string s) {
        while (s.Contains("()") || s.Contains("{}") || s.Contains("[]")) {
            s = s.Replace("()", "");
            s = s.Replace("{}", "");
            s = s.Replace("[]", "");
        }
        return s == "";
    }
}
2. Stack
public class Solution {
    public bool IsValid(string s) {
        Stack<char> stack = new Stack<char>();
        Dictionary<char, char> closeToOpen = new Dictionary<char, char> {
            { ')', '(' },
            { ']', '[' },
            { '}', '{' }
        };

        foreach (char c in s) {
            if (closeToOpen.ContainsKey(c)) {
                if (stack.Count > 0 && stack.Peek() == closeToOpen[c]) {
                    stack.Pop();
                } else {
                    return false;
                }
            } else {
                stack.Push(c);
            }
        }
        return stack.Count == 0;
    }
}
### Min Stack | Medium | 
Design a stack class that supports the push, pop, top, and getMin operations.

MinStack() initializes the stack object.
void push(int val) pushes the element val onto the stack.
void pop() removes the element on the top of the stack.
int top() gets the top element of the stack.
int getMin() retrieves the minimum element in the stack.
Each function should run in 
O
(
1
)
O(1) time.

Example 1:

Input: ["MinStack", "push", 1, "push", 2, "push", 0, "getMin", "pop", "top", "getMin"]

Output: [null,null,null,null,0,null,2,1]

Explanation:
MinStack minStack = new MinStack();
minStack.push(1);
minStack.push(2);
minStack.push(0);
minStack.getMin(); // return 0
minStack.pop();
minStack.top();    // return 2
minStack.getMin(); // return 1
Constraints:

-2^31 <= val <= 2^31 - 1.
pop, top and getMin will always be called on non-empty stacks.
1. Brute Force
public class MinStack {
    private Stack<int> stack;

    public MinStack() {
        stack = new Stack<int>();
    }
    
    public void Push(int val) {
        stack.Push(val);
    }
    
    public void Pop() {
        stack.Pop();
    }
    
    public int Top() {
        return stack.Peek();
    }
    
    public int GetMin() {
        Stack<int> tmp = new Stack<int>();
        int mini = stack.Peek();

        while (stack.Count > 0) {
            mini = System.Math.Min(mini, stack.Peek());
            tmp.Push(stack.Pop());
        }
        
        while (tmp.Count > 0) {
            stack.Push(tmp.Pop());
        }
        
        return mini;
    }
}
2. Two Stacks
public class MinStack {
    
    private Stack<int> stack;
    private Stack<int> minStack;

    public MinStack() {
        stack = new Stack<int>();
        minStack = new Stack<int>();
    }

    public void Push(int val) {
        stack.Push(val);
        val = Math.Min(val, minStack.Count == 0 ? val : minStack.Peek());
        minStack.Push(val);
    }

    public void Pop() {
        stack.Pop();
        minStack.Pop();
    }

    public int Top() {
        return stack.Peek();
    }

    public int GetMin() {
        return minStack.Peek();
    }
}
3. One Stack
public class MinStack {
    private long min;
    private Stack<long> stack;

    public MinStack() {
        stack = new Stack<long>();
    }

    public void Push(int val) {
        if (stack.Count == 0) {
            stack.Push(0L);
            min = val;
        } else {
            stack.Push(val - min);
            if (val < min) min = val;
        }
    }

    public void Pop() {
        if (stack.Count == 0) return;

        long pop = stack.Pop();

        if (pop < 0) min -= pop;
    }

    public int Top() {
        long top = stack.Peek();
        return top > 0 ? (int)(top + min) : (int)(min);
    }

    public int GetMin() {
        return (int)min;
    }
} 
### Evaluate Reverse Polish Notation | Medium |  
### Generate Parentheses | Medium |  
### Daily Temperatures | Medium |  
### Car Fleet | Medium |  
### Largest Rectangle In Histogram | Hard |  
### Binary Search | Easy |  
### Search a 2D Matrix | Medium |  
### Koko Eating Bananas | Medium |  
### Find Minimum In Rotated Sorted Array | Medium |  
### Search In Rotated Sorted Array | Medium |  
### Time Based Key Value Store | Medium |  
### Median of Two Sorted Arrays | Hard |  
### Reverse Linked List | Easy |  
### Merge Two Sorted Lists | Easy |
You are given the heads of two sorted linked lists list1 and list2.

Merge the two lists into one sorted linked list and return the head of the new sorted linked list.

The new list should be made up of nodes from list1 and list2.

Example 1:



Input: list1 = [1,2,4], list2 = [1,3,5]

Output: [1,1,2,3,4,5]
Example 2:

Input: list1 = [], list2 = [1,2]

Output: [1,2]
Example 3:

Input: list1 = [], list2 = []

Output: []
Constraints:

0 <= The length of the each list <= 100.
-100 <= Node.val <= 100
1. Recursion
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
 
public class Solution {
    public ListNode MergeTwoLists(ListNode list1, ListNode list2) {
        if (list1 == null) {
            return list2;
        }
        if (list2 == null) {
            return list1;
        }
        if (list1.val <= list2.val) {
            list1.next = MergeTwoLists(list1.next, list2);
            return list1;
        } else {
            list2.next = MergeTwoLists(list1, list2.next);
            return list2;
        }
    }
}
2. Iteration
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */
 
public class Solution {
    public ListNode MergeTwoLists(ListNode list1, ListNode list2) {
        ListNode dummy = new ListNode(0);
        ListNode node = dummy;

        while (list1 != null && list2 != null) {
            if (list1.val < list2.val) {
                node.next = list1;
                list1 = list1.next;
            } else {
                node.next = list2;
                list2 = list2.next;
            }
            node = node.next;
        }

        if (list1 != null) {
            node.next = list1;
        } else {
            node.next = list2;
        }

        return dummy.next;
    }
}  
### Linked List Cycle | Easy |
Given the beginning of a linked list head, return true if there is a cycle in the linked list. Otherwise, return false.

There is a cycle in a linked list if at least one node in the list can be visited again by following the next pointer.

Internally, index determines the index of the beginning of the cycle, if it exists. The tail node of the list will set it's next pointer to the index-th node. If index = -1, then the tail node points to null and no cycle exists.

Note: index is not given to you as a parameter.

Example 1:



Input: head = [1,2,3,4], index = 1

Output: true
Explanation: There is a cycle in the linked list, where the tail connects to the 1st node (0-indexed).

Example 2:

Input: head = [1,2], index = -1

Output: false
Constraints:

1 <= Length of the list <= 1000.
-1000 <= Node.val <= 1000
index is -1 or a valid index in the linked list.

1. Hash Set
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

public class Solution {
    public bool HasCycle(ListNode head) {
        HashSet<ListNode> seen = new HashSet<ListNode>();
        ListNode cur = head;
        while (cur != null) {
            if (seen.Contains(cur)) {
                return true;
            }
            seen.Add(cur);
            cur = cur.next;
        }
        return false;
    }
}
2. Fast And Slow Pointers
/**
 * Definition for singly-linked list.
 * public class ListNode {
 *     public int val;
 *     public ListNode next;
 *     public ListNode(int val=0, ListNode next=null) {
 *         this.val = val;
 *         this.next = next;
 *     }
 * }
 */

public class Solution {
    public bool HasCycle(ListNode head) {
        ListNode slow = head, fast = head;

        while (fast != null && fast.next != null) {
            fast = fast.next.next;
            slow = slow.next;
            if (slow.Equals(fast)) return true;
        }
        return false;
    }
}
### Reorder List | Medium |  
### Remove Nth Node From End of List | Medium |  
### Copy List With Random Pointer | Medium |  
### Add Two Numbers | Medium |  
### Find The Duplicate Number | Medium |  
### LRU Cache | Medium |  
### Merge K Sorted Lists | Hard |  
### Reverse Nodes In K Group | Hard |  
### Invert Binary Tree | Easy |  
### Maximum Depth of Binary Tree | Easy |  
### Diameter of Binary Tree | Easy |
The diameter of a binary tree is defined as the length of the longest path between any two nodes within the tree. The path does not necessarily have to pass through the root.

The length of a path between two nodes in a binary tree is the number of edges between the nodes.

Given the root of a binary tree root, return the diameter of the tree.

Example 1:



Input: root = [1,null,2,3,4,5]

Output: 3
Explanation: 3 is the length of the path [1,2,3,5] or [5,3,2,4].

Example 2:

Input: root = [1,2,3]

Output: 2
Constraints:

1 <= number of nodes in the tree <= 100
-100 <= Node.val <= 100
1. Brute Force
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public int DiameterOfBinaryTree(TreeNode root) {
        if (root == null) {
            return 0;
        }

        int leftHeight = MaxHeight(root.left);
        int rightHeight = MaxHeight(root.right);
        int diameter = leftHeight + rightHeight;
        int sub = Math.Max(DiameterOfBinaryTree(root.left), 
                           DiameterOfBinaryTree(root.right));
        return Math.Max(diameter, sub);
    }

    public int MaxHeight(TreeNode root) {
        if (root == null) {
            return 0;
        }
        return 1 + Math.Max(MaxHeight(root.left), MaxHeight(root.right));
    }
}
2. Depth First Search
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    
    public int DiameterOfBinaryTree(TreeNode root) {
        int res = 0;
        DFS(root, ref res);
        return res;
    }

    private int DFS(TreeNode root, ref int res) {
        if (root == null) {
            return 0;
        }
        int left = DFS(root.left, ref res);
        int right = DFS(root.right, ref res);
        res = Math.Max(res, left + right);
        return 1 + Math.Max(left, right);
    }
}
3. Iterative DFS
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public int DiameterOfBinaryTree(TreeNode root) {
        if (root == null) {
            return 0;
        }

        Stack<TreeNode> stack = new Stack<TreeNode>();
        Dictionary<TreeNode, (int, int)> mp = new Dictionary<TreeNode, (int, int)>();
        stack.Push(root);

        while (stack.Count > 0) {
            TreeNode node = stack.Peek();

            if (node.left != null && !mp.ContainsKey(node.left)) {
                stack.Push(node.left);
            } else if (node.right != null && !mp.ContainsKey(node.right)) {
                stack.Push(node.right);
            } else {
                node = stack.Pop();

                int leftHeight = 0, leftDiameter = 0;
                if (node.left != null && mp.ContainsKey(node.left)) {
                    (leftHeight, leftDiameter) = mp[node.left];
                }

                int rightHeight = 0, rightDiameter = 0;
                if (node.right != null && mp.ContainsKey(node.right)) {
                    (rightHeight, rightDiameter) = mp[node.right];
                }

                int height = 1 + Math.Max(leftHeight, rightHeight);
                int diameter = Math.Max(leftHeight + rightHeight, 
                               Math.Max(leftDiameter, rightDiameter));

                mp[node] = (height, diameter);
            }
        }

        return mp[root].Item2;
    }
}
### Balanced Binary Tree | Easy |
Given a binary tree, return true if it is height-balanced and false otherwise.

A height-balanced binary tree is defined as a binary tree in which the left and right subtrees of every node differ in height by no more than 1.

Example 1:



Input: root = [1,2,3,null,null,4]

Output: true
Example 2:



Input: root = [1,2,3,null,null,4,null,5]

Output: false
Example 3:

Input: root = []

Output: true
Constraints:

The number of nodes in the tree is in the range [0, 1000].
-1000 <= Node.val <= 1000
1. Brute Force
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsBalanced(TreeNode root) {
        if (root == null) return true;

        int left = Height(root.left);
        int right = Height(root.right);
        if (Math.Abs(left - right) > 1) return false;
        return IsBalanced(root.left) && IsBalanced(root.right);
    }

    public int Height(TreeNode root) {
        if (root == null) {
            return 0;
        }

        return 1 + Math.Max(Height(root.left), Height(root.right));
    }
}
2. Depth First Search
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    
    public bool IsBalanced(TreeNode root) {
        return Dfs(root)[0] == 1;
    }

    private int[] Dfs(TreeNode root) {
        if (root == null) {
            return new int[]{1, 0};
        }

        int[] left = Dfs(root.left);
        int[] right = Dfs(root.right);

        bool balanced = (left[0] == 1 && right[0] == 1) &&
                        (Math.Abs(left[1] - right[1]) <= 1);
        int height = 1 + Math.Max(left[1], right[1]);

        return new int[]{balanced ? 1 : 0, height};
    }
}
3. Depth First Search (Stack)
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsBalanced(TreeNode root) {
        Stack<TreeNode> stack = new Stack<TreeNode>();
        TreeNode node = root, last = null;
        Dictionary<TreeNode, int> depths = new Dictionary<TreeNode, int>();

        while (stack.Count > 0 || node != null) {
            if (node != null) {
                stack.Push(node);
                node = node.left;
            } else {
                node = stack.Peek();
                if (node.right == null || last == node.right) {
                    stack.Pop();
                    
                    int left = (node.left != null && depths.ContainsKey(node.left)) 
                                ? depths[node.left] : 0;
                    int right = (node.right != null && depths.ContainsKey(node.right)) 
                                ? depths[node.right] : 0;

                    if (Math.Abs(left - right) > 1) return false;

                    depths[node] = 1 + Math.Max(left, right);
                    last = node;
                    node = null;
                } else {
                    node = node.right;
                }
            }
        }
        return true;
    }
}
### Same Binary Tree | Easy |
Given the roots of two binary trees p and q, return true if the trees are equivalent, otherwise return false.

Two binary trees are considered equivalent if they share the exact same structure and the nodes have the same values.

Example 1:



Input: p = [1,2,3], q = [1,2,3]

Output: true
Example 2:



Input: p = [4,7], q = [4,null,7]

Output: false
Example 3:



Input: p = [1,2,3], q = [1,3,2]

Output: false
Constraints:

0 <= The number of nodes in both trees <= 100.
-100 <= Node.val <= 100
1. Depth First Search
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsSameTree(TreeNode p, TreeNode q) {
        if (p == null && q == null) {
            return true;
        }
        if (p != null && q != null && p.val == q.val) {
            return IsSameTree(p.left, q.left) && IsSameTree(p.right, q.right);
        } else {
            return false;
        }
    }
}
2. Iterative DFS
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsSameTree(TreeNode p, TreeNode q) {
        var stack = new Stack<(TreeNode, TreeNode)>();
        stack.Push((p, q));
        
        while (stack.Count > 0) {
            var (node1, node2) = stack.Pop();
            
            if (node1 == null && node2 == null) continue;
            if (node1 == null || node2 == null || node1.val != node2.val) {
                return false;
            }
            stack.Push((node1.right, node2.right));
            stack.Push((node1.left, node2.left));
        }
        
        return true;
    }
}
3. Breadth First Search
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public bool IsSameTree(TreeNode p, TreeNode q) {
        var q1 = new Queue<TreeNode>(new[] { p });
        var q2 = new Queue<TreeNode>(new[] { q });

        while (q1.Count > 0 && q2.Count > 0) {
            for (int i = q1.Count; i > 0; i--) {
                var nodeP = q1.Dequeue();
                var nodeQ = q2.Dequeue();

                if (nodeP == null && nodeQ == null) continue;
                if (nodeP == null || nodeQ == null || nodeP.val != nodeQ.val) {
                    return false;
                }

                q1.Enqueue(nodeP.left);
                q1.Enqueue(nodeP.right);
                q2.Enqueue(nodeQ.left);
                q2.Enqueue(nodeQ.right);
            }
        }

        return true;
    }
}
### Subtree of Another Tree | Easy |
Given the roots of two binary trees root and subRoot, return true if there is a subtree of root with the same structure and node values of subRoot and false otherwise.

A subtree of a binary tree tree is a tree that consists of a node in tree and all of this node's descendants. The tree tree could also be considered as a subtree of itself.

Example 1:



Input: root = [1,2,3,4,5], subRoot = [2,4,5]

Output: true
Example 2:



Input: root = [1,2,3,4,5,null,null,6], subRoot = [2,4,5]

Output: false
Constraints:

0 <= The number of nodes in both trees <= 100.
-100 <= root.val, subRoot.val <= 100
1. Depth First Search (DFS)
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    
    public bool IsSubtree(TreeNode root, TreeNode subRoot) {
        if (subRoot == null) {
            return true;
        }
        if (root == null) {
            return false;
        }

        if (SameTree(root, subRoot)) {
            return true;
        }
        return IsSubtree(root.left, subRoot) || 
               IsSubtree(root.right, subRoot);
    }

    public bool SameTree(TreeNode root, TreeNode subRoot) {
        if (root == null && subRoot == null) {
            return true;
        }
        if (root != null && subRoot != null && root.val == subRoot.val) {
            return SameTree(root.left, subRoot.left) && 
                   SameTree(root.right, subRoot.right);
        }
        return false;
    }
}
2. Serialization And Pattern Matching
/**
 * Definition for a binary tree node.
 * public class TreeNode {
 *     public int val;
 *     public TreeNode left;
 *     public TreeNode right;
 *     public TreeNode(int val=0, TreeNode left=null, TreeNode right=null) {
 *         this.val = val;
 *         this.left = left;
 *         this.right = right;
 *     }
 * }
 */

public class Solution {
    public string Serialize(TreeNode root) {
        if (root == null) {
            return "$#";
        }
        return "$" + root.val + 
                Serialize(root.left) + Serialize(root.right);
    }

    public int[] ZFunction(string s) {
        int[] z = new int[s.Length];
        int l = 0, r = 0, n = s.Length;
        for (int i = 1; i < n; i++) {
            if (i <= r) {
                z[i] = Math.Min(r - i + 1, z[i - l]);
            }
            while (i + z[i] < n && s[z[i]] == s[i + z[i]]) {
                z[i]++;
            }
            if (i + z[i] - 1 > r) {
                l = i;
                r = i + z[i] - 1;
            }
        }
        return z;
    }

    public bool IsSubtree(TreeNode root, TreeNode subRoot) {
        string serialized_root = Serialize(root);
        string serialized_subRoot = Serialize(subRoot);
        string combined = serialized_subRoot + "|" + serialized_root;
        
        int[] z_values = ZFunction(combined);
        int sub_len = serialized_subRoot.Length;
        
        for (int i = sub_len + 1; i < combined.Length; i++) {
            if (z_values[i] == sub_len) {
                return true;
            }
        }
        return false;
    }
}
### Lowest Common Ancestor of a Binary Search Tree | Medium |  
### Binary Tree Level Order Traversal | Medium |  
### Binary Tree Right Side View | Medium |  
### Count Good Nodes In Binary Tree | Medium |  
### Validate Binary Search Tree | Medium |  
### Kth Smallest Element In a Bst | Medium |  
### Construct Binary Tree From Preorder And Inorder Traversal | Medium |  
### Binary Tree Maximum Path Sum | Hard |  
### Serialize And Deserialize Binary Tree | Hard |  
### Kth Largest Element In a Stream | Easy |
Design a class to find the kth largest integer in a stream of values, including duplicates. E.g. the 2nd largest from [1, 2, 3, 3] is 3. The stream is not necessarily sorted.

Implement the following methods:

constructor(int k, int[] nums) Initializes the object given an integer k and the stream of integers nums.
int add(int val) Adds the integer val to the stream and returns the kth largest integer in the stream.
Example 1:

Input:
["KthLargest", [3, [1, 2, 3, 3]], "add", [3], "add", [5], "add", [6], "add", [7], "add", [8]]

Output:
[null, 3, 3, 3, 5, 6]

Explanation:
KthLargest kthLargest = new KthLargest(3, [1, 2, 3, 3]);
kthLargest.add(3);   // return 3
kthLargest.add(5);   // return 3
kthLargest.add(6);   // return 3
kthLargest.add(7);   // return 5
kthLargest.add(8);   // return 6
Constraints:

1 <= k <= 1000
0 <= nums.length <= 1000
-1000 <= nums[i] <= 1000
-1000 <= val <= 1000
There will always be at least k integers in the stream when you search for the kth integer.
1. Sorting
public class KthLargest {
    private List<int> arr;
    private int K;

    public KthLargest(int k, int[] nums) {
        arr = new List<int>(nums);
        K = k;
    }

    public int Add(int val) {
        arr.Add(val);
        arr.Sort();
        return arr[arr.Count - K];
    }
}
2. Min-Heap
public class KthLargest {
    
    private PriorityQueue<int, int> minHeap;
    private int k;

    public KthLargest(int k, int[] nums) {
        this.k = k;
        this.minHeap = new PriorityQueue<int, int>();
        foreach (int num in nums) {
            minHeap.Enqueue(num, num);
            if (minHeap.Count > k) {
                minHeap.Dequeue();
            }
        }
    }

    public int Add(int val) {
        minHeap.Enqueue(val, val);
        if (minHeap.Count > k) {
            minHeap.Dequeue();
        }
        return minHeap.Peek();
    }
}
### Last Stone Weight | Easy |
You are given an array of integers stones where stones[i] represents the weight of the ith stone.

We want to run a simulation on the stones as follows:

At each step we choose the two heaviest stones, with weight x and y and smash them togethers
If x == y, both stones are destroyed
If x < y, the stone of weight x is destroyed, and the stone of weight y has new weight y - x.
Continue the simulation until there is no more than one stone remaining.

Return the weight of the last remaining stone or return 0 if none remain.

Example 1:

Input: stones = [2,3,6,2,4]

Output: 1
Explanation:
We smash 6 and 4 and are left with a 2, so the array becomes [2,3,2,2].
We smash 3 and 2 and are left with a 1, so the array becomes [1,2,2].
We smash 2 and 2, so the array becomes [1].

Example 2:

Input: stones = [1,2]

Output: 1
Constraints:

1 <= stones.length <= 20
1 <= stones[i] <= 100
1. Sorting
public class Solution {
    public int LastStoneWeight(int[] stones) {
        List<int> stoneList = new List<int>(stones);
        while (stoneList.Count > 1) {
            stoneList.Sort();
            int cur = stoneList[stoneList.Count - 1] - stoneList[stoneList.Count - 2];
            stoneList.RemoveAt(stoneList.Count - 1); 
            stoneList.RemoveAt(stoneList.Count - 1); 
            if (cur != 0) {
                stoneList.Add(cur); 
            }
        }

        return stoneList.Count == 0 ? 0 : stoneList[0];
    }
}
2. Binary Search
public class Solution {
    public int LastStoneWeight(int[] stones) {
        Array.Sort(stones);
        int n = stones.Length;

        while (n > 1) {
            int cur = stones[n - 1] - stones[n - 2];
            n -= 2;
            if (cur > 0) {
                int l = 0, r = n;
                while (l < r) {
                    int mid = (l + r) / 2;
                    if (stones[mid] < cur) {
                        l = mid + 1;
                    } else {
                        r = mid;
                    }
                }
                int pos = l;
                Array.Resize(ref stones, n + 1);
                for (int i = n; i > pos; i--) {
                    stones[i] = stones[i - 1];
                }
                stones[pos] = cur;
                n++;
            }
        }
        return n > 0 ? stones[0] : 0;
    }
}
3. Heap
public class Solution {
    public int LastStoneWeight(int[] stones) {
        PriorityQueue<int, int> minHeap = new PriorityQueue<int, int>();
        foreach (int s in stones) {
            minHeap.Enqueue(-s, -s);
        }

        while (minHeap.Count > 1) {
            int first = minHeap.Dequeue();
            int second = minHeap.Dequeue();
            if (second > first) {
                minHeap.Enqueue(first - second, first - second);
            }
        }

        minHeap.Enqueue(0, 0);
        return Math.Abs(minHeap.Peek());
    }
}
4. Bucket Sort
public class Solution {
    public int LastStoneWeight(int[] stones) {
        int maxStone = 0;
        foreach (int stone in stones) {
            maxStone = Math.Max(maxStone, stone);
        }

        int[] bucket = new int[maxStone + 1];
        foreach (int stone in stones) {
            bucket[stone]++;
        }

        int first = maxStone, second = maxStone;
        while (first > 0) {
            if (bucket[first] % 2 == 0) {
                first--;
                continue;
            }

            int j = Math.Min(first - 1, second);
            while (j > 0 && bucket[j] == 0) {
                j--;
            }

            if (j == 0) {
                return first;
            }

            second = j;
            bucket[first]--;
            bucket[second]--;
            bucket[first - second]++;
            first = Math.Max(first - second, second);
        }

        return first;
    }
}
### K Closest Points to Origin | Medium |  
### Kth Largest Element In An Array | Medium |  
### Task Scheduler | Medium |  
### Design Twitter | Medium |  
### Find Median From Data Stream | Hard |  
### Subsets | Medium |  
### Combination Sum | Medium |  
### Combination Sum II | Medium |  
### Permutations | Medium |  
### Subsets II | Medium |  
### Word Search | Medium |  
### Palindrome Partitioning | Medium |  
### Letter Combinations of a Phone Number | Medium |  
### N Queens | Hard |  
### Implement Trie Prefix Tree | Medium |  
### Design Add And Search Words Data Structure | Medium |  
### Word Search II | Hard |  
### Number of Islands | Medium |  
### Max Area of Island | Medium |  
### Clone Graph | Medium |  
### Walls And Gates | Medium |  
### Rotting Oranges | Medium |  
### Pacific Atlantic Water Flow | Medium |  
### Surrounded Regions | Medium |  
### Course Schedule | Medium |  
### Course Schedule II | Medium |  
### Graph Valid Tree | Medium |  
### Number of Connected Components In An Undirected Graph | Medium |  
### Redundant Connection | Medium |  
### Word Ladder | Hard |  
### Network Delay Time | Medium |  
### Reconstruct Itinerary | Hard |  
### Min Cost to Connect All Points | Medium |  
### Swim In Rising Water | Hard |  
### Alien Dictionary | Hard |  
### Cheapest Flights Within K Stops | Medium |  
### Climbing Stairs | Easy |
You are given an integer n representing the number of steps to reach the top of a staircase. You can climb with either 1 or 2 steps at a time.

Return the number of distinct ways to climb to the top of the staircase.

Example 1:

Input: n = 2

Output: 2
Explanation:

1 + 1 = 2
2 = 2
Example 2:

Input: n = 3

Output: 3
Explanation:

1 + 1 + 1 = 3
1 + 2 = 3
2 + 1 = 3
Constraints:

1 <= n <= 30
1. Recursion
public class Solution {
    public int ClimbStairs(int n) {     
        return Dfs(n, 0);
    }

    public int Dfs(int n, int i) {
        if (i >= n) return i == n ? 1 : 0;
        return Dfs(n, i + 1) + Dfs(n, i + 2);
    }
}

2. Dynamic Programming (Top-Down)
public class Solution {
    int[] cache;
    public int ClimbStairs(int n) { 
        cache = new int[n];
        for (int i = 0; i < n; i++) {
            cache[i] = -1;
        }    
        return Dfs(n, 0);
    }

    public int Dfs(int n, int i) {
        if (i >= n) return i == n ? 1 : 0;
        if (cache[i] != -1) return cache[i];
        return cache[i] = Dfs(n, i + 1) + Dfs(n, i + 2);
    }
}
3. Dynamic Programming (Bottom-Up)
public class Solution {
    public int ClimbStairs(int n) {
        if (n <= 2) {
            return n;
        }
        int[] dp = new int[n + 1];
        dp[1] = 1;
        dp[2] = 2;
        for (int i = 3; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }
        return dp[n];
    }
}
4. Dynamic Programming (Space Optimized)
public class Solution {
    public int ClimbStairs(int n) {
        int one = 1, two = 1;
        
        for (int i = 0; i < n - 1; i++) {
            int temp = one;
            one = one + two;
            two = temp;
        }
        
        return one;
    }
}
5. Matrix Exponentiation
public class Solution {
    public int ClimbStairs(int n) {
        if (n == 1) return 1;

        int[,] M = new int[,] {{1, 1}, {1, 0}};
        int[,] result = MatrixPow(M, n);

        return result[0, 0];
    }

    private int[,] MatrixMult(int[,] A, int[,] B) {
        return new int[,] {
            {A[0, 0] * B[0, 0] + A[0, 1] * B[1, 0],
             A[0, 0] * B[0, 1] + A[0, 1] * B[1, 1]},
            {A[1, 0] * B[0, 0] + A[1, 1] * B[1, 0],
             A[1, 0] * B[0, 1] + A[1, 1] * B[1, 1]}
        };
    }

    private int[,] MatrixPow(int[,] M, int p) {
        int[,] result = new int[,] {{1, 0}, {0, 1}};  
        int[,] baseM = M;

        while (p > 0) {
            if (p % 2 == 1) {
                result = MatrixMult(result, baseM);
            }
            baseM = MatrixMult(baseM, baseM);
            p /= 2;
        }

        return result;
    }
}
6. Math
public class Solution {
    public int ClimbStairs(int n) {     
        double sqrt5 = Math.Sqrt(5);
        double phi = (1 + sqrt5) / 2;
        double psi = (1 - sqrt5) / 2;
        n++;
        return (int) Math.Round((Math.Pow(phi, n) -
                     Math.Pow(psi, n)) / sqrt5);
    }
} 
### Min Cost Climbing Stairs | Easy |
You are given an array of integers cost where cost[i] is the cost of taking a step from the ith floor of a staircase. After paying the cost, you can step to either the (i + 1)th floor or the (i + 2)th floor.

You may choose to start at the index 0 or the index 1 floor.

Return the minimum cost to reach the top of the staircase, i.e. just past the last index in cost.

Example 1:

Input: cost = [1,2,3]

Output: 2
Explanation: We can start at index = 1 and pay the cost of cost[1] = 2 and take two steps to reach the top. The total cost is 2.

Example 2:

Input: cost = [1,2,1,2,1,1,1]

Output: 4
Explanation: Start at index = 0.

Pay the cost of cost[0] = 1 and take two steps to reach index = 2.
Pay the cost of cost[2] = 1 and take two steps to reach index = 4.
Pay the cost of cost[4] = 1 and take two steps to reach index = 6.
Pay the cost of cost[6] = 1 and take one step to reach the top.
The total cost is 4.
Constraints:

2 <= cost.length <= 100
0 <= cost[i] <= 100
1. Recursion
public class Solution {
    public int MinCostClimbingStairs(int[] cost) {
        return Math.Min(Dfs(cost, 0), Dfs(cost, 1));
    }
    
    private int Dfs(int[] cost, int i) {
        if (i >= cost.Length) {
            return 0;
        }
        return cost[i] + Math.Min(Dfs(cost, i + 1),
                                  Dfs(cost, i + 2));
    }
}
2. Dynamic Programming (Top-Down)
public class Solution {
    int[] memo;
    
    public int MinCostClimbingStairs(int[] cost) {
        memo = new int[cost.Length];
        Array.Fill(memo, -1);
        return Math.Min(Dfs(cost, 0), Dfs(cost, 1));
    }
    
    private int Dfs(int[] cost, int i) {
        if (i >= cost.Length) {
            return 0;
        }
        if (memo[i] != -1) {
            return memo[i];
        }
        memo[i] = cost[i] + Math.Min(Dfs(cost, i + 1),
                                     Dfs(cost, i + 2));
        return memo[i];
    }
}
3. Dynamic Programming (Bottom-Up)
public class Solution {
    public int MinCostClimbingStairs(int[] cost) {
        int n = cost.Length;
        int[] dp = new int[n + 1];
        
        for (int i = 2; i <= n; i++) {
            dp[i] = Math.Min(dp[i - 1] + cost[i - 1],
                             dp[i - 2] + cost[i - 2]);
        }
        
        return dp[n];
    }
}
4. Dynamic Programming (Space Optimized)
public class Solution {
    public int MinCostClimbingStairs(int[] cost) {
        for (int i = cost.Length - 3; i >= 0; i--) {
            cost[i] += Math.Min(cost[i + 1], cost[i + 2]);
        }
        return Math.Min(cost[0], cost[1]);
    }
}
### House Robber | Medium |  
### House Robber II | Medium |  
### Longest Palindromic Substring | Medium |  
### Palindromic Substrings | Medium |  
### Decode Ways | Medium |  
### Coin Change | Medium |  
### Maximum Product Subarray | Medium |  
### Word Break | Medium |  
### Longest Increasing Subsequence | Medium |  
### Partition Equal Subset Sum | Medium |  
### Unique Paths | Medium |  
### Longest Common Subsequence | Medium |  
### Best Time to Buy And Sell Stock With Cooldown | Medium |  
### Coin Change II | Medium |  
### Target Sum | Medium |  
### Interleaving String | Medium |  
### Longest Increasing Path In a Matrix | Hard |  
### Distinct Subsequences | Hard |  
### Edit Distance | Medium |  
### Burst Balloons | Hard |  
### Regular Expression Matching | Hard |  
### Maximum Subarray | Medium |  
### Jump Game | Medium |  
### Jump Game II | Medium |  
### Gas Station | Medium |  
### Hand of Straights | Medium |  
### Merge Triplets to Form Target Triplet | Medium |  
### Partition Labels | Medium |  
### Valid Parenthesis String | Medium |  
### Insert Interval | Medium |  
### Merge Intervals | Medium |  
### Non Overlapping Intervals | Medium |  
### Meeting Rooms | Easy |
Given an array of meeting time interval objects consisting of start and end times [[start_1,end_1],[start_2,end_2],...] (start_i < end_i), determine if a person could add all meetings to their schedule without any conflicts.

Example 1:

Input: intervals = [(0,30),(5,10),(15,20)]

Output: false
Explanation:

(0,30) and (5,10) will conflict
(0,30) and (15,20) will conflict
Example 2:

Input: intervals = [(5,8),(9,15)]

Output: true
Note:

(0,8),(8,10) is not considered a conflict at 8
Constraints:

0 <= intervals.length <= 500
0 <= intervals[i].start < intervals[i].end <= 1,000,000
1. Brute Force
/**
 * Definition of Interval:
 * public class Interval {
 *     public int start, end;
 *     public Interval(int start, int end) {
 *         this.start = start;
 *         this.end = end;
 *     }
 * }
 */

public class Solution {
    public bool CanAttendMeetings(List<Interval> intervals) {
        int n = intervals.Count;
        for (int i = 0; i < n; i++) {
            Interval A = intervals[i];
            for (int j = i + 1; j < n; j++) {
                Interval B = intervals[j];
                if (Math.Min(A.end, B.end) > Math.Max(A.start, B.start)) {
                    return false;
                }
            }
        }
        return true;
    }
}
2. Sorting
/**
 * Definition of Interval:
 * public class Interval {
 *     public int start, end;
 *     public Interval(int start, int end) {
 *         this.start = start;
 *         this.end = end;
 *     }
 * }
 */

public class Solution {
    public bool CanAttendMeetings(List<Interval> intervals) {
        intervals.Sort((i1, i2) => i1.start.CompareTo(i2.start));

        for (int i = 1; i < intervals.Count; i++) {
            Interval i1 = intervals[i - 1];
            Interval i2 = intervals[i];

            if (i1.end > i2.start) {
                return false;
            }
        }

        return true;
    }
}
### Meeting Rooms II | Medium |  
### Minimum Interval to Include Each Query | Hard |  
### Rotate Image | Medium |  
### Spiral Matrix | Medium |  
### Set Matrix Zeroes | Medium |  
### Non-Cyclical Number | Easy | 
A non-cyclical number is an integer defined by the following algorithm:

Given a positive integer, replace it with the sum of the squares of its digits.
Repeat the above step until the number equals 1, or it loops infinitely in a cycle which does not include 1.
If it stops at 1, then the number is a non-cyclical number.
Given a positive integer n, return true if it is a non-cyclical number, otherwise return false.

Example 1:

Input: n = 100

Output: true
Explanation: 1^2 + 0^2 + 0^2 = 1

Example 2:

Input: n = 101

Output: false
Explanation:
1^2 + 0^2 + 1^2 = 2
2^2 = 4
4^2 = 16
1^2 + 6^2 = 37
3^2 + 7^2 = 58
5^2 + 8^2 = 89
8^2 + 9^2 = 145
1^2 + 4^2 + 5^2 = 42
4^2 + 2^2 = 20
2^2 + 0^2 = 4 (This number has already been seen)

Constraints:

1 <= n <= 1000
1. Hash Set
public class Solution {
    public bool IsHappy(int n) {
        HashSet<int> visit = new HashSet<int>();

        while (!visit.Contains(n)) {
            visit.Add(n);
            n = SumOfSquares(n);
            if (n == 1) {
                return true;
            }
        }
        return false;
    }

    private int SumOfSquares(int n) {
        int output = 0;

        while (n > 0) {
            int digit = n % 10;
            digit = digit * digit;
            output += digit;
            n /= 10;
        }
        return output;
    }
}
2. Fast And Slow Pointers - I
public class Solution {
    public bool IsHappy(int n) {
        int slow = n, fast = sumOfSquares(n);

        while (slow != fast) {
            fast = sumOfSquares(fast);
            fast = sumOfSquares(fast);
            slow = sumOfSquares(slow);
        }

        return fast == 1;
    }

    private int sumOfSquares(int n) {
        int output = 0;
        while (n != 0) {
            output += (n % 10) * (n % 10);
            n /= 10;
        }
        return output;
    }
}
3. Fast And Slow Pointers - II
public class Solution {
    public bool IsHappy(int n) {
        int slow = n, fast = sumOfSquares(n);
        int power = 1, lam = 1;

        while (slow != fast) {
            if (power == lam) {
                slow = fast;
                power *= 2;
                lam = 0;
            }
            lam++;
            fast = sumOfSquares(fast);
        }

        return fast == 1;
    }

    private int sumOfSquares(int n) {
        int output = 0;
        while (n != 0) {
            output += (n % 10) * (n % 10);
            n /= 10;
        }
        return output;
    }
}
### Plus One | Easy |
You are given an integer array digits, where each digits[i] is the ith digit of a large integer. It is ordered from most significant to least significant digit, and it will not contain any leading zero.

Return the digits of the given integer after incrementing it by one.

Example 1:

Input: digits = [1,2,3,4]

Output: [1,2,3,5]
Explanation 1234 + 1 = 1235.

Example 2:

Input: digits = [9,9,9]

Output: [1,0,0,0]
Constraints:

1 <= digits.length <= 100
0 <= digits[i] <= 9
1. Recursion
public class Solution {
    public int[] PlusOne(int[] digits) {
        if (digits.Length == 0)
            return new int[] { 1 };

        if (digits[digits.Length - 1] < 9) {
            digits[digits.Length - 1] += 1;
            return digits;
        } else {
            int[] newDigits = new int[digits.Length - 1];
            Array.Copy(digits, 0, newDigits, 0, digits.Length - 1);
            int[] result = PlusOne(newDigits);
            Array.Resize(ref result, result.Length + 1);
            result[result.Length - 1] = 0;
            return result;
        }
    }
}
2. Iteration
public class Solution {
    public int[] PlusOne(int[] digits) {
        int one = 1;
        int i = 0;
        bool carry = true;

        for (int j = digits.Length - 1; j >= 0; j--) {
            if (carry) {
                if (digits[j] == 9) {
                    digits[j] = 0;
                } else {
                    digits[j]++;
                    carry = false;
                }
            }
        }
        if (carry) {
            int[] result = new int[digits.Length + 1];
            result[0] = 1;
            for (int j = 0; j < digits.Length; j++) {
                result[j + 1] = digits[j];
            }
            return result;
        }
        return digits;
    }
}
3. Iteration (Optimal)
public class Solution {
    public int[] PlusOne(int[] digits) {
        int n = digits.Length;
        for (int i = n - 1; i >= 0; i--) {
            if (digits[i] < 9) {
                digits[i]++;
                return digits;
            }
            digits[i] = 0;
        }
        int[] result = new int[n + 1];
        result[0] = 1;
        return result;
    }
}
### Pow(x, n) | Medium |  
### Multiply Strings | Medium |  
### Detect Squares | Medium |  
### Single Number | Easy |
You are given a non-empty array of integers nums. Every integer appears twice except for one.

Return the integer that appears only once.

You must implement a solution with 
O
(
n
)
O(n) runtime complexity and use only 
O
(
1
)
O(1) extra space.

Example 1:

Input: nums = [3,2,3]

Output: 2
Example 2:

Input: nums = [7,6,6,7,8]

Output: 8
Constraints:

1 <= nums.length <= 10000
-10000 <= nums[i] <= 10000
1. Brute Force
public class Solution {
    public int SingleNumber(int[] nums) {
        for (int i = 0; i < nums.Length; i++) {
            bool flag = true;
            for (int j = 0; j < nums.Length; j++) {
                if (i != j && nums[i] == nums[j]) {
                    flag = false;
                    break;
                }
            }
            if (flag) {
                return nums[i];
            }
        }
        return -1;
    }
}
2. Hash Set
public class Solution {
    public int SingleNumber(int[] nums) {
        var seen = new HashSet<int>();
        foreach (int num in nums) {
            if (seen.Contains(num)) {
                seen.Remove(num);
            } else {
                seen.Add(num);
            }
        }
        foreach (int num in seen) {
            return num; 
        }
        return -1; 
    }
}
3. Sorting
public class Solution {
    public int SingleNumber(int[] nums) {
        Array.Sort(nums);
        int i = 0;
        while (i < nums.Length - 1) {
            if (nums[i] == nums[i + 1]) {
                i += 2;
            } else {
                return nums[i];
            }
        }
        return nums[i];
    }
}
4. Bit Manipulation
public class Solution {
    public int SingleNumber(int[] nums) {
        int res = 0;
        foreach (int num in nums) {
            res ^= num;
        }
        return res;
    }
} 
### Number of 1 Bits | Easy |  
### Counting Bits | Easy |
Given an integer n, count the number of 1's in the binary representation of every number in the range [0, n].

Return an array output where output[i] is the number of 1's in the binary representation of i.

Example 1:

Input: n = 4

Output: [0,1,1,2,1]
Explanation:
0 --> 0
1 --> 1
2 --> 10
3 --> 11
4 --> 100

Constraints:

0 <= n <= 1000
1. Bit Manipulation - I
public class Solution {
    public int[] CountBits(int n) {
        int[] res = new int[n + 1];
        for (int num = 1; num <= n; num++) {
            for (int i = 0; i < 32; i++) {
                if ((num & (1 << i)) != 0) {
                    res[num]++;
                }
            }
        }       
        return res;
    }
}
2. Bit Manipulation - II
public class Solution {
    public int[] CountBits(int n) {
        int[] res = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            int num = i;
            while (num != 0) {
                res[i]++;
                num &= (num - 1);
            }
        }
        return res;
    }
}
3. In-Built Function
public class Solution {
    public int[] CountBits(int n) {
        int[] res = new int[n + 1];
        for (int i = 0; i <= n; i++) {
            res[i] = Convert.ToString(i, 2).Count(c => c == '1');
        }
        return res;
    }
}
4. Bit Manipulation (DP)
public class Solution {
    public int[] CountBits(int n) {
        int[] dp = new int[n + 1];
        int offset = 1;

        for (int i = 1; i <= n; i++) {
            if (offset * 2 == i) {
                offset = i;
            }
            dp[i] = 1 + dp[i - offset];
        }
        return dp;
    }
}
5. Bit Manipulation (Optimal)
public class Solution {
    public int[] CountBits(int n) {
        int[] dp = new int[n + 1];
        for (int i = 1; i <= n; i++) {
            dp[i] = dp[i >> 1] + (i & 1);
        }
        return dp;
    }
}
### Reverse Bits | Easy |
Given a 32-bit unsigned integer n, reverse the bits of the binary representation of n and return the result.

Example 1:

Input: n = 00000000000000000000000000010101

Output:    2818572288 (10101000000000000000000000000000)
Explanation: Reversing 00000000000000000000000000010101, which represents the unsigned integer 21, gives us 10101000000000000000000000000000 which represents the unsigned integer 2818572288.
1. Brute Force
public class Solution {
    public uint ReverseBits(uint n) {
        string binary = "";
        for (int i = 0; i < 32; i++) {
            if ((n & (1 << i)) != 0) {
                binary += "1";
            } else {
                binary += "0";
            }
        }
        
        uint res = 0;
        for (int i = 0; i < 32; i++) {
            if (binary[31 - i] == '1') { 
                res |= (1u << i);
            }
        }
        
        return res;
    }
}
2. Bit Manipulation
public class Solution {
    public uint ReverseBits(uint n) {
        uint res = 0;
        for (int i = 0; i < 32; i++) {
            uint bit = (n >> i) & 1;
            res += (bit << (31 - i));
        }
        return res;
    }
}
3. Bit Manipulation (Optimal)
public class Solution {
    public uint ReverseBits(uint n) {
        uint ret = n;
        ret = (ret >> 16) | (ret << 16);
        ret = ((ret & 0xff00ff00) >> 8) | ((ret & 0x00ff00ff) << 8);
        ret = ((ret & 0xf0f0f0f0) >> 4) | ((ret & 0x0f0f0f0f) << 4);
        ret = ((ret & 0xcccccccc) >> 2) | ((ret & 0x33333333) << 2);
        ret = ((ret & 0xaaaaaaaa) >> 1) | ((ret & 0x55555555) << 1);
        return ret;
    }
}
### Missing Number | Easy |
Given an array nums containing n integers in the range [0, n] without any duplicates, return the single number in the range that is missing from nums.

Follow-up: Could you implement a solution using only O(1) extra space complexity and O(n) runtime complexity?

Example 1:

Input: nums = [1,2,3]

Output: 0
Explanation: Since there are 3 numbers, the range is [0,3]. The missing number is 0 since it does not appear in nums.

Example 2:

Input: nums = [0,2]

Output: 1
Constraints:

1 <= nums.length <= 1000
1. Sorting
public class Solution {
    public int MissingNumber(int[] nums) {
        int n = nums.Length;
        Array.Sort(nums);
        for (int i = 0; i < n; i++) {
            if (nums[i] != i) {
                return i;
            }
        }
        return n;
    }
}
2. Hash Set
public class Solution {
    public int MissingNumber(int[] nums) {
        HashSet<int> numSet = new HashSet<int>(nums);
        int n = nums.Length;
        for (int i = 0; i <= n; i++) {
            if (!numSet.Contains(i)) {
                return i;
            }
        }
        return -1;
    }
}
3. Bitwise XOR
public class Solution {
    public int MissingNumber(int[] nums) {
        int n = nums.Length;
        int xorr = n;  
        for (int i = 0; i < n; i++) {
            xorr ^= i ^ nums[i];
        }
        return xorr;
    }
}
4. Math
public class Solution {
    public int MissingNumber(int[] nums) {
        int res = nums.Length;

        for (int i = 0; i < nums.Length; i++) {
            res += i - nums[i];
        }
        return res;
    }
}  
### Sum of Two Integers | Medium |  
### Reverse Integer | Medium |
