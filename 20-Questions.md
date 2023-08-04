### 1. What is React JS?
React.js is an open-source JavaScript **library** used for building user interfaces. It allows developers to create reusable UI components that manage their own state, making it easier to build complex and interactive web applications.

### 2. Difference between React & angular, vue, Nextjs?
React is a JavaScript library for building user interfaces, while Angular, Vue.js, and Next.js are frameworks that provide more opinionated solutions, including file structure. React, on the other hand, offers flexibility, leaving the design decisions to the user.

### 3. Real DOM vs Virtual DOM?
Real DOM is the actual representation of the webpage structure. Updating the real DOM is expensive as it recalculates the entire DOM tree. Virtual DOM is the lightweight copy of the real DOM. When the state changes it updates the virtual DOM & then it compares with the real DOM and updates only the part where the changes have happened. The process is called diffing & reconciliation. This is much faster compared to updating the DOM. 

### 4. Why keys are important in react?
Key is required to correct rendering of lists or collection of elements. 
* The key prop helps in determining which element has changed, added or removed from the list.
* It helps to perform efficient updates to the Virtual DOM and minimizes the re rendering. 
* If keys are not provided it will rely on the element order and that will have **in efficient reconciliation** when elements are added/removed/updated. 
* It may incorrectly associate the old state of an element with the new element when the elements get reordered causing **state loss**. 
* It might trigger re renders for the elements which are not changed causing **re render overhead**.  