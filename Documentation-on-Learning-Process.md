The documentation and crash course is based off this [website](https://www.w3schools.com/react/default.asp).

## Introduction to HTML:
HTML stands for Hyper Text Markup Language, it is the standard markup language for creating Web pages. It is used to describe the structure of a web page and have elements that tell the browser how to display the content such as "this is a heading", "this is a paragraph", "this is a link" somewhat similar to the markdown and latex which are used to format text. (I guess which is why beautiful soup is a special package used to crawl through websites which are formatted in HTML or XML)

<img width="455" alt="image" src="https://github.com/user-attachments/assets/5cb50259-babd-4903-bbaf-8613c5c28096" />

Below is a visualization of an HTML page structure:

<img width="422" alt="image" src="https://github.com/user-attachments/assets/e8d41f67-43bd-4dcc-aca6-a12ba05e030b" />

## Introduction to CSS:
CSS stands for Cascading Style Sheets, it describes how HTML elements are to be displayed on screen, paper or in other media. It can control the layout of multiple web pages in once. CSS allows you to adjust the styling of HTML elements like `<body>, <h1>, and <p>`, so you can control the look and feel of the entire webpage in one place.

A HTML file will consist of both the HTML format containing what words are there and how they should be structured and also the CSS which affects the colors and the styles of the text.

<img width="421" alt="image" src="https://github.com/user-attachments/assets/2f3fafff-c5a8-47d4-a64a-b5e3bc450374" />

## Introduction to JavaScript:
JavaScript is the world's most popular programming language and it is used for Web development. It can update and change both HTML and CSS and also calculate, manipulate and validate data.

<img width="428" alt="image" src="https://github.com/user-attachments/assets/6370d2d7-f438-4539-aaa8-7435ff285325" />

I guess JavaScript handles the functionality and the backend of a website. When a button changes is text base on it's interactivity with the user, this is handled by JavaScript.

<img width="448" alt="image" src="https://github.com/user-attachments/assets/524d3088-5173-4afe-a202-e79b330a18e7" />

It has also the ability to change the value of the src(source) attribute of an image.

## Introduction to ReAct:
ReAct is a JavaScript library for building user interfaces, single-page applications and allows users to create reusable UI components. React.js also known as ReactJS is a tool used for building components. Instead of adjusting the Document Object Model (DOM) directly, it creates a virtual DOM, where it does all the necessary manipulations before making the changes in the browser DOM.

Another strength of React, is that it only changes what needs to be changed. It finds out what changes have been made and changes only what needs to be changed.

To use React in production, you need npm (Node Package Manager) which is included with Node.js or Next.js. npms is the default package manager for Node.js and it is used to install libraries/packages such as express (for backend), react (for frontend) and even axios (for making HTTP requests). It helps to manage project dependencies and run scripts such as starting the server or building the project.

### React Render HTML:
React's goal is in many ways to render HTML in a web page. The difference between rendering and displaying is that rendering dynamically generates and updates what is being shown while displaying only shows the static content of the page. The functions used by React to render HTML are `createRoot()` and `render()`.

#### `createRoot()` function
The function takes in one argument, an HTML element. The purpose of the function is to define the HTML element where a React component should be displayed.

#### `render()` function
The `render()` method is then called to define the React component that should be rendered.

Below is an example of how they are both used together to render.

```html
<!-- index.html -->
<div id="root"></div>
```

The DOM element of `<div>` is created with `id="root"`. This element can be accessed from the JavaSript through `document.getElementById('root')`, this allows JavaScript to edit, read, replace what is inside.

```javascript
// index.js or main.js (React entry point)
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App'; // Assume App is your main component

const container = document.getElementById('root'); // Retrieving the HTML element
const root = ReactDOM.createRoot(container); // Create the root
root.render(<p>Hello</p>) //Render the paragraph inside the HTML element targeted by the root.
```

### React JSX:
JSX stands for JavaScript XML. React makes it easier to write and manage HTML-like content using JSX, a syntax that lets you write HTML structures directly inside JavaScript.

This allows use to write HTML-like code (JSX) in the JavaScript Logic. You can use variables, logics, and components inside your "HTML"

```jsx
const name = "Joey";
const greeting = <h1>Hello, {name}!</h1>;
```

### React Components:
Components are independent and reusable bits of code. They are quite similar to JavaScript functions, but work in isolation and return HTML. There are two types of React components, Class Components and Function Components. (Older React code bases uses Class components)

#### Class Component
When creating a React component, the component's name **MUST start with an upper case letter**. The class component must also include the `extends React.Component` statement which creates an inheritance to React.Component, and gives your newly created component access to React.Component's functions. Lastly, the component requires a render() method, which returns HMTL.

The example below is a Class component called `car`

```javascript
class Car extends React.Component {
  render() {
    return <h2>Hi, I am a Car!</h2>;
  }
}
```

#### Function Component
The same can be achieved using a Function component instead. It also returns HTML, and behaves much the same as a Class component, but Function components can be written using much less code and are easier to understand.

```javascript
function Car() {
  return <h2>Hi, I am a Car!</h2>;
}
```

This only declares the Car function. To display its content on the page, a render must be created, and the function must be passed to that render.

```javascript
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Car />);
```

Components can be passed as `props`, which stands for properties and they act like function arguments.

```javascript
function Car(props) {
  return <h2>I am a {props.color} Car!</h2>;
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Car color="red"/>);
```

This allows the variable of red to be passed into the car function to be adjusted.

```javascript
import React from 'react';
import ReactDOM from 'react-dom/client';
import Car from './Car.js';

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Car />);
```

This line imports the Car function from another JavaScript file so it can be used as a component in this file. It is a good practice to store each component (function or class) in a separate JavaScript file to keep the code organized and modular.
 
### React Props:
Props are arguments passed into React components through HTML attributes. `props` stands for properties.

```javascript
function Car(props) {
  return <h2>I am a { props.brand.model }!</h2>;
}

function Garage() {
  const carInfo = { name: "Ford", model: "Mustang" };
  return (
    <>
      <h1>Who lives in my garage?</h1>
      <Car brand={ carInfo } />
    </>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Garage />);
```

The Garage function is called by React during rendering. Inside Garage, the Car component is used and passed a brand prop, which is an object containing two properties: name and model. In the Car function, only the model property of brand is used, so the final output displayed is:
"Who lives in my garage? I am a Mustang!"

### React Events:
React can perform actions based on user events, such as clicking of a button, a user changing/ modifying any value of the elements and even hovering the mouse over. React events are always written in **camelCase syntax**: for example `onClick` and event handlers are written inside curly braces such as `onClick={shoot}`.

```javascript
<button onClick={shoot}>Take the Shot!</button>
```

```javascript
<button onclick="shoot()">Take the Shot!</button>
```

Both uses the shoot function, but the first one is used in javascript where the function is passed as a reference, the second one is used within raw HTML and the function is a string of code that the browser runs when the event happens.

```javascript
function Football() {
  const shoot = (a, b) => {
    alert(b.type);
    /*
    'b' represents the React event that triggered the function,
    in this case the 'click' event
    */
  }

  return (
    <button onClick={(event) => shoot("Goal!", event)}>Take the shot!</button>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<Football />);
```

This runs the Football function, which triggers an alert whenever the button is clicked. The pass an argument to an event handler, an arrow function has to be used.

The function call shoot("Goal!", event) matches the function definition shoot(a, b), where "Goal!" is passed as a and event as b. The alert inside the shoot function is only executed when the button is clicked.

### React Conditionals:
It is possible to conditionally render components.

#### `if` and `ternary` operator

``` javascript
import React from 'react';

// Function components
function MissedGoal() {
  return <p>MISSED!</p>;
}

function MadeGoal() {
  return <h3>Goal!</h3>;
}

function Goal(props) {
  const isGoal = props.isGoal;
  
  return isGoal ? <MadeGoal /> : <MissedGoal />;

  if (isGoal) {
      return <MadeGoal/>;
    }
    return <MissedGoal/>;
}

// Main page component for Next.js
export default function Home() {
  return (
    <main className="p-6">
      <Goal isGoal={true} />
    </main>
  );
}
```

The functions are called depending on the binary attribute, isGoal is True or False. The syntax of the tenary operator is `condition ? doIfTrue : doIfFalse` which can be used instead of the if condition for this specific case.

#### Logical `&&` Operator

``` javascript
function Garage(props) {
  const cars = props.cars;
  return (
    <>
      <h1>Garage</h1>
      // condition for the statement after the && to render
      {cars.length > 0 &&
        <h2>
          You have {cars.length} cars in your garage.
        </h2>
      }
    </>
  );
}

const cars = ['Ford', 'BMW', 'Audi'];
```

For the `&&` operator, when the first part of the equation is true, the expression after `&&` will render.

### React Lists:

In React, you may render lists with some type of loop. The JavaScript map() array method is generally the preferred method.

``` JavaScript
function Car(props) {
  return <li>I am a { props.brand }</li>;
}

function Garage() {
  const cars = ['Ford', 'BMW', 'Audi'];
  return (
    <>
      <h1>Who lives in my garage?</h1>
      <ul>
        {cars.map((brand_of_car) => <Car brand={brand_of_car} />)}
      </ul>
    </>
  );
}
```

This map function maps every car name through the Car function. Keys allow React to keep track of elements, this allows it to know if an item is updated or removed, only then that item will be re-rendered instead of the entire list. Keys need to be unique and it is possible to use the array index as a key.

### React Forms:

A form can be added like any other element. The forms can be adjusted to handle the data when it changes value or get submitted. In HTML, the form data is usually handled by the DOM. However, in React, the form data is handled by the components. This means that the data that is handled by the componenets is stored in the component state. This can be controlled by adding event handles in the `onChange` attribute and even using a `useState` Hook to keep track of each inputs value

``` JavaScript
import React from 'react';
import { useState } from 'react';

function MyForm() {
  const [name, setName] = useState("");

  return (
    // div or an empty <>two elements</> has to be used to use two different elements (form and p1)
    <div>
    <form>
      <label>Enter your name:
        <input
          type="text" 
          value={name}
          onChange={(e) => setName(e.target.value)}
        />
      </label>
    </form>
    <p1>Hello {name}</p1>
    </div>
  )
}  

// Main page component for Next.js
export default function Home() {
  return (
    <main className="p-6">
      <MyForm />
    </main>
  );
}
```

Using `setName(e.target.value)` allows the value typed into the input field to be stored in a state variable (name).
This value can then be used and displayed immediately within the same function component, such as in a greeting message right below the input.

### React Router:

Create React Router App does not include page routing, therefore React Router is the most popular solution. Within the folder structure, to create an application with multiple page routes, within the `src` folder, there has to be another folder named `pages` with several files:

```
/src
  ├── index.js        ← entry point, calls root.render(<App />)
  ├── App.js          ← defines the <App /> component and routing
  └── /pages
       ├── Layout.js
       ├── Home.js
       ├── Blogs.js
       ├── Contact.js
       └── NoPage.js
```

The index.js will act as an entry point and it's the file that gets run first when React starts. This then allows the users to navigate to the different pages. 

![image](https://github.com/user-attachments/assets/ff2bf03f-0831-4d30-affa-2c4b8b698f03)


### Styling React Using CSS:

There are many ways to style React with CSS, the three common ways are: Inline styling, CSS stylesheets and CSS Modules.

#### Inline Styling

To style an element with the inline style attribute, the value must be a JavaScript object. 

`<h1 style={{color: "red"}}>Hello Style!</h1>` or
`<h1 style={{backgroundColor: "lightblue"}}>Hello Style!</h1>` or if a style is declared

``` JavaScript
const Header = () => {
  const myStyle = {
    color: "white",
    backgroundColor: "DodgerBlue",
    padding: "10px",
    fontFamily: "Sans-Serif"
  };
  return (
    <>
      <h1 style={myStyle}>Hello Style!</h1>
      <p>Add a little style!</p>
    </>
  );
}
```

#### CSS Stylesheet

This involves saving the CSS styling in a separate file with the .css extension and importing it into the application.

Within the css file:
``` Css
body {
  background-color: #282c34;
  color: white;
  padding: 40px;
  font-family: Sans-Serif;
  text-align: center;
}
```

Within the main index.js file:

``` javascript
import './App.css';
```

#### CSS Modules

CSS modules are convenient for components that are placed in separate files. Create a CSS module with the `.module.css` extension, example:` my-style.module.css.`


``` css
.bigblue {
  color: DodgerBlue;
  padding: 40px;
  font-family: Sans-Serif;
  text-align: center;
}
```

Import the stylesheet in your JavaScript code:

``` javascript
import styles from './my-style.module.css'; 

const Car = () => {
  return <h1 className={styles.bigblue}>Hello Car!</h1>;
}

export default Car;
```

CSS Modules are scoped while CSS stylesheets are global. This allows the customization of each component to be more specific with the styling

## Introduction to React Hooks

React Hooks allow function components to have access to state and other React features, therefore class components are generally no longer needed. It allows users to "hook" into React features such as a state and lifecycle methods. An example of a hook is a `useState` Hook to keep track of the application state. (A state generally refers to application data or properties that needs to be tracked). 

The general 3 rules for Hooks are : Hooks can only be called inside React function components, Hooks can only be called at the top level of a component and Hooks cannot be conditional. The different types of hooks and their functionalities will be covered in the further section below.

### React useState Hook

This hook allows us to track state in a function component. To use the `useState` Hook, we first need to `import` it into our component. The hook accepts an initial state and returns two values: The current state and a function that updates the state.

``` JavaScript
import { useState } from "react";

function FavoriteColor() {
  const [color, setColor] = useState("");
}
```

This means that `color `is a variable that holds the current state value and the second variable, `setColor` is a function used to update the state. Lastly, the initial state is set to be an empty string by using `useState("")`

`const [color, setColor] = useState("green");`

This would mean then, that the variable `color` contains the string "green". The variable can be viewed by using `<h1>My favorite color is {color}</h1>`

``` JavaScript
// Using Next.js to render this page on the client-side
'use client';

// Importing React's useState hook
import { useState } from 'react';

export default function Home() {
  
  const [query, setQuery] = useState("");

 return (
    <div>
      <h1>Search for Books</h1>

      <input
        type="text"
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search for books here..."
      />

      <p>You searched: {query}</p>
    </div>
  );
}
```
![image](https://github.com/user-attachments/assets/22e4ed00-30c7-4ab8-ab6b-3b752bb8826e)

The query state variable constantly changes and constantly displays whenever the text is adjusted in the search box. (The value updates dynamically as you type, because the `onChange` event triggers the `setQuery()` on every keystroke. This causes React to re-render the component immediately, and therefore seeing the updated value live, without needing to press Enter or submit a form.)

The `useState` Hook can be used to keep track of strings, numbers, booleans, arrays, objects and any combination of these. A single object having multiple properties(attribute) is also possible.

``` JavaScript
function Car() {
  const [car, setCar] = useState({
    brand: "Ford",
    model: "Mustang",
    year: "1964",
    color: "red"
  });

  return (
    <>
      <h1>My {car.brand}</h1>
      <p>
        It is a {car.color} {car.model} from {car.year}.
      </p>
    </>
  )
}
```

The spread operator `...` can be used to retain the other properties of the object `return { ...previousState, color: "blue" }`

### React useEffect Hook

The `useEffect` Hook allows you to perform side effect in your components such as fetching data, directly updating the DOM and timers. It accepts two arguments `useEffect(<function>, <dependency>)`, the second argument is optional.

When there is no dependency passed, the counter will run infinitely because it is always rendering:
``` JavaScript
useEffect(() => {
  //Runs on every render
});
```

However, when there is an empty array used as the dependency the rendered will be only counted as one:
``` JavaScript
useEffect(() => {
  //Runs on every render
}, []);
```

Having the dependency not run continuously allows the Effect hook to be used meaningfully. An example of it, is to increment the counter effect whenever the button is clicked upon.

![image](https://github.com/user-attachments/assets/c629306b-a06f-4381-883d-e35bab0c42a6)

Although `count * 2` can replace the `useEffect` hook for simple display purposes, using `useEffect` is more applicable when the calculation variable is needed elsewhere. This is because state variables like `calculation` cannot be reassigned directly after declaration and must be updated using their setter functions.


