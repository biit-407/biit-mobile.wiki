# Overview
React Native is a powerful component based framework. In order to use this effectively we will organize components into a simple and scalable format. This page will go over when to add a component, where to add a component, how to add a component and the best practices for adding a component to keep them simple and consistent with other components in this project.

# Table of Contents
- [When Should I Add a Component](#When-Should-I-Add-a-Component)
- [Where Should I Add a Component](#Where-Should-I-Add-a-Component)
- [Component Structure](#Component-Structure)

# When Should I Add a Component
Over-modularization is a very real and dangerous consequence of using components. Often times developers fall into the habit of building components before determining if or where they are going to be used in the application. To prevent this Components should only be added when the 3 following conditions are met
1. There is repeated UI code in the application or the Component is a Wrapper / Provider (e.g. `LoadAssets`, `ThemeProvider`)
1. There is UI code of sufficient size or complexity, (Not just one or two simple lines)
1. The Component or nothing similar does not currently exist within the application

> NOTE: if a similar component exists, try adapting that component to fit your specific use case as well 

# Where Should I Add a Component
If all of the conditions above are met the next step is to add the component. Before you can do that you need to determine the scope of the component. For this project there are 2 scopes for components. The application scope and the page scope. The application scope is the "global" level and this is for components that exist on many pages within the application. These components are found in the project directory `src/components`. The page scope is for components that are used in several different places within a single page this will be found in the page's directory (see [Adding a New Page](https://github.com/biit-407/biit-mobile/wiki/Adding-a-New-Page)).

![Global Component File Structure](https://lh3.googleusercontent.com/4fpmq0rs8qq1uct21yb8s-6AA9RLprAmJMcMg7G6pPf_CaBhplK6T5nTmFaelYtVSvnEJgqNDWcY5rVDEyrYMv7Qc7hzCrxWD5RZ5oGxSTJG0mthwmknJv4akxkkTOA6oRdniLRTYDCuubj6Wf8AXtL4T6g6gAE78t2yydqsQX2vzH6eosLEGqLm4LeTsgYueRW3ro8-MBYozb-3oxw583rc34MIvRcy52cPzCU12i7fTywmVHoN81tIydy9GlN_VAYmaw2SZJsuIRCoEkjkWnLVK5nEhiSZYddS_s7m3c6vh9UDceBKj90hMUCyOYXe1h4tlMXPf8WEEyis1DrRhqiUyyzeesbfN5fK_PBFMvuv-QuCo4fbFItQRSy0y0Y4bn-SobU8eQDPFuk5EAqGqKBvXgLH4FraSsldYnmpwH5O7O0TvtZrwPe8vmGYKDkztu3gO6aesxQiTHIaff4ZrmnSfYaDhoygX72pwxnje2TVY75EKLSxC-qeNuqc8B02L0IH3nAiAxTFdwxPYGOS41_He0JkI_iAtOXS7ZiBPcVVBoo4IhUg-0IxGWCOFCkUF0BeKU3jYb2r6ZGVm3MYv-g3AbjVEq1T_UhL-6_5QlwxOxxj9tgZGScVMNHbfftCYaGWRXlLOWGjh5ezaQqQZ37XIwXhUcp3sRj2E6C14F7GSv3Ohs2wjwWzRFxF=w204-h91-no?authuser=0)

> NOTE: As the application grows components will move from the page scope to the "global" scope. This is intended and should only occur when necessary.

# Component Structure
To keep the all code in the application easily maintainable all components should follow the following structure