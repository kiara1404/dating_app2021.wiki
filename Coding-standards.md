Coding standards or coding conventions are a set of rules that developers and software engineers follow to write consistent code. There are a few important reasons why they do this:
* This creates structured and easier to read documents.
* Bugs will be easier to find
* It makes collaboration a lot more pleasant
* It saves time (& thus money) 

Every developer team will have a different set of rules but essentially they will be similar.    

### Tips for writing clean code:
#### Make code readable
Whether you're working alone or in a team, it's important to make sure your work is readable. If not for yourself later then for your team. You can do this by using 
* whitespace 
* indentation
* line breaks

#### Use meaningful names for variables, functions and methods
When you're declaring a function, it's best practice to give a relevant name to this function:

```js
// bad example

function z(a, b) {
   a + b
} 

// good example
function toAddUp(a, b) {
   a + b
}
```

#### Use camelCase 
As you can see in the correct example above, the function name is written in camelCase. It's good practice to do this because it makes the names a lot more readable, since compound names can't contain spaces.

