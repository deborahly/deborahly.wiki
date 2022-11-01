### History
* 2013: React comes out, developed by Facebook as a solution to organize JavaScript code better

### Principles
* **Don’t touch the DOM. I’ll do it**: using only JavaScript we manipulate the DOM directly, by specifying each step the computer must take to accomplish the goal, therefore using an **imperative programming** approach; on the other hand, React offers a **declarative programming** approach to create web applications, where we only have to say how we want our page to look like, and it will take care of the DOM manipulation.

* **Build websites like Lego blocks**: React is structured around the concept of using small components (plain-old JavaScript functions), components inside components, and reusable components, even across different applications.

* **Unidirectional data flow**: React creates a virtual DOM, a JavaScript version of the DOM, which is the blueprint for React to modify the real DOM as we would like; but for changing de real DOM (the bottom of the flow), there must be a change in the state (in the upper levels of the flow); it is the indication that the UI needs to be re-rendered; that said, the unidirectional data flow principle means that the data always go one way, top-bottom (the last element to get the data is the real DOM), never the other way around, which makes easier to understand and to debug the code.

* **I’m just the UI, the rest is up to you**: the virtual DOM provided by React can be reused to make applications in other devices, since it only concerns the UI, regardless of what other technologies we use to create the whole app.

### Basics
* **react-dom** is the React library to build web applications, in comparison with react-native, for building mobile applications; other libraries exist focused on a given device/platform
* **webpack** (compiles all source files into optimized distribution files) and babbel (compiles to a basic JS version, in order for the code to be supported by all browsers) are libraries automatically integrated in React; when we call the build script, we leverage both webpack and babbel to ship our code

