### Diff Algorithm (Diff 算法)
---
I have been trying to understanding how virtual DOM works and though on a high level it was clear. I have been working on react projects for almost a year. However, I didn't spend time on figuring out how React works exactly.
With lot of searches and being unsuccessful to get exactly what I was looking for, I finally decided to look into the `react` and `react-dom` codes so that I can get better understanding how things work. 

> but before we dig into it, **have you thought why we don't render directly the changes on the DOM** ? 
> don't worry, I will work you through how DOM is built first before we start to understand how **Diff** works.  

#### How DOM is built
`DOM` stands for Document Object Model. As we know before browser paints the pixes to window, it will go through several stages. first is response `Bytes` that receives from remote server or local disk. second, the `Bytes` will be converted to `characters` based on the encoding defined on the html page using browser engine. Converting to characters is not enough, therefore, browser engine will parse those characters as tokens that are more constructive, which is so called `Tokenziation`. With that, Tokens will be converted as Nodes that has tree structure which is also called DOM. Finally, The `DOM` will be rendered and painted to window as pixels for users to see with their naked eyes. 
> **Bytes ==> Characters ==> Tokens ==> Nodes ==> DOM**   (How browser parse HTML) 


Everytime, when adding new elements or deleting elements, it will causes `repaint` and `reflow` which are very time-consuming and memory-consuming. That is why Modifying DOM directly will cause performance down drametically. 

