# React.js – Installation and Introduction

## 1. Introduction

React.js is an open-source JavaScript library developed by Meta (formerly Facebook). It is used to build interactive and dynamic user interfaces, especially for single-page applications.

React allows developers to create reusable UI components.

## 2. Features of React.js

- **Component-Based Architecture:** Divides the user interface into reusable components.
- **Virtual DOM:** Helps update the user interface efficiently.
- **JSX:** Allows writing HTML-like syntax inside JavaScript.
- **Reusable Components:** Components can be reused in different parts of an application.
- **One-Way Data Binding:** Data flows from parent components to child components through props.

## 3. Installation of React.js

### Step 1: Install Node.js

Download Node.js from:

https://nodejs.org/

Verify the installation:

```bash
node -v
npm -v
```

### Step 2: Create a React Project Using Vite

Open the terminal and execute:

```bash
npm create vite@latest my-react-app -- --template react
```

Vite is a frontend build tool used to create and run React applications.

### Step 3: Navigate to the Project Folder

```bash
cd my-react-app
```

### Step 4: Install Dependencies

```bash
npm install
```

This command installs the required packages for the React project.

### Step 5: Start the Development Server

```bash
npm run dev
```

The terminal displays a local development URL.

Usually:

http://localhost:5173

Open this URL in the browser to view the React application.

## 4. Basic React Program

Open the `src` folder and edit `App.jsx`.

```jsx
function App() {
  return (
    <h1>Welcome to React.js</h1>
  );
}

export default App;
```

## 5. Important React Concepts

### Components
Components are independent and reusable parts of a user interface.

### JSX
JSX is a syntax extension that allows developers to write HTML-like code in JavaScript.

### Props
Props are used to pass data from one component to another.

### State
State is used to store and manage data within a component.

### Hooks
Hooks allow functional components to use React features such as state and lifecycle-related functionality.

## 6. Applications of React.js

- Developing interactive websites.
- Building single-page applications.
- Creating reusable user interfaces.
- Developing dynamic web applications.
- Building frontend applications.

## 7. Result

Successfully created a React application using Vite, installed the required dependencies and executed the application in a web browser.
