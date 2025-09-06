Question 1: What is the difference between getElementById, getElementsByClassName, and querySelector / querySelectorAll?

Answer =>:  
- getElementById => Selects one element using its id. Always returns a single element.

- getElementsByClassName => Selects multiple elements using class name (returns an HTMLCollection). 

- querySelector => Works like CSS selector, returns the first matching element.  

- querySelectorAll => Works like CSS selector, returns all matching elements as a NodeList.  

---

 Question 2: How do you create and insert a new element into the DOM?

Answer =>:

- To create a new element => `document.createElement("div")`  
- To add content => `element.innerText` or `element.innerHTML`  
- To insert into DOM => `parent.appendChild(newElement)` or `parent.append(newElement)`  

```js
let newDiv = document.createElement("div");
newDiv.innerText = "I am a new element!";
document.body.appendChild(newDiv);
```
---

 Question 3: How does Event Bubbling work?

Answer =>:

Event bubbling means  when an event happens on a child element, it also goes up to its parent, grandparent, and so on until the document.  

Example =>: if you click on a button, the click event can bubble up to the div, body, and document.  

---

 Question 4: What is Event Delegation and why is it useful?

Answer =>: 

Event delegation means putting an event listener on a parent element, so that the events of child elements can be handled from there.  

---

 Question 5: What is the difference between preventDefault() and stopPropagation()?

Answer =>:  

- preventDefault() => Stops the browser’s default behavior.  
  Example: when submitting a form, it normally reloads the page, but with preventDefault it won’t reload. 

- stopPropagation() => Stops the event from bubbling up.  
  Example: if you click on a child button, the parent’s event won’t get triggered.  
