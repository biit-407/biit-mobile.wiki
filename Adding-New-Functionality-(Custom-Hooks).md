# Overview
In React version 16 hooks were introduced. Hooks are a powerful way to make functionality reusable and scalable. To take advantage of this feature this page will go over when to add a hook, where to add a hook, how to add a hook and the best practices for adding a hook to keep them simple and consistent with other hooks in this project.

# Table of Contents
- [When Should I Add a Hook](#When-Should-I-Add-a-Hook)
- [Where Should I Add a Hook](#Where-Should-I-Add-a-Hook)
- [Hook Structure](#Hook-Structure)

# When Should I Add a Hook
Hooks are very powerful and the basis for all functionality in this project. Given that all functionality regardless of whether or not it is reused should be packaged as a hook. This will provide 2 advantages: 1, components will be cleaner and can be developed independent from their functionality. 2, component functionality will never need to be converted to a hook (it should already exist), so when we need to copy or adapt a components functionality the hook will already exist. The design choice for creating a new hook is where to place the hook. This will be covered in the next section.

# Where Should I Add a Hook
This is the main design choice for hooks, determining the scope. For this we will adapt the same format as components as they go hand-in-hand together. That means that hooks will have 2 scopes, The application scope and the page scope. The application scope is the "global" level and this is for components that exist on many pages within the application. These components are found in the project directory `src/hooks`. The page scope is for components that are used in several different places within a single page this will be found in the page's directory (see [Adding a New Page](https://github.com/biit-407/biit-mobile/wiki/Adding-a-New-Page)).


# Hook Structure