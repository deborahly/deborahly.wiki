## Overview


## History
* 2013: React comes out, developed by Facebook as a solution to organize JavaScript code better

## Principles
* **Don’t touch the DOM. I’ll do it**: using only JavaScript we manipulate the DOM directly, by specifying each step the computer must take to accomplish the goal, therefore using an **imperative programming** approach; on the other hand, React offers a **declarative programming** approach to create web applications, where we only have to say how we want our page to look like, and it will take care of the DOM manipulation.

* **Build websites like Lego blocks**: React is structured around the concept of using small components (plain-old JavaScript functions), components inside components, and reusable components, even across different applications.

* **Unidirectional data flow**: React creates a virtual DOM, a JavaScript version of the DOM, which is the blueprint for React to modify the real DOM as we would like; but for changing de real DOM (the bottom of the flow), there must be a change in the state (in the upper levels of the flow); it is the indication that the UI needs to be re-rendered; that said, the unidirectional data flow principle means that the data always go one way, top-bottom (the last element to get the data is the real DOM), never the other way around, which makes easier to understand and to debug the code.

* **I’m just the UI, the rest is up to you**: the virtual DOM provided by React can be reused to make applications in other devices, since it only concerns the UI, regardless of what other technologies we use to create the whole app.

## Basics
* In addition to JavaScript, React uses JSX, a syntax extension to JavaScript (JavaScript with more functionalities), used to describe what the UI should look like, merging rendering logic with other UI logic; it looks like this: 
```javascript
const name = 'Malu';
const element = <h1>Hello, {name}</h1>;
```
* **react-dom** is the React library to build web applications, in comparison with react-native, for building mobile applications; other libraries exist focused on a given device/platform.
* React automatically integrates **webpack** (which compresses all source files into optimized distribution files) and **babbel** (which transcompiles all the code to a basic, more widely supported JavaScript version); that means that, when we call the *build* script, we leverage both webpack and babbel to ship our code.
* The *eject* command reveals files that React keep underneath the hood, if someone ever needs to change their configuration; in 99% of the cases though you will not need to change anything; so using this command should be avoided.


## Structure
* The App component encompasses our entire React application.
* React is all about components; we can think of components as self-contained pieces of code that return a visual UI representation, which will then return the actual intended HTML rendered on the page.
* Components can be written as **classes** or **functions**; both determines what and how we want our page to be rendered, with some slightly differences between them.

## Rendering
* React only updates the DOM when there is a **new object created** (updating an object will not ; we can create a new object from scratch using
	


