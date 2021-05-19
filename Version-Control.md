Version control is the practice of tracking and managing changes to software code. There are different types of software that can help with this, they are called Version Control Systms or VSC. VSC keeps track of every change to the code so that if a mistake is made, the developers can go back to earlier versions and compare the code to fix the mistake.

### Git
Git is one of the Version Control Systems. Git's purpose is to keep track of projects and files as this can change over time, due to collaborations with other users. Git stores information about the project in a `repository`. This repository contains `commits`. When you commit, it's a little like saving your work.    
These commits could be from different developers working at the same time. This is possible because when developers are working with Git, the code is organized in a typical folder structure, known as the 'file tree'. Every developer could be working in a different part of the file tree. In Git this is called a `branch`. A branch is an independent line of development. You can think of them as an alternate timeline. Working in branches keeps the main branch free from questionable code.   With Git you can merge all the different branches together to the main branche.
          
I looked for an illustration that I think makes it immediately clear how branches work, see the image below.       

![](https://res.cloudinary.com/practicaldev/image/fetch/s--AC55XP6l--/c_imagga_scale,f_auto,fl_progressive,h_900,q_auto,w_1600/https://i.imgur.com/gljXly0.png)

#### Saving changes with Git
When you commit in Git, it makes a 'snapshot' from all your files at that time and assigns a reference to the commit. So when you change only a little bit within your code and make another commit, it will make another 'snapshot' but this time, it will not save the files that did not change. This makes Git very efficient.


### Github
Github is a platform where projects and developers can come together. It makes it possible to collaborate with developers all over the world. You can `fork` an existing repository. Then the project will be stored locally on your computer.    
When you are collaborating with others, you can make `issues`. Issues are discussion threads. You can report bugs or open discussions.
Other important actions you can do:
* pull request: A pulll request let other show the code changes that you made so that the other developers can see and discuss them.

### Sources
Git. (z.d.). Geraadpleegd op 19 mei 2021, van https://git-scm.com/       

Atlassian. (z.d.). What is version control | Atlassian Git Tutorial. Geraadpleegd op 19 mei 2021, van https://www.atlassian.com/git/tutorials/what-is-version-control       

D. J., Software Development Consultant. (2020, 11 december). How Git Works. Geraadpleegd op 19 mei 2021, van https://serengetitech.com/tech/how-git-works/       

(Z.d.). [Git branches]. Geraadpleegd van https://res.cloudinary.com/practicaldev/image/fetch/s--AC55XP6l--/c_imagga_scale,f_auto,fl_progressive,h_900,q_auto,w_1600/https://i.imgur.com/gljXly0.png

GitHub. (2016, 19 december). What is GitHub? [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=w3jLJU7DT5E&t=121s

