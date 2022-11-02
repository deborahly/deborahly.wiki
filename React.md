## Overview

## History
* 2013: React comes out, developed by Facebook as a solution to organize JavaScript code better.

## Principles
* **Don’t touch the DOM. I’ll do it**: using only JavaScript we manipulate the DOM directly, by specifying each step the computer must take to accomplish the goal, therefore using an **imperative programming** approach; on the other hand, React offers a **declarative programming** approach to create web applications, where we only have to say how we want our page to look like, and it will take care of the DOM manipulation.

* **Build websites like Lego blocks**: React is structured around the concept of using small components (plain-old JavaScript functions), components inside components, and reusable components, even across different applications.

* **Unidirectional data flow**: React creates a virtual DOM, a JavaScript version of the DOM, which is the blueprint for React to modify the real DOM as we would like; but for changing de real DOM (the bottom of the flow), there must be a change in the state (in the upper levels of the flow); it is the indication that the UI needs to be re-rendered; that said, the unidirectional data flow principle means that the data always go one way, top-bottom (the last element to get the data is the real DOM), never the other way around, which makes easier to understand and to debug the code.

* **I’m just the UI, the rest is up to you**: the virtual DOM provided by React can be reused to make applications in other devices, since it only concerns the UI, regardless of what other technologies we use to create the whole app.

## Basics
* In addition to JavaScript, React uses JSX, a syntax extension to JavaScript (JavaScript with more functionalities), used to describe what the UI should look like, merging rendering logic with other UI logic; it looks like this: 
```javascript
const name = 'Malu';
const element = <h1>Hello, {name}</h1>
```
* **react-dom** is the React library to build web applications, in comparison with react-native, for building mobile applications; other libraries exist focused on a given device/platform.
* React automatically integrates **webpack** (which compresses all source files into optimized distribution files) and **babbel** (which transcompiles all the code to a basic, more widely supported JavaScript version); that means that, when we call the *build* script, we leverage both webpack and babbel to ship our code.
* The *eject* command reveals files that React keep underneath the hood, if someone ever needs to change their configuration; in 99% of the cases though you will not need to change anything; so using this command should be avoided.
* It is common in the industry to separate the CSS files by component; however, in the end, the CSS files we import individually in each of our components will be accessible through out the entire application, once bundled by React; the only reason we import a separated CSS file in the component is more so for us, the developers.

## Rendering logic
* React only updates the DOM when there is a **new object created** (updating an object will not cause the same effect); using *setState()*, for example, creates a new object for the local state.
* React runs the entire functional component every time there is the need to re-render the UI, usually by checking if the setState() function was called passing a new value to a state. 
* Some functions are recommended to be called just after a component is rendered on the page, such as functions to make an API request; using class components, we can define those functions inside the built-in method *componentDidMount()*, invoked immediately after a component is mounted (inserted into the tree).
* Making a DOM modification (reflow) is considered very computationally expensive; to mitigate this cost, React generates the virtual DOM, where changes can be made way more effortlessly; once React sees there is a difference between the virtual DOM snapshot (the reflection of the real DOM) and the virtual DOM copy (where changes are applicable), it will apply these differences in the real DOM.

* When we use fetch to make requests to an API, it will always return a different array in memory; so, after each fetch return, the component will be re-rendered, the fetch request will be sent out again, and the application will be stuck in a loop; to avoid this situation, we encapsulate the fetch function using the *useEffect()* hook.
* From React v.18 on, strict mode is doubling the rendering, to gain in precision. 


## Structure
* React is all about components; we can think of components as self-contained pieces of code that return a visual UI representation, which will then return the actual intended HTML rendered on the page.
* The components, when connected, create a tree-like structure, and they are executed top-down, from parent to children.
* For components to be reusable, they have to be as generalized as possible; for achieving this, we want to create components that have ideally a single responsibility.
* A component can never return two or more sibling HTML elements, it is constrained to one single parent HTML element.
* Components can be written as **classes** or **functions**; both determines what and how we want our page to be rendered, with some slightly differences between them.
### Class components
* We can pass **props** to a class component; a prop is a key-value pair that we can access by writing *this.props*.
* Whenever the props change, the component will be re-rendered.
* When we don’t write the *constructor()*, React runs it under the hood.
* Class components rendering cycle:
    * constructor()
    * render() 
    * componentDidMount()
    * render() (if *componentDidMount()* fetched API data, or the state is re-created in any way)

![Rendering lifecycle](https://i1.wp.com/programmingwithmosh.com/wp-content/uploads/2018/10/Screen-Shot-2018-10-31-at-1.44.28-PM.png?ssl=1)

### Functional components
* Functional components do not have *componentDidMount*, *componentDidUpdate* or *componentWillUnmount*, but they do follow the same rendering lifecycle of **mounting, updating and unmounting**.
* A functional component takes props as the first argument and returns a JSX piece of code; and like any regular function, it is executed from top to bottom.

 



## JXS
* All HTML elements should have a unique key property, like the ID of the data we are putting inside the element; this key is used by the framework to optimize the UI rendering.

## Hooks
### useState()
* *useState()* gives us the ability to encapsulate local state in a functional component; each useState() hook gives us one state value and one function to set this value (setState()); so if we need multiple state values, we need multiple hooks to encapsulate them; example [here](https://github.com/deborahly/e-commerce/blob/06d1cb36a85f93b52260a7717183374f21c6a884/src/routes/category/category.component.tsx#L25).
### setState()
* *setState()* shallow merges the state with an update; this means React will change the state only for the keys we are updating, in a completely new object.
* *setState()* will update a given key to any value we pass on, regardless of type; therefore, if we don’t want this behavior, we have to make sure to pass a value of the same type we have in the current state.
* Being an async function, we can also set a callback as the function second parameter:
```javascript
setState(updater[, callback])
```
### useEffect()
* The callback function inside *useEffect()* will only be called if a dependency changed; if we leave the dependencies empty, the callback function will only be called once; example [here](https://github.com/deborahly/monster-database/blob/43a3d3e8aaae124b992605ad1b141ef763ba9dae/src/App.tsx#L23-L31).


### Libraries

### Glossary
* *Unmounting* means taking something out of the page.
* **Pure function** means a function that always returns the same thing, given the same arguments; when the function depends on external variables that may change, it is not considered pure; also, it does not produce side effects, actions that change any variable outside of it.

