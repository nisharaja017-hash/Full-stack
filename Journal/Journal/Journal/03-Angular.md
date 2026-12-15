# Angular – Installation and Introduction

## 1. Introduction

Angular is an open-source web application framework developed and maintained by Google. It is used to build dynamic and single-page web applications.

Angular uses TypeScript as its primary programming language.

## 2. Features of Angular

- **Component-Based Architecture:** Applications are divided into reusable components.
- **Data Binding:** Connects application data with the user interface.
- **Dependency Injection:** Helps manage application dependencies.
- **Routing:** Allows navigation between different pages.
- **TypeScript Support:** Provides better code organization and error checking.

## 3. Installation of Angular

### Step 1: Install Node.js

Download Node.js from:

https://nodejs.org/

Verify installation:

```bash
node -v
npm -v
```

### Step 2: Install Angular CLI

Open the terminal and execute:

```bash
npm install -g @angular/cli
```

Angular CLI is a command-line tool used to create and manage Angular applications.

### Step 3: Verify Angular Installation

```bash
ng version
```

This command displays the installed Angular CLI version.

## 4. Creating an Angular Project

Execute the following command:

```bash
ng new my-angular-app
```

Choose CSS as the stylesheet format and complete the project setup.

### Step 5: Navigate to the Project Folder

```bash
cd my-angular-app
```

### Step 6: Run the Angular Application

```bash
ng serve --open
```

The application starts and opens in the browser.

Default local address:

http://localhost:4200

## 5. Basic Angular Concepts

### Components
Components are the basic building blocks of Angular applications. They control a part of the user interface.

### Modules
Modules help organize related application components and functionality. Modern Angular also supports standalone components.

### Data Binding
Data binding connects data between the component and the HTML template.

### Directives
Directives are used to modify the appearance or behavior of HTML elements.

### Services
Services are used to share data and implement reusable application logic.

## 6. Applications of Angular

- Developing single-page applications.
- Building dynamic websites.
- Creating enterprise web applications.
- Developing interactive user interfaces.
- Building scalable web applications.

## 7. Result

Successfully installed Angular CLI, created a new Angular project and executed the application in a web browser.
