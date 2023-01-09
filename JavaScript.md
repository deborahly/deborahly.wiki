# JavaScript characteristics:
* High level: we do not have to deal with memory requirements and other hardware needs, the language is more abstract; the downside side is that it will never be as fast and optimized as low level languages, such as C

* Prototype-based object-oriented: almost everything in JavaScript is an object, except for primitive values; we create them from blueprints (prototypes), which contains all the in-built methods; for example, the arrays we create in JavaScript inherit from the array prototype

* Multi-paradigm: a paradigm is an approach for structuring code, in terms of style and technique; JavaScript comprehends procedural programming, object-oriented programming and functional programming

* Interpreted or just-in-time compiled: the computer processor only reads 0s and 1s (machine code, as opposed to human-readable code), so eventually our code must be converted to machine code, either by compilation or interpretation; JS engine mixes compiling and interpreting, a method called just-in-time compilation

* Dynamic (dynamically-typed language): it means that data types become known at runtime, and are automatically changed as we reassign the variables

* Single-threaded: JavaScript runs in one single thread (a set of instructions that is executed on the computer CPU), which means it can only do one thing at a time

* Garbage-collected: we do not have to clean the computer memory, there is an algorithm inside the language that does that for us

# JavaScript possesses:

* First-class functions: it means functions are treated as variables, allowing to pass them into other functions, or return them from functions

* Non-blocking event loop concurrency model: in order to prevent a thread block, JavaScript uses event loops, executing long-running tasks in the “background”, and putting them back in the main thread once they are resolved



# The Model-View-Controller Architecture
*  Model: handles the business logic, the state, the HTTP library, and every other communication with the web (or back-end code)
* Controller: handles the application logic, which means it responds to UI events, dispatching tasks to Model and View (it is the bridge between them)
* View: handles the presentation logic; it is the one communicating with the user


