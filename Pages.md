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
If the conditions above are met, the next step is adding the new page. Each page is contained in a single .tsx file, and incorporates modules and components from elsewhere in the application. Page files are organized into directories of related functionality, and new additions should be organized this way. For instance, if you wanted to add a new page that displayed all of the other members of the communities you are a part of, and the 3 conditions above are satisfied, you should place the new file under the `communities` directory.

![Communities directory](https://i.imgur.com/XF5TRJJ.png)

# Page Structure
We're developing our application for mobile devices, so pages should be designed with a mobile-first mentality. Users will be interacting with the UI through touches, swipes, and other related methods. Also, style continuity is something that users (rightfully) expect. Whenever possible, use the pre-styled components that have been included in the `themed` directory.

![Themed directory](https://i.imgur.com/zxY3yqC.png)

In general, each page should have a header bar and page content below. Content varies per page, but style should remain consistent throughout the application. There is a defined Theme set in `src/theme.tsx` - use this as a guideline for page styling in the case that it is not practical to use the pre-styled components.

![theme.tsx](https://i.imgur.com/nm5Abut.png)

In the spirit of mobile-first design, each page should contain a palatable amount of interactivity. Having too many options can leave users overwhelmed and confused. Additionally, when designing your page, work from the viewpoint of someone unfamiliar with our application. Labels should clearly define the functionality of interactive components. Buttons and links should be large enough to use easily, and color scheme should be in line with standards we have come to expect from mobile applications in general (for instance, a 'Cancel' button should include a tinge of red).

# Routing
Routing is how users navigate through the application, so it's important that this is implemented correctly! All of our routes are contained in `src/routes.tsx`. 

![routes.tsx](https://i.imgur.com/NwJHopM.png)

To set up routing so that it is accessible from other pages, we need to do a couple of things. First, we need to add an entry to the RootStackParamList. Any parameters that need to be passed into the page are defined here. Otherwise, you can set it as `undefined`.

![Param List](https://i.imgur.com/5gaxjO7.png)

Then, in order to make the route importable, we need to export types as shown below:

![Type Export](https://i.imgur.com/mXXOLYM.png)

# Protected Pages
Certain pages should not be accessible to those without the proper permissions. For example, only administrators of a community should be able to access the Community Administration page.

