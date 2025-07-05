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