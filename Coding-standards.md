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

#### Let one function or method perform only one task
I feel like this tip is quite clear on it's own.
This practice is called Single responsibility principle. This was first introduced by Robert C. Martin as one of the five object-oriented design principles also known as SOLID.

#### Use code comments for clarification
It doesn't matter if you have te most meaningful names for your functions or variables, without comments, it's still not as clean as you want it to be. This is why it's crucial to add some further explanation, the code comments.
This is not a reason to explain bad code, it's just for some clarification and better comprehension. If the code is bad, we should fix the problem by improving the code.

#### Be consistent
When using coding practices, it's important to use these all over your work. The best thing you can do is pick a set of coding principles and then stick to these in all your projects. This will make returning to old code much easier and faster to continue where you left off.


#### Review your code regularly
Clean code requires maintenance, just like our devices, you want to have the latest updates because it will work optimal. ( in most cases)
The same is true for your code, if you'll wont review your code, it will get outdated.

### Sources
Vinken, K. (2014, 28 augustus). Het belang van coding standards. Geraadpleegd op 21 juni 2021, van https://www.dukeandgrace.com/nl/inzichten/artikels/het-belang-van-coding-standards    

Devero, A. (2017, 28 november). 6 Simple Tips on How to Start Writing Clean Code. Alex Devero Blog. https://blog.alexdevero.com/6-simple-tips-writing-clean-code/


