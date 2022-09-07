The philosophy of layout/hierarchy is significantly different in BS than in Confluence. In Confluence, you can go as deep as you want, and every page can have parents and children all over the place. BS takes a more opinionated approach: Only pages can have content; pages can be grouped by chapter, book, and shelf. In fact, they document that this is an intended feature, not a limitation.  

So how do we translate the infinite depth of Confluence to the *very* limited depth of BS? Carefully. First of all, every space gets a book. Then:  

Starting with the easy case: Flat pages. When a page has no children, it will be flattened into the book. No chapters.  
```
Space:
  Page 1
  Page 2
  Page 3

=>

Book:
  Page 1
  Page 2
  Page 3
```


How about a parent? We use "Page 1" as a title for a chapter, create an *additional* page called "Introduction" that has the content of the parent. Then, all children are thrown into the chapter.
```
Space:
  Page 1
    Subpage 1
  Page 2

=>

Book:
  Chapter 1
    Introduction (content of Page 1)
    Subpage 1
  Page 2
```

Let's go deeper. Tags! Always tag a page by all its parents. And configurable depth. Set 
```
Space:
  Page 1
    Subpage 1
      Subsubpage 1
        Subsubsubpage 1
  Page 2

=>

Book:
  Page 1 (label page 1)
  Chapter 1 (label page 1)
    Introduction (content of Subpage 1, label page 1)
    Subsubpage 1 (label page 1)
    Subsubsubpage 1 (labe
  Page 2
```

