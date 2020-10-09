# Overview
For our application we treat each different screen as its own page in the application. This is done to make transitioning between different pages easy as well as keeping pages that allow users to modify information about their account protected. In this wiki section we will cover defining a new page, the structure of a page and how to add a page to a routing flow as well as mark it as protected. 

# Table of Contents
- [When to Add a New Page](#When-to-Add-a-New-Page)
- [Where to Add a New Page](#Where-to-Add-a-New-Page)
- [Page Structure](#Page-Structure)
- [Routing](#Routing)
- [Protected Pages](#Protected-Pages)

# When to Add a New Page
For the most part, our sprint planning backlog defines which pages are needed. However, there are often times along the path of development when it becomes necessary to deviate from the original plan. To decide when to add a new page, follow these guidelines:
1. There is a significant amount of unique functionality that needs to be incorporated.
2. Discussion with the development team results in general agreement that this is the desired course of action.
3. Any new functionality has been thoroughly discussed, and the dev team is aware of the new expected program flow.

# Where to Add a New Page
If the conditions above are met, the next step is adding the new page. Each page is contained in a single .tsx file, and incorporates modules and components from elsewhere in the application. Page files are organized into directories of related functionality, and new additions should be organized this way. For instance, if you wanted to add a new page that displayed all of the other members of the communities you are a part of, and the 3 conditions above are satisfied, you should place the new file under the 'communities' directory.
![](https://drive.google.com/file/d/1iBiTrktdX9wN51a4hXjbcYQxULETjoAk/view?usp=sharing)

# Page Structure

# Routing

# Protected Pages

