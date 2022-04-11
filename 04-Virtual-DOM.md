The virtual DOM (VDOM) is a programming concept where "virtual" representation of a UI is kept in memory and synced with the "real" DOM by a library such as ReactDOM.

## DOM
* DOM Stands for Document Object Model
* Structural representation of all nodes in the HTML document.
* DOM represents the UI of your application.
* DOM manipulation is required to dynamically change the content of web page.
* DOM can be manipulated by Java script
* The dom manipulation is faster as it has a tree structure
* However once the DOM is manipulated the entire dom tree needs to be re-rendered and that's really slow.
* Frequent DOM manipulation is slower.


## Virtual DOM
* Virtual representation of the real DOM in memory.
* React updates the state changes in virtual DOM first and then it syncs with real DOM
* React never updates the real DOM, whenever there's a state change, it changes in the virtual DOM
* Then the virtual DOM is compared against the real DOM to check which node is changed and then it renders that only
* The process of checking the difference between the new VDOM tree and the old VDOM tree is called "diffing"
* The diffing is accomplished by The diffing algorithm.
* React updates only the changed node in DOM so its much faster.
* Virtual DOM is synced with the real DOM using ReactDOM and the process is called `Reconciliation`
* React maintains keys to keep track of the changes and avoids re-rendering of elements unnecessarily. 

