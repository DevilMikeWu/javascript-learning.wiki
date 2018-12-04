### Diff Algorithm (Diff 算法)

---
I have been working on react projects for almost a year. However, I didn't spend time on figuring out how React works exactly. 

With lots of searches and being unsuccessful to get exactly what I was looking for, I finally decided to look into the `react` and `react-dom` codes so that I can get a better understanding how things work. 


> but before we dig into it, **have you thought why we don't render directly the changes on the DOM** ? 
> don't worry, I will work you through how DOM is built first before we start to understand how **Diff** works.  



#### How DOM is built

`DOM` stands for Document Object Model. As we know before the browser paints the pixes to Window, it will go through several stages. first is response `Bytes` that receives from a remote server or local disk. second, the `Bytes` will be converted to `characters` based on the encoding defined on the HTML page using the browser engine. Converting to characters is not enough, therefore, browser engine will parse those characters as tokens that are more constructive, which is so-called `Tokenization`. With that, Tokens will be converted as Nodes that have tree structure which is also called DOM. Finally, The `DOM` will be rendered and painted to Window as pixels for users to see with their naked eyes. 

> **Bytes ==> Characters ==> Tokens ==> Nodes ==> DOM**   (How browser parse HTML) 

![](https://cdn-images-1.medium.com/max/1600/1*ZrzXoRljG5Co5KvEsWJNjA.png)



Everytime, when adding new elements or deleting elements, it will causes `repaint` and `reflow` which are very time-consuming and memory-consuming. That is why Modifying DOM directly will cause performance down drametically. 

