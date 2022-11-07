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
* More on React rendering: [A (Mostly) Complete Guide to React Rendering Behavior](https://blog.isquaredsoftware.com/2020/05/blogged-answers-a-mostly-complete-guide-to-react-rendering-behavior/), [The future of rendering in React](https://prateeksurana.me/blog/future-of-rendering-in-react/)

## Structure
* React is all about components; we can think of components as self-contained pieces of code that return a visual UI representation, which will then return the actual intended HTML rendered on the page.
* We can think about the components organized in a tree-like structure, where on the top we have the App component, and on the second level, the different routers of the app, so on and so forth; the components are executed top-down, from parent to children.
* For components to be reusable, they have to be as generalized as possible; for achieving this, we want to create components that have ideally a single responsibility.
* A component can never return two or more sibling HTML elements, so it is constrained to one single HTML element in the first-level. When we need to create that element only to encapsulate others, we can utilize the Fragment tag; example [here](https://github.com/deborahly/e-commerce/blob/06d1cb36a85f93b52260a7717183374f21c6a884/src/routes/categories-preview/categories-preview.component.tsx#L17-L29).
* When we encapsulate a component in another component, the variables of the parent component will be accessible by the child component.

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

## Data flow
* Data is transferred between components by props.
* In the components tree structure, when we need to pass a data from one branch to another, the only way to do it is by passing the data firstly to the closest common parent of the two branches; a data cannot flow from a sibling to another sibling.
* *Prop drilling* is the situation where, in order to pass the data to a component that needs it, we have to pass it through every component along the way that only serves as traffic points.
* The appropriate way for avoiding the prop drilling is to set the data in an external storage, from which any component in the app could request the data directly, and we do this by creating something called context, using React Context API.
* A **context** is a component that wraps up other components, in order to make it possible for them to access a certain data; we can also think of contexts as storage places.
* Contexts have two aspects: one is the actual storage aspect (the literal context), the other is the component aspect or the provider, that will wrap around all the components that need the data stored in our literal context.
* Any component that is listening to the context data will get executed when this data is changed, since this change possibly reflects on the UI display; however, the real DOM might not change at all; that is because comparing the virtual DOM with the real DOM, if React sees nothing really changed in terms of UI display, the real DOM does not get re-rendered.
* An *async stream* is a sequence of events of the same kind, with which we can interact using *listeners*.
* A **listener** contains:
    * **next**: (nextVal) => {do something with val}
    * **error**: (error) => {do something with error}
    * **complete**: () => {do something when finished}

## State management
* We can use setState() to update a state value; but we can also use something called *reducer*.
* A **reducer** is an object that accepts two things, an action and the current state of the application, and return a new updated instance of the state.
* We take out the most from using reducers when one update aims to modify multiple readable values inside of the state; a reducer returns an object with all the values modified in one shot; without using a reducer, we have to use multiple useEffect() hooks to achieve the same result.
* With contexts we don’t have to wrap the entire application, but give data access only to some components in the application; although this might look more efficient, with larger applications it is better, more comprehensible to have a single global source of data for all components in an application.
### Redux
* **Redux Store** is a global state management with a different data flow, compared to using contexts; with contexts, first of all we can have multiple contexts co-existing (multiple sources of data), and secondly each component sends their action to a reducer independently, also receiving the new state back independently of one another; with Redux, the actions are dispatched together to all reducers; which update their state value (when applicable) and pass them to be consolidated in the Root Reducer; the new global state is then passed from the Root Reducer to all the components in a single event.  
* Once we decide which strategy to use (Redux or Context API), we cannot mix both in the same app, because it will harm the comprehension of how the data is stored and managed and undermine the concept of “single source of truth”, on which Redux is based.
* In Redux, **middlewares** are library helpers that run before an action hits the reducer; so, whenever you dispatch an action, before the action hits the reducer, it hits the middleware first.
* A **selector function** is a function that will get back what you want from the Redux store; we utilize *useSelector()* to use and observe a selector; every time the Root Reducer returns a new object, the selector will get triggered; example [here](https://github.com/deborahly/e-commerce/blob/06d1cb36a85f93b52260a7717183374f21c6a884/src/components/cart-icon/cart-icon.component.tsx#L8-L21).
* **useSelector()** is a hook (it is hooked to the Redux store) that you pass a selector function, essentially a function that extracts what we want from the store; this selector function on its turn takes the entire state and returns the specific value that we want, possibly after applying some filters; example below:
```javascript
const currentUser = useSelector((state) => state.user.currentUser);
``` 
* There is an inefficiency in the fact that selectors are triggered every time the Root Reducer is updated, even when the values the selectors observe don’t change at all; a way to go around this inefficiency and run the selectors only when needed is by using the **Reselect** library, like [this](https://github.com/deborahly/e-commerce/blob/06d1cb36a85f93b52260a7717183374f21c6a884/src/store/cart/cart.selectors.ts#L9-L12).
* **Redux-Thunk** is a middleware that receives a function instead of an action (an object with a type and a payload), then fires a dispatch; the idea behind Redux-Thunk is to abstract some steps of the code, specially async functions coordination.
* **Redux-Saga** is a side effect state management middleware library just like Redux-Thunk, except it allows more patterns (also it is more complex) and receives the action after it reaches the reducers (contrary to the typical middlewares), which means a saga will receive the state after it was updated by the reducers; a saga will pass the action to other sagas, which will pass the action to other middlewares, which will pass the action to the reducers again.
* We have to choose only one side effect library; so Redux-Thunk and Redux-Saga cannot co-exist in a project.

## Routes
* We create route components separately to organize our routes.
* Nesting routes:
    * In order to render the nested route, the browser URL must match the nesting and the nested components paths.
    * The nesting component will be rendered, along with the nested component.
    * The nesting component must define where the nested component will be rendered.
    * The components that are rendered more often should parent the ones that appear fewer times.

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
### useCallback()
* We can memoize a function using *useCallback()*, so it is only reinitialized when something has changed (otherwise it will reinitialize every time React renders the component); example [here](https://github.com/deborahly/e-commerce/blob/06d1cb36a85f93b52260a7717183374f21c6a884/src/components/cart-dropdown/cart-dropdown.component.tsx#L19-L21).
### useMemo()
* We can memoize the return value of a function using useMemo().

## Styled-components
* With the **styled-components** library, we can:
    * Re-utilize the styles for a different HTML element.
    * Reference one styled-component in another; however, there is no hoisting; the styled-component that is being referenced has to be declared before the styled-component that is referencing.
    * Pass props to the styled-component, just the way we do with regular components.
    * Separate nested styles, or keep them nested; it all depends on the styling strategy.

## Best practices
* It is best to keep the frontend code and the external servers code separately; this way, whenever the external servers configuration change, we can easily make the necessary adjustments only in one place (in its own util file, for example). 
* If we have components that rely on fetch requests, we need to put some kind of safeguard in them, so that we only render the components if the data from the fetch request actually returns; example below:
```javascript
return (
    <div className='category-container'>
        {products &&
            products.map(product => (
              <ProductCard key={product.id} product={product} />
        ))}
    </div>
);
```
* When we have an async function inside useEffect(), we have to await for its promise, but we don't wanna transform the useEffect() callback into an async function itself; instead, we create an async function inside the callback to wrap any other async function we need to execute, like below:
```javascript
useEffect(() => {
    const getCategoriesMap = async () => {
        const categoriesMap = await getCategoriesAndDocuments();
        setCategoriesMap(categoriesMap);
    };
 
    getCategoriesMap();
  }, []);

```

## Tricks
* To transform an asset into a component, do [this](https://github.com/deborahly/e-commerce/blob/06d1cb36a85f93b52260a7717183374f21c6a884/src/components/cart-icon/cart-icon.component.tsx#L4).
* To define a parameter inside a path, we use a semicolon and the parameter name, like [this](https://github.com/deborahly/e-commerce/blob/06d1cb36a85f93b52260a7717183374f21c6a884/src/routes/shop/shop.component.tsx#L21).
* When deploying with Netlify, the initial configuration does not know what to return when a route other than */* is being requested to the server, so the page crashes; with SPA, we need then to determine that Netlify web server must always return *index.html* on the file *_redirects*.
* Performance optimization: do it only when you see a performance problem; many processes are already optimized by React under the hood.
* We can memoize the last rendered result of a component using **React.memo**, if your component renders the same result given the same props, resulting in a performance boost; React will skip rendering the component, and reuse the last rendered result; example [here](https://github.com/deborahly/e-commerce/blob/06d1cb36a85f93b52260a7717183374f21c6a884/src/components/checkout-item/checkout-item.component.tsx#L25).

## Auxiliary libraries
* **Paint Flashing** is a tool to visualize where React is reflowing (re-rendering).
* **React Router** is a tool to control our routing.
* **Firebase** is a library to host database.
    * Firebase data hierarchy: *collection* (folder) → *document* (essentially JSON objects) → *data*.
* **Stripe** is one of the most popular internet payment services today; however, it only accepts payment requests from a backend environment. 

## Glossary
* **Unmounting** means taking something out of the page.
* **Pure function** means a function that always returns the same thing, given the same arguments; when the function depends on external variables that may change, it is not considered pure; also, it does not produce side effects, actions that change any variable outside of it.
* **Memoization** is the process where we cache the previous value returned by a pure function, so that if the function input has not changed, the application returns back the same output without running unnecessary code.
* **Middleware**, in the Redux library, is a function that receives the actions dispatched by the components, performs some action, then calls *next()* to pass on the actions to the reducers; when we have more than one middleware in the Redux structure, the actions will pass from one middleware to another, until the last middleware, before reaching the reducers; middlewares are curry functions that receive, respectively, the store, the next method and the action; example below:
```javascript
const loggerMiddleware = store => next => action => {
  if (!action.type) {
    return next(action);
  }
 
  console.log('type: ', action.type);
  console.log('payload: ', action.payload);
  console.log('currentState: ', store.getState());

  next(action);

  console.log('next state: ', store.getState());
};
```
* **Generator function** is a function that resembles Async/Await, in the sense that the code is paused whenever it encounters the *yield* keyword, and it only executes after we call *next()*.
* **Serverless functions** live in the cloud and perform a punctual backend-type action before disappearing.
* **Clouds** are IT environments that abstract, pool, and share scalable resources across a network; clouds enable cloud computing, which is the act of running workloads within a cloud environment; clouds are a type of PaaS (Platform-as-a-Service), because hardware and an application software platform are provided by another party.
 