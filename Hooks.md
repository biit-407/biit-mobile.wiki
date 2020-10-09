# Overview
In React version 16 hooks were introduced. Hooks are a powerful way to make functionality reusable and scalable. To take advantage of this feature this page will go over when to add a hook, where to add a hook, how to add a hook and the best practices for adding a hook to keep them simple and consistent with other hooks in this project.

# Table of Contents
- [When Should I Add a Hook](#When-Should-I-Add-a-Hook)
- [Where Should I Add a Hook](#Where-Should-I-Add-a-Hook)
- [Hook Structure](#Hook-Structure)
  * [Documentation](#Documentation)
  * [Body](#Body)
- [Full Example](#Full-Example)
- [Testing](#Testing)

# When Should I Add a Hook
Hooks are very powerful and the basis for all functionality in this project. Given that all functionality regardless of whether or not it is reused should be packaged as a hook. This will provide 2 advantages: 1, components will be cleaner and can be developed independent from their functionality. 2, component functionality will never need to be converted to a hook (it should already exist), so when we need to copy or adapt a components functionality the hook will already exist. The design choice for creating a new hook is where to place the hook. This will be covered in the next section.

# Where Should I Add a Hook
This is the main design choice for hooks, determining the scope. For this we will adapt the same format as components as they go hand-in-hand together. That means that hooks will have 2 scopes, The application scope and the page scope. The application scope is the "global" level and this is for components that exist on many pages within the application. These components are found in the project directory `src/hooks`. The page scope is for components that are used in several different places within a single page this will be found in the page's directory (see [Adding a New Page](https://github.com/biit-407/biit-mobile/wiki/Adding-a-New-Page)).


# Hook Structure
Every hook has 2 main parts that are required (documentation, body) if these parts are not present for each hook then the hook is not complete and should not be pushed or used in production code. This section will outline each part of the hook and go over best practices for those parts

## Documentation
This is the most important section of the hook. That is because the goal of hooks is re-usability so this section must make the usage of the hook clear and concise. A good documentation section will include the following 
- **description** this is a 1 or 2 sentence overview of the hook and its usage
- **example** this should be an actual code example of a hook being used in a component
- **parameters** if the hook takes parameters then they should be documented one by one with what each of them is used for and is expecting
- **returns** this section should outline what your hook is going to return. this is crucial for helping others use the hook properly and should be as verbose as needed. 

### Example
```typescript
// in file "useCounter.tsx"

// the file name should be the same as the hook name (only 1 public hook per file)

/**
 * @description a hook that keeps a dynamic count
 * 
 * @example
 * ```typescript
 * const ExampleComponent = () => {
 *     const [increment, decrement, count] = useCounter(0);
 * 
 *     return (
 *         <>         
 *             <Text>{count}</Text>
 *             <Button title={"increment"} onClick={e => increment()} />
 *             <Button title={"decrement"} onClick={e => decrement()} />
 *         </>
 *     )
 * }
 * 
 * @param initialCount the initial count of the counter
 * 
 * @returns an increment function which will increment the count by 1, a decrement function which
 * will decrement the count by 1 and the count itself `[increment, decrement, count]`
 */
const useCounter = (initialCount: number = 0) => {
 ...
}
```

## Body
The body of a hook should be concise implementation but easy to understand and modify / adapt as well. Since all hooks are different there aren't many concrete rules for implementing hooks, just follow the general code standards when building them. 

### Example
```typescript
// in file "useCounter.tsx"
import { useState } from 'react';

// documentation goes here ...
const useCounter = (initialCount: number = 0) => {
    const [count, setCount] = useState(initialCount)

    const increment = () => {
        setCount(count + 1)
    }

    const decrement = () => {
        setCount(count - 1)
    }

    return [increment, decrement, count]
}

// make sure to export the public hook as default

export default useCounter;
```

# Full Example
```typescript
// in file "useCounter.tsx"
import { useState } from 'react';

// the file name should be the same as the hook name (only 1 public hook per file)

/**
 * @description a hook that keeps a dynamic count
 * 
 * @example
 * ```typescript
 * const ExampleComponent = () => {
 *     const [increment, decrement, count] = useCounter(0);
 * 
 *     return (
 *         <>         
 *             <Text>{count}</Text>
 *             <Button title={"increment"} onClick={e => increment()} />
 *             <Button title={"decrement"} onClick={e => decrement()} />
 *         </>
 *     )
 * }
 * 
 * @param initialCount the initial count of the counter
 * 
 * @returns an increment function which will increment the count by 1, a decrement function which
 * will decrement the count by 1 and the count itself `[increment, decrement, count]`
 */
const useCounter = (initialCount: number = 0) => {
    const [count, setCount] = useState(initialCount)

    const increment = () => {
        setCount(count + 1)
    }

    const decrement = () => {
        setCount(count - 1)
    }

    return [increment, decrement, count]
}

// make sure to export the public hook as default

export default useCounter;
```

# Testing
All hooks should be tested manually in their in-app use cases to ensure functionality
