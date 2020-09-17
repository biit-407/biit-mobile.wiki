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

![Global Component File Structure](https://lh3.googleusercontent.com/DTEBzFtLdNGQt8vxsmKY4uQz8jsMfYd46m9EOW5ifJ5cPb17XQp1j9R5NCE0f9Trp4QVchD10oZPlfzDPpMYsvbuL2mngejPP3bX2mfOcynvT0eVD6SvFn8dHkzN30bJkWAZqslUKo8yAv554dGsUxPnA2B4Cka26Ig4AVsyjGTScIo92NbnnVj55aH66iBzLaIjYmL65HVK0kD3YJ8EeA2G7ugBeoUZElxZqYUzR7OHA66-pz4pkAFp2RGKDW5mk5GSVZAIi1ZlOj2OekDNW1w08AqNrt412DUwMeCIL0mOL7jH54SXTMRqc1LYlAXDyMsIYX6c0kIlplTnhgBFjPyLZ2s16I7SC0DT8jDPLXgUY-MB1SVIDYStdLqgGKyV_RArXs96U_Y57mMFmd868Es0mppY2S7j4IiCZsxOmZrrrkOJXGWuIktW0fjHYlj-AaRFzD3iJ-ZtvMirfpekt6O7wLUrc7fNW1PBByyUU2qmuFqsQFa77o3_j9BJGib8RjyzSDcU8AWIM826erYc0Decza67X6yT-4z3CXRtzGe73mw7jRZEx8nfX2GV4D-A-pWRBtyHjaiWv7gMp1WLR4V78gDR4Q42qJ4oD-SdhGla3Vw31BnHPezVfOxMUvAYDrhyZe0SJ2c_Uis7tPhbTGWLqQNWvPRORHGkUIfFVt419RndrwaIafcN67V2=w204-h91-no?authuser=0)

> NOTE: As the application grows components will move from the page scope to the "global" scope. This is intended and should only occur when necessary.

# Component Structure
To keep the all code in the application easily maintainable all components should follow the following structure