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
create coding exercises in Angular with solutions
***
Of course! Here is a set of coding exercises for Angular, complete with solutions and explanations. They are structured by difficulty to help learners progress from fundamental concepts to more advanced patterns.

### How to Use These Exercises

*   **Setup:** The easiest way to work on these is to use an online IDE like [StackBlitz](https://stackblitz.com/fork/angular-ivy). It provides a full Angular environment in your browser. Alternatively, you can use the Angular CLI to create a local project (`ng new my-angular-app`).
*   **Process:** For each exercise, try to build the solution yourself first. The goal is to understand the "why" behind each concept. If you get stuck, review the solution and the explanation.

---

### Level 1: Beginner Exercises (The Fundamentals)

These exercises focus on components, data binding, and basic directives.

#### Exercise 1: Simple Counter

**Goal:** Understand component properties and event binding.

*   **Task:** Create a component that displays a count. It should have two buttons: one to increment the count and one to decrement it.

***

**Solution: `counter.component.ts` and `counter.component.html`**

**`counter.component.ts`**
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-counter',
  templateUrl: './counter.component.html',
})
export class CounterComponent {
  // 1. Define a property to hold the state
  count = 0;

  // 2. Define methods to change the state
  increment() {
    this.count++;
  }

  decrement() {
    this.count--;
  }
}
```

**`counter.component.html`**
```html
<h2>Counter</h2>

<!-- 3. Display the count property using interpolation -->
<p>Current Count: {{ count }}</p>

<!-- 4. Bind the click event to the component's methods -->
<button (click)="increment()">Increment</button>
<button (click)="decrement()">Decrement</button>
```

**Explanation:**
1.  **Component Property:** In the `.ts` file, `count = 0;` declares a class property. This property holds the state for our component.
2.  **Methods:** The `increment()` and `decrement()` methods contain the logic to modify the `count` property.
3.  **String Interpolation `{{ }}`:** In the HTML, `{{ count }}` is one-way data binding. It displays the current value of the `count` property from the component class.
4.  **Event Binding `( )`:** `(click)="increment()"` is event binding. It listens for the `click` event on the button and calls the `increment()` method in the component class whenever it occurs. Angular's change detection then automatically updates the view.

---

#### Exercise 2: Simple To-Do List

**Goal:** Understand structural directives (`*ngFor`, `*ngIf`) and two-way data binding (`[(ngModel)]`).

*   **Task:** Create a component to manage a to-do list. It should display a list of tasks, and have an input field and a button to add new tasks to the list.

***

**Setup:** To use `[(ngModel)]`, you must import `FormsModule` in your module.

**`app.module.ts`**
```typescript
import { NgModule } from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { FormsModule } from '@angular/forms'; // <-- Import FormsModule

import { AppComponent } from './app.component';
// ... other components

@NgModule({
  declarations: [AppComponent /*, ...*/],
  imports: [
    BrowserModule,
    FormsModule // <-- Add FormsModule to imports
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
```

**Solution: `todo-list.component.ts` and `todo-list.component.html`**

**`todo-list.component.ts`**
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-todo-list',
  templateUrl: './todo-list.component.html',
})
export class TodoListComponent {
  // 1. Property to hold the list of tasks
  tasks = ['Learn Angular', 'Build a project', 'Deploy the app'];

  // 2. Property to bind to the input field
  newTask = '';

  addTask() {
    // 3. Add the new task if it's not empty
    if (this.newTask.trim()) {
      this.tasks.push(this.newTask);
      this.newTask = ''; // Clear the input field
    }
  }

  removeTask(index: number) {
    this.tasks.splice(index, 1);
  }
}
```

**`todo-list.component.html`**
```html
<h2>To-Do List</h2>

<div>
  <!-- 4. Two-way data binding for the input -->
  <input type="text" [(ngModel)]="newTask" placeholder="Add a new task">
  <button (click)="addTask()">Add Task</button>
</div>

<!-- 5. Use *ngIf to show a message if the list is empty -->
<p *ngIf="tasks.length === 0">Your to-do list is empty!</p>

<!-- 6. Use *ngFor to loop through and display the tasks -->
<ul>
  <li *ngFor="let task of tasks; let i = index">
    {{ task }}
    <button (click)="removeTask(i)">Remove</button>
  </li>
</ul>
```

**Explanation:**
1.  **State:** The `tasks` array holds the list data, and `newTask` holds the value from the input field.
2.  **`[(ngModel)]`:** This is two-way data binding. It combines property binding `[value]="newTask"` and event binding `(input)="newTask = $event.target.value"` into one. The input's value is always in sync with the `newTask` property.
3.  **`addTask()`:** This method pushes the new task into the `tasks` array and then clears the input field.
4.  **`*ngIf`:** This is a structural directive. It adds or removes the `<p>` element from the DOM based on the condition `tasks.length === 0`.
5.  **`*ngFor`:** This directive iterates over the `tasks` array. For each `task` in the array, it creates a new `<li>` element. We also get the `index` (`let i = index`) to know which item to remove.

---

### Level 2: Intermediate Exercises

#### Exercise 3: Component Communication (`@Input` & `@Output`)

**Goal:** Understand how to pass data from a parent to a child (`@Input`) and emit events from a child to a parent (`@Output`).

*   **Task:** Refactor the To-Do list. Create a `TaskItemComponent` that is responsible for displaying a single task and its "Remove" button. The `TodoListComponent` will be the parent, passing data down and listening for remove events.

***

**Solution: Parent (`todo-list`) and Child (`task-item`) components**

**`todo-list.component.ts` (Parent)**
```typescript
import { Component } from '@angular/core';

@Component({
  selector: 'app-todo-list',
  templateUrl: './todo-list.component.html', // The HTML will be updated
})
export class TodoListComponent {
  tasks = ['Learn components', 'Learn directives', 'Master services'];
  newTask = '';

  addTask() {
    if (this.newTask.trim()) {
      this.tasks.push(this.newTask);
      this.newTask = '';
    }
  }

  // 1. This method will be triggered by the child's event
  handleRemove(taskToRemove: string) {
    this.tasks = this.tasks.filter(task => task !== taskToRemove);
  }
}
```

**`todo-list.component.html` (Parent)**
```html
<h2>To-Do List (with Child Components)</h2>
<div>
  <input type="text" [(ngModel)]="newTask" placeholder="Add a new task">
  <button (click)="addTask()">Add</button>
</div>
<ul>
  <!-- 2. Loop and pass data to the child component -->
  <app-task-item
    *ngFor="let currentTask of tasks"
    [taskName]="currentTask"
    (remove)="handleRemove($event)">
  </app-task-item>
</ul>
```

**`task-item.component.ts` (Child)**
```typescript
import { Component, Input, Output, EventEmitter } from '@angular/core';

@Component({
  selector: 'app-task-item',
  template: `
    <li>
      {{ taskName }}
      <!-- 4. Emit the event on click -->
      <button (click)="emitRemoveEvent()">Remove</button>
    </li>
  `
})
export class TaskItemComponent {
  // 3. @Input allows the parent to pass data IN
  @Input() taskName: string = '';

  // 3. @Output allows this component to send events OUT
  @Output() remove = new EventEmitter<string>();

  emitRemoveEvent() {
    // We emit the name of the task to be removed
    this.remove.emit(this.taskName);
  }
}
```

**Explanation:**
1.  **Parent Logic:** The parent (`TodoListComponent`) now has a `handleRemove` method that expects the task's name. It no longer needs to know about the index.
2.  **Passing Data:** In the parent's HTML, `[taskName]="currentTask"` uses **property binding** to pass the task string down to the `taskName` property of the `TaskItemComponent`.
3.  **`@Input` and `@Output`:**
    *   In the child, `@Input() taskName` decorates a property, marking it as a target for data from the parent.
    *   `@Output() remove = new EventEmitter<string>()` creates a new event emitter. The child can use this to send data (in this case, a `string`) back up to the parent.
4.  **Emitting an Event:** When the "Remove" button in the child is clicked, `emitRemoveEvent()` is called, which in turn calls `this.remove.emit(this.taskName)`.
5.  **Listening for the Event:** Back in the parent's HTML, `(remove)="handleRemove($event)"` listens for the `remove` event from the child. When it fires, it calls `handleRemove()`, and the emitted value (`this.taskName`) is automatically passed in as `$event`.

---

#### Exercise 4: Fetching API Data with a Service

**Goal:** Understand how to use Services for business logic, `HttpClient` for API requests, and the `async` pipe for handling `Observables`.

*   **Task:** Create a `UserListComponent` that fetches user data from [JSONPlaceholder](https://jsonplaceholder.typicode.com/users). Use a `UserService` to handle the HTTP request. Display a loading message until the data arrives.

***

**Setup:** Import `HttpClientModule` in your `app.module.ts`.

**`app.module.ts`**
```typescript
import { HttpClientModule } from '@angular/common/http'; // <-- Import

@NgModule({
  imports: [
    // ... other modules
    HttpClientModule // <-- Add to imports
  ],
  // ...
})
export class AppModule { }
```

**Solution: `user.service.ts`, `user-list.component.ts`, and `user-list.component.html`**

**`user.service.ts`**
```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable } from 'rxjs';

// Define an interface for the User data structure
export interface User {
  id: number;
  name: string;
  email: string;
}

@Injectable({
  providedIn: 'root' // 1. Makes the service a singleton available app-wide
})
export class UserService {
  private apiUrl = 'https://jsonplaceholder.typicode.com/users';

  // 2. Inject HttpClient via the constructor
  constructor(private http: HttpClient) { }

  // 3. The method returns an Observable of User array
  getUsers(): Observable<User[]> {
    return this.http.get<User[]>(this.apiUrl);
  }
}
```

**`user-list.component.ts`**
```typescript
import { Component, OnInit } from '@angular/core';
import { Observable } from 'rxjs';
import { UserService, User } from './user.service'; // Adjust path as needed

@Component({
  selector: 'app-user-list',
  templateUrl: './user-list.component.html',
})
export class UserListComponent implements OnInit {
  // 4. Define a property to hold the Observable
  users$!: Observable<User[]>;

  // 5. Inject the UserService
  constructor(private userService: UserService) { }

  ngOnInit(): void {
    // 6. Assign the Observable from the service to the component property
    this.users$ = this.userService.getUsers();
  }
}
```

**`user-list.component.html`**
```html
<h2>User List from API</h2>

<!-- 7. Use the async pipe to subscribe and get data -->
<ul *ngIf="users$ | async as users; else loading">
  <li *ngFor="let user of users">
    {{ user.name }} ({{ user.email }})
  </li>
</ul>

<!-- 8. Define a loading template -->
<ng-template #loading>
  <p>Loading users...</p>
</ng-template>
```

**Explanation:**
1.  **`@Injectable({providedIn: 'root'})`:** This decorator marks the class as a service and tells Angular's dependency injection system how to provide it. `providedIn: 'root'` means a single instance of this service is created for the entire application.
2.  **Dependency Injection:** The `UserService` requests an instance of `HttpClient` in its constructor. Angular automatically provides it.
3.  **Observable:** `HttpClient` methods do not return data directly. They return an `Observable`, which is a stream of data that can be subscribed to.
4.  **`users$!`:** In the component, we declare a property `users$`. The `$` suffix is a common convention for properties that hold an Observable. The `!` tells TypeScript that we will definitely initialize it later (in `ngOnInit`).
5.  **`ngOnInit`:** This is a lifecycle hook that runs once after the component is initialized. It's the perfect place to make initial data requests.
6.  **`async` Pipe:** This is the magic part. The `async` pipe in the template automatically subscribes to the `users$` Observable.
    *   While waiting for the data, it returns `null`.
    *   Once the data arrives, it triggers change detection and provides the data.
    *   It automatically unsubscribes when the component is destroyed, preventing memory leaks.
7.  **`*ngIf ... as users`:** This syntax lets us subscribe with the `async` pipe and store the resulting array in a template variable named `users`, which we can then use in the `*ngFor`.
8.  **`else loading`:** The `*ngIf` is also paired with an `else` clause. If `users$ | async` is `null` (because data hasn't arrived yet), it will render the `<ng-template>` named `#loading`.
***
create coding exercises in SQL with solutions
***
Of course! Here is a set of SQL coding exercises with solutions, designed for learning and practice. The exercises are structured by difficulty and use a common e-commerce database schema, which we will define first.

### Database Schema and Sample Data

All exercises will be based on the following four tables. You can run this setup code in any SQL environment (like MySQL, PostgreSQL, SQL Server, or an online tool like [DB Fiddle](https://www.db-fiddle.com/)).

**Schema:**
*   `Customers`: Stores customer information.
*   `Products`: Stores product information.
*   `Orders`: Stores order header information, linked to a customer.
*   `Order_Items`: A linking table that stores the specific products and quantities for each order.

**SQL Setup Code:**

```sql
-- Create Tables
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    email VARCHAR(100),
    join_date DATE
);

CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    name VARCHAR(100),
    category VARCHAR(50),
    price DECIMAL(10, 2)
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    customer_id INT,
    order_date DATE,
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
);

CREATE TABLE Order_Items (
    order_item_id INT PRIMARY KEY,
    order_id INT,
    product_id INT,
    quantity INT,
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);

-- Insert Sample Data
INSERT INTO Customers (customer_id, first_name, last_name, email, join_date) VALUES
(1, 'John', 'Smith', 'john.smith@example.com', '2022-01-15'),
(2, 'Jane', 'Doe', 'jane.doe@example.com', '2022-02-20'),
(3, 'Peter', 'Jones', 'peter.jones@example.com', '2022-03-10'),
(4, 'Alice', 'Williams', 'alice.w@example.com', '2023-05-01');

INSERT INTO Products (product_id, name, category, price) VALUES
(1, 'Laptop', 'Electronics', 1200.00),
(2, 'Smartphone', 'Electronics', 800.00),
(3, 'Desk Chair', 'Furniture', 250.00),
(4, 'Coffee Maker', 'Appliances', 100.00),
(5, 'The Great Gatsby', 'Books', 15.00);

INSERT INTO Orders (order_id, customer_id, order_date) VALUES
(101, 1, '2023-04-10'),
(102, 1, '2023-05-22'),
(103, 2, '2023-06-05'),
(104, 3, '2023-06-08');

INSERT INTO Order_Items (order_item_id, order_id, product_id, quantity) VALUES
(1, 101, 1, 1),
(2, 101, 5, 2),
(3, 102, 3, 1),
(4, 103, 2, 1),
(5, 103, 5, 3),
(6, 104, 1, 1),
(7, 104, 2, 1);
```

---

### Level 1: Beginner (Basic `SELECT` Queries)

#### Exercise 1: Retrieve All Products

*   **Task:** Write a query to select all columns for all records from the `Products` table.
***
**Solution:**
```sql
SELECT *
FROM Products;
```
**Explanation:**
*   `SELECT *` means "select all columns".
*   `FROM Products` specifies the table you are querying.

---

#### Exercise 2: Find Products in a Specific Category

*   **Task:** Write a query to find the names and prices of all products in the 'Electronics' category.
***
**Solution:**
```sql
SELECT name, price
FROM Products
WHERE category = 'Electronics';
```
**Explanation:**
*   `SELECT name, price` specifies that you only want these two columns.
*   `WHERE category = 'Electronics'` filters the rows, returning only those where the `category` column has the value 'Electronics'.

---

#### Exercise 3: Sort Customers by Join Date

*   **Task:** Write a query to get the `first_name` and `join_date` of all customers, sorted with the newest members first.
***
**Solution:**
```sql
SELECT first_name, join_date
FROM Customers
ORDER BY join_date DESC;
```
**Explanation:**
*   `ORDER BY join_date` tells the database to sort the results based on the `join_date` column.
*   `DESC` stands for "descending", which sorts from the highest value (latest date) to the lowest (earliest date). The default is `ASC` (ascending).

---

### Level 2: Intermediate (Joins and Aggregation)

#### Exercise 4: List Orders with Customer Names

*   **Task:** Write a query to list all `order_id`s along with the `first_name` and `last_name` of the customer who placed the order.
***
**Solution:**
```sql
SELECT
    o.order_id,
    c.first_name,
    c.last_name
FROM Orders AS o
JOIN Customers AS c ON o.customer_id = c.customer_id;
```
**Explanation:**
*   `JOIN Customers AS c ON o.customer_id = c.customer_id` combines rows from `Orders` (aliased as `o`) and `Customers` (aliased as `c`).
*   The `ON` clause specifies the join condition: link rows where the `customer_id` is the same in both tables. This is an `INNER JOIN` by default, meaning it only includes customers who have placed orders.

---

#### Exercise 5: Calculate Total Revenue per Product

*   **Task:** Write a query to calculate the total revenue generated by each product. The result should show the product name and its total revenue, sorted from most to least revenue.
***
**Solution:**
```sql
SELECT
    p.name,
    SUM(oi.quantity * p.price) AS total_revenue
FROM Order_Items AS oi
JOIN Products AS p ON oi.product_id = p.product_id
GROUP BY p.name
ORDER BY total_revenue DESC;
```
**Explanation:**
*   **`JOIN`**: We join `Order_Items` and `Products` to get access to both quantity and price for each item sold.
*   **`SUM(oi.quantity * p.price)`**: This is an aggregate function. For each product, it calculates the revenue (`quantity` * `price`) for each line item and then sums them up. `AS total_revenue` gives this new calculated column a name.
*   **`GROUP BY p.name`**: This is crucial. It tells the `SUM` function to group all the rows by product name and perform the sum for each group separately.
*   **`ORDER BY total_revenue DESC`**: Sorts the final result to show the most profitable products first.

---

#### Exercise 6: Find Customers Who Have Not Placed Any Orders

*   **Task:** Write a query to find all customers who have never placed an order.
***
**Solution:**
```sql
SELECT
    c.customer_id,
    c.first_name,
    c.last_name
FROM Customers AS c
LEFT JOIN Orders AS o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```
**Explanation:**
*   **`LEFT JOIN`**: This join returns *all* rows from the left table (`Customers`), and the matched rows from the right table (`Orders`).
*   If a customer has no matching orders, the columns from the `Orders` table (like `o.order_id`) will be `NULL` for that customer's row.
*   **`WHERE o.order_id IS NULL`**: This filters the result of the `LEFT JOIN` to show only those rows where there was no match—i.e., customers without orders.

---

### Level 3: Advanced (Subqueries, CTEs, and Window Functions)

#### Exercise 7: Find the Most Expensive Product in Each Category

*   **Task:** Write a query to find the name and price of the most expensive product in each category.
***
**Solution (using a Window Function):**
```sql
WITH RankedProducts AS (
    SELECT
        name,
        category,
        price,
        RANK() OVER (PARTITION BY category ORDER BY price DESC) as price_rank
    FROM Products
)
SELECT
    name,
    category,
    price
FROM RankedProducts
WHERE price_rank = 1;
```
**Explanation:**
*   **`WITH RankedProducts AS (...)`**: This defines a Common Table Expression (CTE), which is like a temporary, named result set that you can query.
*   **`RANK() OVER (...)`**: This is a window function.
    *   `PARTITION BY category`: It divides the rows into partitions (groups) based on their category. The `RANK()` function will restart for each new category.
    *   `ORDER BY price DESC`: Within each partition, it orders the products by price from highest to lowest.
    *   `RANK()` then assigns a rank to each product within its category based on this ordering. The most expensive product gets a rank of 1.
*   **`SELECT ... FROM RankedProducts WHERE price_rank = 1`**: The final query simply selects the rows from our CTE where the rank is 1, giving us the most expensive product from each category.

---

#### Exercise 8: Find Customers Who Ordered a 'Laptop'

*   **Task:** Write a query to find the first and last names of all customers who have ordered a 'Laptop'.
***
**Solution (using a Subquery):**
```sql
SELECT
    first_name,
    last_name
FROM Customers
WHERE customer_id IN (
    SELECT o.customer_id
    FROM Orders AS o
    JOIN Order_Items AS oi ON o.order_id = oi.order_id
    JOIN Products AS p ON oi.product_id = p.product_id
    WHERE p.name = 'Laptop'
);
```
**Explanation:**
*   The query inside the parentheses is a **subquery**. It runs first.
*   **Inner Query**: It finds all unique `customer_id`s for orders that contain a product named 'Laptop'.
*   **Outer Query**: It then selects the names from the `Customers` table, but only for those customers whose `customer_id` is in the list generated by the subquery (`WHERE customer_id IN (...)`).

---

#### Exercise 9: Calculate Running Total of Orders for a Customer

*   **Task:** For customer John Smith (customer_id = 1), calculate the total value of each of his orders and also show a running total of his spending over time.
***
**Solution (using Window Functions and a CTE):**
```sql
WITH CustomerOrderValue AS (
    SELECT
        o.customer_id,
        o.order_id,
        o.order_date,
        SUM(oi.quantity * p.price) AS order_total
    FROM Orders AS o
    JOIN Order_Items AS oi ON o.order_id = oi.order_id
    JOIN Products AS p ON oi.product_id = p.product_id
    WHERE o.customer_id = 1
    GROUP BY o.order_id, o.customer_id, o.order_date
)
SELECT
    order_id,
    order_date,
    order_total,
    SUM(order_total) OVER (ORDER BY order_date) AS running_total
FROM CustomerOrderValue
ORDER BY order_date;
```
**Explanation:**
*   **CTE `CustomerOrderValue`**: The first step is to calculate the total value for each individual order placed by customer 1. This is done by joining the tables, filtering for `customer_id = 1`, and using `GROUP BY` and `SUM`.
*   **Outer Query**: This query selects from the CTE.
*   **`SUM(order_total) OVER (ORDER BY order_date)`**: This is the key window function.
    *   `OVER (ORDER BY order_date)` tells the `SUM` function to operate over a "window" of rows ordered by date.
    *   For each row, it sums the `order_total` of all rows from the beginning of the set up to the current row, creating a cumulative or "running" total.
***
create coding exercises in C# with solutions
***
Of course! Here is a set of C# coding exercises with solutions, organized by difficulty. These exercises are designed to be run in a simple console application.

### How to Use These Exercises

*   **Setup:** Create a new C# console project. You can do this easily with the .NET CLI:
    ```bash
    dotnet new console -o CSharpExercises
    cd CSharpExercises
    ```
*   **Running:** Place the code for each solution inside the `Program.cs` file and run it from your terminal with `dotnet run`.

---

### Level 1: Beginner (Fundamentals)

These exercises cover basic syntax, control flow, and methods.

#### Exercise 1: Simple Calculator

*   **Task:** Create a method that takes two numbers and a mathematical operator (`+`, `-`, `*`, `/`) as input, and returns the result of the operation. Handle the case of division by zero.
*   **Concepts to Use:** Methods, Parameters, `switch` statement, Return values.

***

**Solution:**

```csharp
// Program.cs
using System;

public class Program
{
    public static void Main(string[] args)
    {
        Console.WriteLine("Calculator Results:");
        Console.WriteLine($"10 + 5 = {Calculate(10, 5, '+')}");
        Console.WriteLine($"10 - 5 = {Calculate(10, 5, '-')}");
        Console.WriteLine($"10 * 5 = {Calculate(10, 5, '*')}");
        Console.WriteLine($"10 / 5 = {Calculate(10, 5, '/')}");

        // Test division by zero
        try
        {
            Calculate(10, 0, '/');
        }
        catch (ArgumentException ex)
        {
            Console.WriteLine(ex.Message);
        }
    }

    public static double Calculate(double num1, double num2, char operation)
    {
        switch (operation)
        {
            case '+':
                return num1 + num2;
            case '-':
                return num1 - num2;
            case '*':
                return num1 * num2;
            case '/':
                if (num2 == 0)
                {
                    throw new ArgumentException("Error: Cannot divide by zero.");
                }
                return num1 / num2;
            default:
                throw new ArgumentException("Error: Invalid operator.");
        }
    }
}
```

**Explanation:**
1.  The `Calculate` method accepts two `double` numbers and a `char` for the operator.
2.  A `switch` statement is used to efficiently check the `operation` character.
3.  Each `case` performs the corresponding mathematical operation and uses `return` to send the result back.
4.  For division, we first check if `num2` is zero. If it is, we `throw` an `ArgumentException` to signal an error. This is better than returning a magic number like `0` or `-1`.
5.  The `default` case handles any invalid operators, also throwing an exception.

---

#### Exercise 2: FizzBuzz

*   **Task:** Write a program that prints the numbers from 1 to 100. For multiples of three, print "Fizz" instead of the number. For multiples of five, print "Buzz". For numbers which are multiples of both three and five, print "FizzBuzz".
*   **Concepts to Use:** `for` loop, `if-else if-else` statements, Modulo operator (`%`).

***

**Solution:**

```csharp
// Program.cs
using System;

public class Program
{
    public static void Main(string[] args)
    {
        for (int i = 1; i <= 100; i++)
        {
            // Check for multiples of both 3 and 5 first, as this is the most specific condition.
            if (i % 3 == 0 && i % 5 == 0) // or (i % 15 == 0)
            {
                Console.WriteLine("FizzBuzz");
            }
            else if (i % 3 == 0)
            {
                Console.WriteLine("Fizz");
            }
            else if (i % 5 == 0)
            {
                Console.WriteLine("Buzz");
            }
            else
            {
                Console.WriteLine(i);
            }
        }
    }
}
```

**Explanation:**
1.  A `for` loop iterates from 1 to 100.
2.  The modulo operator `%` gives the remainder of a division. `i % 3 == 0` is `true` if `i` is perfectly divisible by 3.
3.  The `if-else if-else` structure checks the conditions in order. It's important to check for the "FizzBuzz" case (`i % 3 == 0 && i % 5 == 0`) first, because if we checked for "Fizz" first, it would print "Fizz" for the number 15 and never reach the "FizzBuzz" condition.
4.  If none of the conditions are met, the `else` block simply prints the number itself.

---

### Level 2: Intermediate (OOP & LINQ)

#### Exercise 3: Bank Account Class

*   **Task:** Create a `BankAccount` class. It should have properties for `AccountNumber` (string), `OwnerName` (string), and `Balance` (decimal). The balance should only be modifiable through `Deposit` and `Withdraw` methods. Ensure a withdrawal cannot result in a negative balance.
*   **Concepts to Use:** Classes, Properties, Constructors, Methods, Encapsulation.

***

**Solution:**

```csharp
// Program.cs
using System;

public class BankAccount
{
    // Properties
    public string AccountNumber { get; } // Read-only after creation
    public string OwnerName { get; set; }
    public decimal Balance { get; private set; } // Read-only from outside, modifiable inside

    // Constructor
    public BankAccount(string accountNumber, string ownerName, decimal initialBalance)
    {
        AccountNumber = accountNumber;
        OwnerName = ownerName;
        Balance = initialBalance;
    }

    // Methods
    public void Deposit(decimal amount)
    {
        if (amount <= 0)
        {
            throw new ArgumentException("Deposit amount must be positive.", nameof(amount));
        }
        Balance += amount;
    }

    public void Withdraw(decimal amount)
    {
        if (amount <= 0)
        {
            throw new ArgumentException("Withdrawal amount must be positive.", nameof(amount));
        }
        if (Balance - amount < 0)
        {
            throw new InvalidOperationException("Insufficient funds for this withdrawal.");
        }
        Balance -= amount;
    }
}

public class Program
{
    public static void Main(string[] args)
    {
        var account = new BankAccount("12345", "John Doe", 1000.00m);
        Console.WriteLine($"Account {account.AccountNumber} for {account.OwnerName} has a balance of ${account.Balance}.");

        account.Deposit(250.50m);
        Console.WriteLine($"After deposit, balance is ${account.Balance}.");

        account.Withdraw(500m);
        Console.WriteLine($"After withdrawal, balance is ${account.Balance}.");

        try
        {
            // This will fail
            account.Withdraw(1000m);
        }
        catch (InvalidOperationException e)
        {
            Console.WriteLine(e.Message);
        }
        
        // This also fails because the setter is private
        // account.Balance = 5000; // <-- This line would cause a compile error
    }
}
```

**Explanation:**
1.  **Encapsulation:** The `Balance` property has a `private set;`. This means its value can only be changed by code *inside* the `BankAccount` class (i.e., by the `Deposit` and `Withdraw` methods). This prevents external code from setting an arbitrary balance.
2.  **Constructor:** The constructor is a special method that runs when a new object is created (`new BankAccount(...)`). It initializes the object's state.
3.  **Read-only Property:** `AccountNumber` has no `set` accessor at all (after C# 9, `init;` is also an option for constructors). This means its value is set once in the constructor and can never be changed again.
4.  **Business Logic:** The methods enforce rules: deposits must be positive, and withdrawals cannot overdraw the account.

---

#### Exercise 4: Product Inventory with LINQ

*   **Task:** Create a `Product` class with `Name` (string), `Category` (string), and `Price` (decimal) properties. Create a list of `Product` objects. Use LINQ to perform the following queries:
    1.  Find all products in the "Electronics" category.
    2.  Find the first product with a price over $500.
    3.  Order all products by price, from cheapest to most expensive.
*   **Concepts to Use:** `List<T>`, LINQ methods (`Where`, `FirstOrDefault`, `OrderBy`).

***

**Solution:**

```csharp
// Program.cs
using System;
using System.Collections.Generic;
using System.Linq;

public class Product
{
    public string Name { get; set; }
    public string Category { get; set; }
    public decimal Price { get; set; }
}

public class Program
{
    public static void Main(string[] args)
    {
        List<Product> products = new List<Product>
        {
            new Product { Name = "Laptop", Category = "Electronics", Price = 1200.50m },
            new Product { Name = "Smartphone", Category = "Electronics", Price = 750.00m },
            new Product { Name = "Desk Chair", Category = "Furniture", Price = 150.75m },
            new Product { Name = "Coffee Maker", Category = "Appliances", Price = 80.00m },
            new Product { Name = "Keyboard", Category = "Electronics", Price = 99.99m }
        };

        // 1. Find all products in the "Electronics" category
        Console.WriteLine("--- Electronics Products ---");
        var electronics = products.Where(p => p.Category == "Electronics");
        foreach (var product in electronics)
        {
            Console.WriteLine($"{product.Name} (${product.Price})");
        }

        // 2. Find the first product with a price over $500
        Console.WriteLine("\n--- First Product Over $500 ---");
        var expensiveProduct = products.FirstOrDefault(p => p.Price > 500m);
        if (expensiveProduct != null)
        {
            Console.WriteLine($"{expensiveProduct.Name} (${expensiveProduct.Price})");
        }

        // 3. Order all products by price
        Console.WriteLine("\n--- Products Ordered by Price ---");
        var orderedProducts = products.OrderBy(p => p.Price);
        foreach (var product in orderedProducts)
        {
            Console.WriteLine($"{product.Name} (${product.Price})");
        }
    }
}
```

**Explanation:**
1.  **LINQ (Language Integrated Query):** LINQ provides powerful methods to query collections. `using System.Linq;` is required.
2.  **`Where(p => p.Category == "Electronics")`:** The `Where` method filters a collection. It takes a lambda expression `p => ...` as an argument. For each product `p`, it evaluates the condition. If `true`, the product is included in the result.
3.  **`FirstOrDefault(p => p.Price > 500m)`:** This finds the *first* element that matches the condition. If no element matches, it returns the default value for the type (`null` for objects), which prevents an exception.
4.  **`OrderBy(p => p.Price)`:** This sorts the collection. The lambda expression specifies which property to sort by. By default, it sorts in ascending order. For descending, you would use `OrderByDescending`.

---

### Level 3: Advanced (Asynchronous Programming)

#### Exercise 5: Asynchronous Web Content Downloader

*   **Task:** Write an asynchronous method that takes a URL as input, downloads the HTML content from that URL, and returns the character count of the content. Use `HttpClient` and the `async/await` pattern.
*   **Concepts to Use:** `async/await`, `Task<T>`, `HttpClient`, Asynchronous programming.

***

**Solution:**

```csharp
// Program.cs
using System;
using System.Net.Http;
using System.Threading.Tasks;

public class Program
{
    // Main method must be async to use await at the top level
    public static async Task Main(string[] args)
    {
        string url = "https://www.microsoft.com";
        Console.WriteLine($"Downloading content from {url}...");

        try
        {
            int charCount = await DownloadContentLengthAsync(url);
            Console.WriteLine($"Successfully downloaded. Character count: {charCount:N0}");
        }
        catch (HttpRequestException e)
        {
            Console.WriteLine($"Error downloading content: {e.Message}");
        }
    }

    public static async Task<int> DownloadContentLengthAsync(string url)
    {
        // Using statement ensures the HttpClient is disposed of correctly
        using (var client = new HttpClient())
        {
            // Asynchronously get the response string from the URL
            string content = await client.GetStringAsync(url);
            
            // Once the content is downloaded, return its length
            return content.Length;
        }
    }
}
```

**Explanation:**
1.  **`async` and `await`:**
    *   The `async` keyword on a method signature allows the use of the `await` keyword inside it.
    *   The `await` keyword tells the program to pause the execution of *this method* until the awaited task (e.g., `client.GetStringAsync(url)`) is complete.
    *   Crucially, it does **not** block the application's main thread. The thread is free to do other work (like updating a UI or handling other requests). When the download finishes, execution resumes where it left off.
2.  **`Task<int>`:** The return type of an `async` method that returns a value is `Task<T>`. `Task<int>` represents a promise that this method will eventually produce an `int`. When you `await` it, you "unwrap" the task to get the `int` result.
3.  **`HttpClient`:** This is the modern .NET class for making HTTP requests. `GetStringAsync` is an asynchronous method that returns a `Task<string>`.
4.  **`Main` Method:** Since C# 7.1, the `Main` method itself can be `async Task`, which allows you to use `await` at the top level of your program for clean, simple code.
***
create coding exercises in .Net with solutions
***
Of course! These exercises focus on building a .NET application, specifically an **ASP.NET Core Web API**, which is one of the most common use cases for .NET today. We'll progress from a simple in-memory API to one that uses a database with Entity Framework Core.

### How to Use These Exercises

*   **Setup:** You will need the [.NET SDK](https://dotnet.microsoft.com/download) installed. We'll use the .NET CLI to create and manage the project.
*   **Tools:**
    *   A code editor like [Visual Studio Code](https://code.visualstudio.com/) or [Visual Studio](https://visualstudio.microsoft.com/).
    *   A tool to test your API, like [Postman](https://www.postman.com/), or the built-in Swagger UI that comes with the ASP.NET Core Web API template.

**Initial Project Setup:**
Open your terminal and run the following commands:
```bash
# Create a new Web API project in a folder named "TodoApi"
dotnet new webapi -o TodoApi

# Navigate into the new project directory
cd TodoApi
```
This creates a boilerplate project with a sample "WeatherForecast" controller. We will ignore that and create our own.

---

### Level 1: Building a Basic In-Memory API

**Goal:** Understand the basics of controllers, routing, and returning data.

*   **Task:** Create a `TodoItemsController` that manages a hardcoded list of to-do items. It should have one endpoint to get all to-do items.

***

**Solution:**

1.  **Create a Model:** Inside your project, create a new file named `TodoItem.cs`.
    ```csharp
    // TodoApi/TodoItem.cs
    public class TodoItem
    {
        public long Id { get; set; }
        public string? Name { get; set; }
        public bool IsComplete { get; set; }
    }
    ```

2.  **Create the Controller:** Create a new folder named `Controllers`. Inside it, add a new file named `TodoItemsController.cs`.
    ```csharp
    // TodoApi/Controllers/TodoItemsController.cs
    using Microsoft.AspNetCore.Mvc;
    
    [ApiController] // Marks this class as an API controller
    [Route("api/[controller]")] // Sets the route to /api/TodoItems
    public class TodoItemsController : ControllerBase
    {
        // A static list to act as our in-memory "database"
        private static readonly List<TodoItem> _inMemoryTodoItems = new List<TodoItem>
        {
            new TodoItem { Id = 1, Name = "Learn ASP.NET Core", IsComplete = true },
            new TodoItem { Id = 2, Name = "Build an API", IsComplete = false }
        };
    
        // GET: api/TodoItems
        [HttpGet]
        public ActionResult<IEnumerable<TodoItem>> GetTodoItems()
        {
            // ASP.NET Core automatically serializes this list to JSON
            return _inMemoryTodoItems;
        }
    }
    ```

3.  **Run and Test:**
    *   Run the application from your terminal with `dotnet run`.
    *   The output will show a URL like `https://localhost:7123`.
    *   Open your browser or Postman and navigate to `https://localhost:7123/api/todoitems`.
    *   You should see a JSON array of the two to-do items.

**Explanation:**
*   **`[ApiController]`**: Enables helpful API-specific behaviors, like automatic HTTP 400 responses when the model state is invalid.
*   **`[Route("api/[controller]")]`**: This is a route template. `[controller]` is a token that gets replaced by the controller's name minus the "Controller" suffix (so, `TodoItems`). The final route is `/api/TodoItems`.
*   **`[HttpGet]`**: This attribute marks the `GetTodoItems` method as a handler for HTTP GET requests.
*   **`ActionResult<T>`**: This return type allows you to return either a simple type (`IEnumerable<TodoItem>`) or an `IActionResult` (like `NotFound()`, `BadRequest()`, etc.). ASP.NET Core handles converting the C# object to a JSON response.

---

### Level 2: Integrating a Database with Entity Framework Core

**Goal:** Replace the in-memory list with a real database using Entity Framework (EF) Core and enable getting a single item by its ID.

*   **Task:**
    1.  Add EF Core to the project.
    2.  Create a `DbContext` to manage the database connection.
    3.  Use **Dependency Injection** to provide the `DbContext` to the controller.
    4.  Modify the `GET` endpoint to pull from the database.
    5.  Add a new `GET` endpoint to retrieve a single to-do item by its `Id`.

***

**Solution:**

1.  **Install EF Core Packages:** Run these commands in your terminal in the project directory. We'll use SQLite for simplicity as it requires no external server setup.
    ```bash
    dotnet add package Microsoft.EntityFrameworkCore.Sqlite
    dotnet add package Microsoft.EntityFrameworkCore.Design
    ```

2.  **Create the `DbContext`:** Create a new file named `TodoContext.cs`.
    ```csharp
    // TodoApi/TodoContext.cs
    using Microsoft.EntityFrameworkCore;
    
    public class TodoContext : DbContext
    {
        public TodoContext(DbContextOptions<TodoContext> options) : base(options)
        {
        }
    
        public DbSet<TodoItem> TodoItems { get; set; } = null!;
    }
    ```

3.  **Configure Services in `Program.cs`:** Modify your `Program.cs` to register the `DbContext` with the dependency injection container.
    ```csharp
    // TodoApi/Program.cs (add these lines)
    using Microsoft.EntityFrameworkCore; // Add this using
    using TodoApi; // Add this using to access TodoContext

    var builder = WebApplication.CreateBuilder(args);
    
    // Add services to the container.
    builder.Services.AddControllers();
    
    // *** START: Add EF Core DbContext configuration ***
    builder.Services.AddDbContext<TodoContext>(opt =>
        opt.UseSqlite(builder.Configuration.GetConnectionString("DefaultConnection")));
    // *** END: Add EF Core DbContext configuration ***
    
    // ... rest of the file
    ```

4.  **Add Connection String:** In your `appsettings.json` file, add a connection string.
    ```json
    // TodoApi/appsettings.json
    {
      "ConnectionStrings": {
        "DefaultConnection": "Data Source=Todo.db"
      },
      // ... rest of the file
    }
    ```

5.  **Create the Database using Migrations:**
    *   Run this command to create a migration file. This file contains code to create your database schema.
        ```bash
        dotnet ef migrations add InitialCreate
        ```
    *   Run this command to apply the migration and create the `Todo.db` file.
        ```bash
        dotnet ef database update
        ```

6.  **Update the Controller:** Modify `TodoItemsController.cs` to use the injected `TodoContext`.
    ```csharp
    // TodoApi/Controllers/TodoItemsController.cs
    using Microsoft.AspNetCore.Mvc;
    using Microsoft.EntityFrameworkCore; // Add this

    [ApiController]
    [Route("api/[controller]")]
    public class TodoItemsController : ControllerBase
    {
        private readonly TodoContext _context; // Field to hold the context

        // Constructor to receive the context via dependency injection
        public TodoItemsController(TodoContext context)
        {
            _context = context;
        }

        // GET: api/TodoItems
        [HttpGet]
        public async Task<ActionResult<IEnumerable<TodoItem>>> GetTodoItems()
        {
            // Asynchronously get all items from the database
            return await _context.TodoItems.ToListAsync();
        }

        // GET: api/TodoItems/5
        [HttpGet("{id}")]
        public async Task<ActionResult<TodoItem>> GetTodoItem(long id)
        {
            var todoItem = await _context.TodoItems.FindAsync(id);

            if (todoItem == null)
            {
                // Return a 404 Not Found response if the item doesn't exist
                return NotFound();
            }

            return todoItem;
        }
    }
    ```

**Explanation:**
*   **Dependency Injection (DI):** In the controller's constructor, we ask for a `TodoContext`. Because we registered it in `Program.cs`, the ASP.NET Core DI container knows how to create an instance and "inject" it for us. This decouples our controller from the database setup.
*   **`async` and `await`:** Database operations are I/O-bound and should always be done asynchronously to avoid blocking the server thread. `ToListAsync()` and `FindAsync()` are asynchronous EF Core methods.
*   **`[HttpGet("{id}")]`**: The `{id}` is a route parameter. When a request comes to `/api/TodoItems/5`, the `5` is automatically mapped to the `id` parameter of the `GetTodoItem` method.
*   **`NotFound()`**: This is a helper method that returns a standard HTTP 404 response.

---

### Level 3: Creating and Updating Data (POST, PUT, DELETE)

**Goal:** Complete the CRUD (Create, Read, Update, Delete) functionality of the API.

*   **Task:** Add `POST`, `PUT`, and `DELETE` endpoints to the `TodoItemsController`.

***

**Solution:** Add the following methods to your `TodoItemsController.cs`.

```csharp
// Add these methods inside the TodoItemsController class

// POST: api/TodoItems
[HttpPost]
public async Task<ActionResult<TodoItem>> PostTodoItem(TodoItem todoItem)
{
    _context.TodoItems.Add(todoItem);
    await _context.SaveChangesAsync();

    // Return a 201 Created response with a Location header pointing to the new resource
    return CreatedAtAction(nameof(GetTodoItem), new { id = todoItem.Id }, todoItem);
}

// PUT: api/TodoItems/5
[HttpPut("{id}")]
public async Task<IActionResult> PutTodoItem(long id, TodoItem todoItem)
{
    if (id != todoItem.Id)
    {
        return BadRequest(); // IDs in URL and body must match
    }

    _context.Entry(todoItem).State = EntityState.Modified;

    try
    {
        await _context.SaveChangesAsync();
    }
    catch (DbUpdateConcurrencyException)
    {
        if (!_context.TodoItems.Any(e => e.Id == id))
        {
            return NotFound();
        }
        else
        {
            throw;
        }
    }

    return NoContent(); // Return 204 No Content on successful update
}

// DELETE: api/TodoItems/5
[HttpDelete("{id}")]
public async Task<IActionResult> DeleteTodoItem(long id)
{
    var todoItem = await _context.TodoItems.FindAsync(id);
    if (todoItem == null)
    {
        return NotFound();
    }

    _context.TodoItems.Remove(todoItem);
    await _context.SaveChangesAsync();

    return NoContent();
}
```

**Explanation:**
*   **`[HttpPost]`**: This method handles creating new resources. The `todoItem` is deserialized from the JSON request body.
*   **`CreatedAtAction(...)`**: This is a best-practice response for a `POST` request. It returns an HTTP 201 `Created` status. It also adds a `Location` header to the response, which contains the URL of the newly created item (e.g., `/api/TodoItems/3`).
*   **`[HttpPut("{id}")]`**: This method handles updating an existing resource. It's idempotent, meaning calling it multiple times with the same data should have the same result.
*   **`_context.Entry(todoItem).State = EntityState.Modified;`**: This tells EF Core to track the entity as "modified." When `SaveChangesAsync` is called, EF Core will generate an SQL `UPDATE` statement.
*   **`[HttpDelete("{id}")]`**: This method handles deleting a resource. We first find the item, and if it exists, we remove it from the context and save the changes.
*   **`NoContent()`**: A successful `PUT` or `DELETE` typically returns an HTTP 204 `No Content` response, indicating success without sending back a response body.
***