create coding exercises in React
***
Of course! Here is a set of React coding exercises, broken down by difficulty level. Each exercise focuses on specific core concepts.

### How to Use These Exercises

*   **Setup:** You can use an online code editor like [CodeSandbox](https://codesandbox.io/s/react-new) or [StackBlitz](https://stackblitz.com/fork/react) for a zero-config start. Alternatively, set up a local project using Vite (`npm create vite@latest`) for a fast, modern development environment.
*   **Process:** Try to solve each exercise on your own first. If you get stuck, look at the "Concepts to Use" for a hint. The "Bonus Challenge" is there to push you further.
*   **Focus on Why:** Don't just copy-paste code. Understand *why* a particular hook (`useState`, `useEffect`) or pattern is used.

---

### Level 1: Beginner Exercises (The Fundamentals)

These exercises cover the absolute basics: components, props, state, and event handling.

#### Exercise 1: Greeting Card

**Goal:** Understand components and props.

*   **Concepts to Use:** Functional Components, JSX, Props.
*   **Task:**
    1.  Create a component named `Greeting`.
    2.  This component should accept a `name` prop.
    3.  It should render a `<h1>` tag with the text "Hello, [name]!".
    4.  In your main `App` component, use the `Greeting` component and pass it your name.

*   **Example Usage in `App.js`:**
    ```jsx
    function App() {
      return <Greeting name="Alice" />;
    }
    ```

*   **Bonus Challenge:** Create another component called `UserDetails` that takes an object prop like `{ name: 'Bob', age: 30 }` and displays the details in a paragraph.

---

#### Exercise 2: Simple Counter

**Goal:** Understand state and event handling.

*   **Concepts to Use:** `useState` hook, Event Handling (`onClick`).
*   **Task:**
    1.  Create a component named `Counter`.
    2.  It should display a number (the count) and a button.
    3.  The number should start at 0.
    4.  When the user clicks the button, the count should increase by 1.

*   **Bonus Challenge:** Add two more buttons: one to decrease the count (but not below 0) and another to reset it to 0.

---

#### Exercise 3: Toggling Visibility

**Goal:** Understand conditional rendering.

*   **Concepts to Use:** `useState`, Conditional Rendering (Ternary operator or `&&`).
*   **Task:**
    1.  Create a component named `ToggleVisibility`.
    2.  It should have a button that says "Show/Hide Text".
    3.  Below the button, there is a paragraph of text.
    4.  When the component first renders, the text should be hidden.
    5.  When the button is clicked, the text should appear. If clicked again, it should disappear.

*   **Bonus Challenge:** Instead of a single paragraph, make it toggle an "Accordion" item with a title and content.

---

#### Exercise 4: To-Do List

**Goal:** Understand rendering lists from an array.

*   **Concepts to Use:** `useState` with an array, `.map()` method, `key` prop.
*   **Task:**
    1.  Create a component named `TodoList`.
    2.  In your component's state, store an array of to-do items (e.g., `['Learn React', 'Build a project', 'Go for a walk']`).
    3.  Render this array as an unordered list (`<ul>`), where each to-do item is a list item (`<li>`).
    4.  Remember to give each list item a unique `key`.

*   **Bonus Challenge:** Add an input field and a button to allow users to add new items to the to-do list.

---

### Level 2: Intermediate Exercises (Building Interactive Apps)

These exercises introduce forms, side effects (data fetching), and state management patterns.

#### Exercise 5: Controlled Form

**Goal:** Understand how to handle user input with controlled components.

*   **Concepts to Use:** `useState` for form fields, Handling `onChange` events.
*   **Task:**
    1.  Create a `LoginForm` component.
    2.  It should contain two input fields: one for `email` and one for `password`.
    3.  The state of these inputs should be "controlled" by your React component's state.
    4.  Add a "Submit" button.
    5.  When the form is submitted, `console.log` an object containing the current email and password. Prevent the default form submission behavior.

*   **Bonus Challenge:** Add simple validation. If the password is less than 8 characters long when the user tries to submit, display an error message below the input field.

---

#### Exercise 6: Fetching Data from an API

**Goal:** Understand how to perform side effects, like fetching data.

*   **Concepts to Use:** `useEffect` hook, `useState` for data and loading states, `fetch` API.
*   **Task:**
    1.  Use a free public API, like the [JSONPlaceholder Users API](https://jsonplaceholder.typicode.com/users).
    2.  Create a `UserList` component.
    3.  When the component mounts, use `useEffect` to fetch the list of users from the API.
    4.  While the data is being fetched, display a "Loading..." message.
    5.  Once the data is fetched, display the list of users' names in an unordered list.

*   **Bonus Challenge:** Add an error state. If the API call fails (you can test this by using a broken URL), display a "Failed to fetch users." message.

---

#### Exercise 7: Theme Switcher with Context

**Goal:** Understand global state management with the Context API.

*   **Concepts to Use:** `createContext`, `useContext`, Provider components.
*   **Task:**
    1.  Create a `ThemeContext` that will provide a theme value (`'light'` or `'dark'`) and a function to toggle it.
    2.  Wrap your main `App` component in a `ThemeProvider`.
    3.  Create a `ThemeToggleButton` component that uses `useContext` to access the toggle function and change the theme.
    4.  Create a `HomePage` component that uses `useContext` to access the current theme value. It should change its background color and text color based on the theme.

*   **Bonus Challenge:** Use `localStorage` to save the user's theme preference so that it persists even after they refresh the page.

---

### Level 3: Advanced Exercises (Architecture and Optimization)

These exercises focus on more complex state, performance, and application structure.

#### Exercise 8: Search Filter for a List

**Goal:** Understand how to work with derived state and optimize performance.

*   **Concepts to Use:** `useState`, `useMemo`.
*   **Task:**
    1.  Start with the `UserList` component from Exercise 6.
    2.  Add a search input field above the list of users.
    3.  As the user types into the search field, the list of users should filter in real-time to only show users whose names include the search text (case-insensitive).
    4.  The filtering logic should *not* cause the component to re-fetch the data.

*   **Bonus Challenge:** Wrap the filtering logic in a `useMemo` hook. This ensures that the list is only re-filtered when the original user list or the search term changes, not on other re-renders. This is a key performance optimization.

---

#### Exercise 9: To-Do List with Reducer

**Goal:** Understand complex state logic with `useReducer`.

*   **Concepts to Use:** `useReducer` hook.
*   **Task:**
    1.  Refactor the `TodoList` from Exercise 4 (with the "add" functionality).
    2.  Instead of `useState`, manage the list's state using `useReducer`.
    3.  Your reducer function should handle actions like `ADD_TODO`, `DELETE_TODO`, and `TOGGLE_TODO_COMPLETED`.
    4.  Implement buttons for deleting a to-do and for marking a to-do as completed (e.g., by adding a line-through style).

*   **Bonus Challenge:** Add an "edit" functionality. When an "Edit" button is clicked on a to-do, it should become an input field, allowing the user to change its text.

---

#### Exercise 10: Simple Routing

**Goal:** Understand how to create a multi-page application.

*   **Concepts to Use:** A routing library like [React Router](https://reactrouter.com/).
    *   You will need to install it: `npm install react-router-dom`
*   **Task:**
    1.  Create a small application with three "pages": a Home page, an About page, and a Users page.
    2.  Set up routes for `/`, `/about`, and `/users`.
    3.  Create a navigation bar with links that allow the user to switch between these pages without a full page reload.
    4.  The `/users` page should render the `UserList` component you built in Exercise 6.

*   **Bonus Challenge:** Create a dynamic route `/users/:id`. When a user clicks on a name in the `UserList`, it should navigate to their specific detail page, fetch only that user's data from `https://jsonplaceholder.typicode.com/users/:id`, and display all their details (name, email, phone, etc.).
***
create coding exercises in React with solutions
***
Of course! Here is a set of React coding exercises with solutions, structured by difficulty. Each solution includes the code and an explanation of the core concepts.

### How to Use These Exercises

You can use an online code editor like [CodeSandbox](https://codesandbox.io/s/react-new) or [StackBlitz](https://stackblitz.com/fork/react) to work on these without any local setup. Just paste the code into the `App.js` file.

---

### Level 1: Beginner Exercises

#### Exercise 1: Simple Counter

**Goal:** Understand `useState` for managing state and `onClick` for handling events.

*   **Task:** Create a component with a number display and two buttons. One button increments the count, and the other decrements it.

***

**Solution: `Counter.js`**

```jsx
import React, { useState } from 'react';

function Counter() {
  // 1. Initialize state with useState
  //    'count' is the state variable (its current value is 0)
  //    'setCount' is the function to update it
  const [count, setCount] = useState(0);

  // 2. Create functions to handle clicks
  const handleIncrement = () => {
    // We use a function inside setCount to get the most recent state
    setCount(prevCount => prevCount + 1);
  };

  const handleDecrement = () => {
    setCount(prevCount => prevCount - 1);
  };

  return (
    <div>
      <h1>Counter</h1>
      {/* 3. Display the current state */}
      <p>Current Count: {count}</p>
      {/* 4. Attach event handlers to buttons */}
      <button onClick={handleIncrement}>Increment</button>
      <button onClick={handleDecrement}>Decrement</button>
    </div>
  );
}

export default Counter;
```

**Explanation:**
1.  **`useState(0)`:** This hook declares a state variable named `count`. Its initial value is `0`. It returns an array with two elements: the current state value (`count`) and a function to update it (`setCount`).
2.  **Event Handlers:** The `handleIncrement` and `handleDecrement` functions call `setCount` to change the value of `count`. Using a function `(prevCount => ...)` is a safe way to update state that depends on its previous value.
3.  **Rendering:** The current value of `count` is displayed inside the `<p>` tag using curly braces `{}`.
4.  **`onClick`:** This attribute attaches our functions to the button's click event. When a button is clicked, the corresponding function runs, updates the state, and React re-renders the component to show the new count.

---

#### Exercise 2: Toggling Visibility

**Goal:** Understand conditional rendering to show or hide elements.

*   **Task:** Create a component with a button and a paragraph of text. Clicking the button should toggle the visibility of the text.

***

**Solution: `ToggleVisibility.js`**

```jsx
import React, { useState } from 'react';

function ToggleVisibility() {
  // 1. State to track visibility, initialized to true
  const [isVisible, setIsVisible] = useState(true);

  const handleToggle = () => {
    // 2. Update state to the opposite of its current value
    setIsVisible(prevIsVisible => !prevIsVisible);
  };

  return (
    <div>
      <h1>Toggle Visibility</h1>
      <button onClick={handleToggle}>
        {isVisible ? 'Hide' : 'Show'} Text
      </button>

      {/* 3. Conditional rendering using the && operator */}
      {isVisible && <p>This is the text you can toggle!</p>}
    </div>
  );
}

export default ToggleVisibility;
```

**Explanation:**
1.  **`useState(true)`:** We use a boolean state `isVisible` to control whether the text is shown. It starts as `true`.
2.  **`setIsVisible(!prevIsVisible)`:** The `handleToggle` function flips the boolean value. If `isVisible` is `true`, it becomes `false`, and vice-versa.
3.  **Conditional Rendering:** The line `{isVisible && <p>...</p>}` is a common React pattern. In JavaScript, `true && expression` always evaluates to `expression`, and `false && expression` always evaluates to `false`. React doesn't render `false`, so the paragraph only appears on the screen when `isVisible` is `true`. We also use a ternary operator on the button's text to make it dynamic.

---

### Level 2: Intermediate Exercises

#### Exercise 3: Controlled Form

**Goal:** Understand how to manage form inputs using state (controlled components).

*   **Task:** Create a login form with an email input, a password input, and a submit button. When submitted, log the form data to the console.

***

**Solution: `LoginForm.js`**

```jsx
import React, { useState } from 'react';

function LoginForm() {
  // 1. Create state for each form input
  const [email, setEmail] = useState('');
  const [password, setPassword] = useState('');

  const handleSubmit = (event) => {
    // 2. Prevent the default form submission behavior (page reload)
    event.preventDefault();

    // 3. Log the current state values
    console.log('Form Submitted:', { email, password });
    alert(`Logged in with Email: ${email}`);

    // Optional: Clear the form after submission
    setEmail('');
    setPassword('');
  };

  return (
    <form onSubmit={handleSubmit}>
      <h1>Login Form</h1>
      <div>
        <label>Email: </label>
        <input
          type="email"
          // 4. Connect the input's value to state
          value={email}
          // 5. Update state whenever the input changes
          onChange={(e) => setEmail(e.target.value)}
        />
      </div>
      <div>
        <label>Password: </label>
        <input
          type="password"
          value={password}
          onChange={(e) => setPassword(e.target.value)}
        />
      </div>
      <button type="submit">Login</button>
    </form>
  );
}

export default LoginForm;
```

**Explanation:**
1.  **State for Inputs:** Each input field has its own piece of state (`email`, `password`). This is the "single source of truth."
2.  **`event.preventDefault()`:** In the `handleSubmit` function, this is crucial. It stops the browser from its default action of reloading the page when a form is submitted.
3.  **`onSubmit`:** This event handler is placed on the `<form>` element, not the button. It triggers the `handleSubmit` function.
4.  **`value={email}`:** This "controls" the input. The input's displayed value is always what's in the React state.
5.  **`onChange`:** This function runs every time the user types in the input. `e.target.value` contains the current text in the input box, which we use to update our state with `setEmail`. This completes the loop: user types -> `onChange` fires -> state updates -> input value changes.

---

#### Exercise 4: Fetching Data from an API

**Goal:** Understand the `useEffect` hook for performing side effects like API calls, and manage loading/error states.

*   **Task:** Fetch a list of users from the [JSONPlaceholder API](https://jsonplaceholder.typicode.com/users) when the component mounts. Display a "Loading..." message while fetching, and the list of user names when done.

***

**Solution: `UserList.js`**

```jsx
import React, { useState, useEffect } from 'react';

function UserList() {
  // 1. State for users, loading status, and errors
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  // 2. useEffect to fetch data when the component mounts
  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users');
        if (!response.ok) {
          throw new Error('Network response was not ok');
        }
        const data = await response.json();
        setUsers(data); // 3. Set data in state
      } catch (error) {
        setError(error); // 4. Set error in state
      } finally {
        setLoading(false); // 5. Set loading to false in any case
      }
    };

    fetchUsers();
  }, []); // 6. Empty dependency array means this effect runs only once

  // 7. Conditional rendering based on state
  if (loading) {
    return <p>Loading...</p>;
  }

  if (error) {
    return <p>Error: {error.message}</p>;
  }

  return (
    <div>
      <h1>User List</h1>
      <ul>
        {/* 8. Map over the users array to render a list */}
        {users.map(user => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>
    </div>
  );
}

export default UserList;
```

**Explanation:**
1.  **Multiple States:** We track three things: the `users` data (an array), the `loading` status (a boolean), and any potential `error`.
2.  **`useEffect`:** This hook runs code *after* the component has rendered. It's perfect for side effects like data fetching.
3.  **Async Function:** We use an `async/await` function inside `useEffect` for cleaner asynchronous code.
4.  **Error Handling:** The `try...catch` block is essential for handling network errors. If an error occurs, we store it in the `error` state.
5.  **`finally` Block:** This code runs whether the `try` block succeeded or failed. It's the perfect place to set `loading` to `false`.
6.  **Dependency Array `[]`:** An empty array tells React to run this effect **only once**, after the initial render. This prevents an infinite loop of fetching.
7.  **Conditional Rendering:** Before rendering the list, we check the `loading` and `error` states to display the appropriate message to the user.
8.  **`.map()` and `key`:** We render the `users` array using `.map()`. The `key={user.id}` prop is crucial for React to efficiently update the list.

---

### Level 3: Advanced Exercise

#### Exercise 5: Search Filter for a List

**Goal:** Understand derived state and performance optimization with the `useMemo` hook.

*   **Task:** Build on the `UserList` component. Add a search input field. As the user types, the list of users should filter to show only those whose names include the search term.

***

**Solution: `UserSearch.js`**

```jsx
import React, { useState, useEffect, useMemo } from 'react';

function UserSearch() {
  const [users, setUsers] = useState([]);
  const [loading, setLoading] = useState(true);
  // 1. Add state for the search term
  const [searchTerm, setSearchTerm] = useState('');

  useEffect(() => {
    const fetchUsers = async () => {
      try {
        const response = await fetch('https://jsonplaceholder.typicode.com/users');
        const data = await response.json();
        setUsers(data);
      } catch (error) {
        console.error("Failed to fetch users", error);
      } finally {
        setLoading(false);
      }
    };
    fetchUsers();
  }, []);

  // 2. Use useMemo to calculate the filtered list
  // This calculation only re-runs when 'users' or 'searchTerm' changes
  const filteredUsers = useMemo(() => {
    if (!searchTerm) {
      return users; // Return all users if search is empty
    }
    return users.filter(user =>
      user.name.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [users, searchTerm]); // 3. Dependency array for useMemo

  if (loading) {
    return <p>Loading...</p>;
  }

  return (
    <div>
      <h1>User Search</h1>
      {/* 4. Controlled input for the search term */}
      <input
        type="text"
        placeholder="Search by name..."
        value={searchTerm}
        onChange={e => setSearchTerm(e.target.value)}
      />
      <ul>
        {/* 5. Render the MEMOIZED filtered list */}
        {filteredUsers.length > 0 ? (
          filteredUsers.map(user => <li key={user.id}>{user.name}</li>)
        ) : (
          <p>No users found.</p>
        )}
      </ul>
    </div>
  );
}

export default UserSearch;
```

**Explanation:**
1.  **`searchTerm` State:** We add a new piece of state to hold the value of the search input.
2.  **`useMemo`:** This is the key to this solution. `useMemo` is a hook that *memoizes* a calculated value. This means it will only re-run the expensive filtering calculation if one of its dependencies changes.
3.  **`useMemo` Dependencies:** The dependency array `[users, searchTerm]` tells `useMemo` to re-calculate `filteredUsers` *only* when the original `users` array changes (e.g., after the initial fetch) or when the `searchTerm` changes (as the user types). If the component re-renders for any other reason, it will use the previously cached result, saving performance.
4.  **Controlled Input:** The search input is a standard controlled component, updating the `searchTerm` state `onChange`.
5.  **Render Filtered List:** We map over `filteredUsers` instead of the original `users` array. This ensures only the matching users are displayed.
***