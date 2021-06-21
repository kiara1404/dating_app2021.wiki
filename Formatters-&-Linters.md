To make the workflow of a developer easier, you can download formatters and/or linters. Down below I will explain the differents between the two. But working with these  have a few advantages when using correctly:
* Fewer errors 
* Readable, maintable and more consistent code
* Fewer discussions about code style and aesthetic choices during code reviews
* More secure and performant code
* Objective measurement of code quality

### Formatters
A formatter can help maintain a consistent coding style. It's basically a 'style guide' for how you write code.
Formatters are used to create a uniform code style. When you are working in a team, there are bound to be different coding styles per person. With formatters you can fix this problem. 

#### Well known formatter:
* Prettier

### Linters
Javascript linters are a way to increase the quality of your code. They detect (potential)error and bugs while you're writing your code and they will give you a warning. They inspect the written code and then analyze it.
If any of your code is not correctly defined by the linter a warning is shown. This warning tells you and explains what part of the code might be the cause of the error.

#### Types of checks Linters provide
* ***Syntax error***   
A syntax error is an error in the source code of a program. Since computer programs must follow strict syntax to compile correctly, any aspects of the code that do not conform to the syntax of the programming language will produce a syntax error. 
Most of the time this error is not logical, but more often than not, they are small grammaticial mistakes.

* ***Code standards adherence***   
Some people might dismiss as a purely aesthatic concern but they would be wrong. Having a consistent coding style is not only beneficial for developers but also for decreasing the cognitive load of reading, understanding and maintaining code. Also, it decreases the chances of bugs and errors. This is why there are linters out there that are specialised in verifying code to coding styles. Some are set with pre-defined rules that you can't change but others are adaptable to the user.

* ***Potential problems**   
Potential problems, also known as code smells, are signs that something might be wrong with your code.

* ***Security checks***
There are tools out there that can help with security, this is especially important when you're building a web application.

ESlint is one the most known JavaScript linters and is built in most text-editors. 
> "Preprocess code, use custom parsers, and write your own rules that work alongside ESLint's built-in rules. You can customize ESLint to work exactly the way you need it for your project." (https://eslint.org/, 2020)


Linters & Formatters need config files to tell them what rules they need to follow. This means that you can customize it to your liking
### Sources
What is the difference between Code Linters and Formatters. (z.d.). Geraadpleegd op 19 mei 2021, van https://taiyr.me/what-is-the-difference-between-code-linters-and-formatters/    

Project Tech 2021 Lab 3 (z.d) Geraadpleegd op 19 mei 2021 van https://github.com/cmda-bt/pt-course-20-21/blob/main/slides/pt_20-21_lab-3.pdf

Syntax Error Definition. (z.d.). Geraadpleegd op 21 juni 2021, van https://techterms.com/definition/syntax_errorT. (2021, 19 juni).    
 
What Is a Linter? Here’s a Definition and Quick-Start Guide. Geraadpleegd op 21 juni 2021, van https://www.testim.io/blog/what-is-a-linter-heres-a-definition-and-quick-start-guide/
