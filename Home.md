# Getting Started with React JS

## Basic Topics

### Introduction

- React.js is a JavaScript library for building user interfaces, developed by Facebook.
- It enables the creation of reusable UI components, emphasizing efficiency through its virtual DOM.

### React.js in Frontend Development

- Commonly used for building single-page applications (SPAs).
- Facilitates the development of interactive and dynamic user interfaces.
- Can be integrated with other libraries and frameworks.

### Prerequisites

To start learning React JS, you need:

- Knowledge of JavaScript (ES6+).
- Understanding of HTML and CSS, along with basic knowledge of Tailwind and Bootstrap.

### Setting Up the Development Environment

1. Install Node.js:
   - A runtime environment for executing JavaScript on the server side.
2. Install npm (Node Package Manager):
   - Used to manage project dependencies.
3. Create React App for quick project setup:
   - Command-line tool that abstracts build configuration.
   - Streamlines the development setup process.
4. Folder structure explanation:
   - Understand key folders: `src`, `public`, `node_modules`.
   - Explore files like `index.html`, `index.js`, and `App.js`.
   - Know where to place components, assets, and other project files.

## Understanding Components

### What are components?

- Reusable, self-contained building blocks of a React application.
- Can be functional or class-based, encapsulating UI and behavior.

### Functional vs Class components

- Functional components are simpler and stateless.
- Class components have a state and lifecycle methods.

### JSX (JavaScript XML) syntax

- Syntax extension for JavaScript, used with React to describe UI.
- Looks similar to XML/HTML but ultimately gets transpiled to JavaScript.

## Props and State

### Passing data with props

- Props (short for properties) allow passing data from parent to child components.
- Immutable and used for one-way communication.

### Managing component state

- State enables a component to keep track of data that may change over time.
- `setState` is used to update the state, triggering a re-render.

### Stateful vs Stateless components

- Stateful components manage state and have a render method.
- Stateless components receive and display data but don't manage state.

## Component Lifecycle

- **Mounting, Updating, and Unmounting phases:**
  - Mounting: Component is being created and inserted into the DOM.
  - Updating: Component is being re-rendered as a result of changes.
  - Unmounting: Component is being removed from the DOM.
- **Lifecycle methods:**
  - `componentDidMount`, `componentDidUpdate`, `componentWillUnmount`, etc.
  - Understand when to use each lifecycle method.

## Handling Events

### Event handling in React

- React uses synthetic events to handle browser events consistently.
- Events are camelCase (e.g., `onClick`, `onChange`).

### Binding event handlers

- Bind methods in the constructor or using arrow functions.
- Importance of binding to the correct instance.

## Conditional Rendering

- Using conditional statements in JSX:
  - Use if statements or ternary operators to conditionally render content.
  - Keep JSX clean and readable.
- Ternary operators for conditional rendering:
  - A concise way to conditionally render elements.
  - Example use cases in React components.

## Lists and Keys

- Rendering lists of data:
  - Use the `map` function to render dynamic lists of elements.
  - Dynamically create components based on data.
- Importance of keys in React:
  - Help React identify which items have changed, added, or removed.
  - Keys should be unique among siblings but can be repeated across different arrays.

## Forms in React

- Controlled components:
  - Form elements whose value is controlled by React state.
  - Update state on user input to keep form and state in sync.
- Form submissions and handling:
  - Handle form submissions and prevent default behavior.
  - Use state to manage form input values.

## React Router

### Introduction to client-side routing

- React Router enables navigation without full page reloads.
- Utilize components like `BrowserRouter`, `Route`, and `Link`.
- Set up and use React Router:
  - Install and configure React Router.
  - Define routes and navigate between them.

## Hooks

### Introduction to Hooks

- Hooks (e.g., `useState`, `useEffect`) are functions that enable the use of state and lifecycle features in functional components.

### Custom hooks

- Create custom hooks to share logic between components.
- Keep logic encapsulated and reusable.

## Error Boundaries

### Handling errors in React applications

- Understand where errors can occur in a React application.
- Default React error boundary behavior.

### Using Error Boundaries

- Create error boundaries with `componentDidCatch`.
- Display a fallback UI when an error occurs.

# Advanced Topics

## Networking and API Calls

- **Fetching data from an API:**
  - Learn Fetch and Axios for calling API.
  - Create a master function for API calls.
  - Handle responses and errors.
  - Handle errors and notify the user.

## State Management with Redux

### Overview of Redux

- Redux is a state management library for JavaScript applications.
- Centralized state store for predictable state management.

### Actions, Reducers, and Store

- Actions represent events in the application.
- Reducers specify how the application's state changes in response to actions.
- Store holds the state of the application.

### Connecting React with Redux

- Use `react-redux` to connect React components with the Redux store.
- Utilize `Provider` component and `connect` function.

## Context API

### Global state management using Context

- Context provides a way to pass data through the component tree without manually passing props.
- Reducing prop drilling in deeply nested components.

### Creating and consuming a context

- Create a context with `createContext`.
- Consume context using `useContext` and `Context.Provider`.

## Best Practices and Performance Optimization

- Code splitting:
  - Split code into smaller chunks to improve application performance.
  - Use dynamic imports and `React.lazy` for code splitting.
- Memoization and performance tips:
  - Use memoization techniques with `React.memo`.
  - Tips for optimizing rendering performance.
- Best practices for clean and maintainable code:
  - Consistent coding conventions.
  - Modularizing components and functions.
  - Code readability and documentation.

## Deployment

- Build the project for deployment using the command `npm run build` in the terminal.
- After creating the build, it is ready to deploy.

## Troubleshooting and Common Pitfalls

- Debugging React applications:
  - Utilize browser developer tools.
  - Use debugging tools provided by React.
- Common mistakes and how to avoid them:
  - Identify and address common issues faced by React developers.
  - Learn from mistakes to improve coding practices.

## Extra Tips

### Next Steps and Resources

- Further learning resources

- * Online documentation, tutorials, and guides.
- * Courses and certifications for advancing React skills.
- * Recommended books, blogs, and online courses:
  - Curated list of resources for deepening knowledge.

### Useful Libraries and Tools

- List of popular React JS libraries.
- In React JS, lots of useful libraries are available to learn from.
- Tools for development, debugging, and testing.

### Conclusion

- Summarize key takeaways.
- Encourage contributors to explore further or contribute to the wiki.
