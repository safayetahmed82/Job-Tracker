### 1. What is the difference between getElementById, getElementsByClassName, and querySelector / querySelectorAll?

ANS-

getElementById - It select a single element by using its unique ID.
getElementsByClassName - It select all the element that has same class name and return an HTML collection.
querySelector- It return the first element that matches a CSS selector.
querySelectorAll - It returns all matching elements as a NodeList.

### 2. How do you create and insert a new element into the DOM?

ANS-

A new element can be created by using document.createElement() method.After creating element we can insert it into DOM by using appendChild(),prepend() or append().

### 3. What is Event Bubbling? And how does it work?

ANS-

Event bubbling is such mechanism which starts from traget event and propagates upward to its parent elements. Sucha as if a button inside a div is clicked event occurs on button and after that it bubbles up towards div,body and document unless it is stopped.

### 4. What is Event Delegation in JavaScript? Why is it useful?

ANS

Event Delegation is such method where EventLister is added to its parent element instead of child elements. This approach improves performance, reduces code duplication, and also works for dynamically added elements.

### 5. What is the difference between preventDefault() and stopPropagation() methods?

ANS-

preventDefault () prevents the browser's default behavior such as preventing a form from submitting or link from opening . stopPropagation () stops the event from bubbling up to parent elements .PreventDefault () controls the browser's action , while stopPropagation ()controls the event flow.
