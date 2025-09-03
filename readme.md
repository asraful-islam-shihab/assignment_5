# 📘 Assignment-005 

---

## Q1. What is the difference between  **getElementById, getElementsByClassName, and querySelector / querySelectorAll**?

**Answer:**  
The getElementById method is used to locate an element using its ID.  

The getElementsByClassName method helps to find elements based on their class name.

The querySelector method selects the first element matching a specified CSS selector.  
  

## Q2. How do you **create and insert a new element into the DOM**?

**Answer:**  
First we use document.createElement to make new element.  
Then set its text/attributes  
and then insert it using methods like appendChild()to insert this element inside the parent.  



## Q3. What is **Event Bubbling** and how does it work?

**Answer:**  
Event bubbling mean when event happen in child element, it go up to parent element step by step.  
Like if button clicked, first button handle it, then its div, then body.  


## Q4. What is **Event Delegation** in JavaScript? Why is it useful?

**Answer:**  
Event delegation mean put one event listener in parent and handle all child events from there.  
It is useful because we no need to put many listeners for every child, only parent handle all. 


## Q5. What is the difference between **preventDefault() and stopPropagation() methods**?

**Answer**:  
preventDefault() stop the default action of element, like stop form submit.  
stopPropagation() stop the event to go up to parent and stop bubbling.  

