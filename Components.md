# Overview
React Native is a powerful component based framework. In order to use this effectively we will organize components into a simple and scalable format. This page will go over when to add a component, where to add a component, how to add a component and the best practices for adding a component to keep them simple and consistent with other components in this project.

# Table of Contents
- [When Should I Add a Component](#When-Should-I-Add-a-Component)
- [Where Should I Add a Component](#Where-Should-I-Add-a-Component)
- [Restyle](#Restyle)
  - [Updating The Application Style](#Updating-The-Application-Style)
    - [Adding a New Predefined Value](#Adding-a-New-Predefined-Value)
    - [Adding a New Predefined Variant](#Adding-a-New-Predefined-Variant)
  - [Using Restyle in Components](#Using-Restyle-in-Components)
    - [Creating a Restyle Component](#Creating-a-Restyle-Component)
    - [Using Predefined Theme Values and Variants in Components](#Using-Predefined-Theme-Values-and-Variants-in-Components)
- [Component Structure](#Component-Structure)
  - [Imports](#Imports)
  - [Prop Definitions](#Prop-Definitions)
  - [Style Definitions](#Style-Definitions)
  - [Functional Component](#Functional-Component)
  - [Full Component](#Full-Component)
- [Exporting](#Exporting)
- [Testing](#Testing)

# When Should I Add a Component
Over-modularization is a very real and dangerous consequence of using components. Often times developers fall into the habit of building components before determining if or where they are going to be used in the application. To prevent this Components should only be added when the 3 following conditions are met
1. There is repeated UI code in the application or the Component is a Wrapper / Provider (e.g. `LoadAssets`, `ThemeProvider`)
1. There is UI code of sufficient size or complexity, (Not just one or two simple lines)
1. The Component or nothing similar does not currently exist within the application

> NOTE: if a similar component exists, try adapting that component to fit your specific use case as well 

# Where Should I Add a Component
If all of the conditions above are met the next step is to add the component. Before you can do that you need to determine the scope of the component. For this project there are 2 scopes for components. The application scope and the page scope. The application scope is the "global" level and this is for components that exist on many pages within the application. These components are found in the project directory `src/components`. The page scope is for components that are used in several different places within a single page this will be found in the page's directory (see [Adding a New Page](https://github.com/biit-407/biit-mobile/wiki/Adding-a-New-Page)).

![Global Component File Structure](https://lh3.googleusercontent.com/b06RLeA_Phtlw9lYtWw89qPlT_Uyc6zN-n5UK5gMxP8CO-cebZmE7-Od4I8y6aZZDX6WYKTa7gJkyLWKPw=w204-h91-rw)

> NOTE: As the application grows components will move from the page scope to the "global" scope. This is intended and should only occur when necessary.

# Restyle
Restyle is a type-enforced system for building UI components in React Native with TypeScript. We use in this project to speed up development time and keep components and styles consistent across the application. This section will cover how to update and modify the application theme as well as integrating it into a component. For full documentation on how to use restyle visit the official [restyle documentation](https://github.com/Shopify/restyle).

## Updating The Application Style
In the `src` folder of the project there is a file `theme.tsx`. This file is where the global theme is defined. For customizability it provides different values for sizing, spacing and color as well as some predefined themes for different components (e.g. link). There are 2 different modifications you might make to this file. Adding a new named value (such as a color or size) or adding a new predefined variant (e.g. big button, small text, etc...). 
> NOTE: how we are only adding to the existing theme, this is by design because removing or adjusting an existing value may break the application

### Adding a New Predefined Value
The most basic example of a predefined value is a color. This can be a color directly related to global theme and is used multiple times or a special color used once or twice in the application. These modifications can be made directly to the `createTheme` method which directly creates the application theme based on the values we provide it. The only exception is color where restyle recommends you define a palette object so every color is named before being used in the application. 

Here is an example of adding a new color with the name `myNewColorName` and the value `#ff00ff` (magenta).
```typescript
const palette = {
  tanLight: "#FFE8C6", 
  tanDark: "#D8AD6D", 
  // ...

  magenta: "#ff00ff"
};

const theme = createTheme({
  colors: {
    mainBackground: palette.tanLight,
    mainForeground: palette.tanDark,
    // ...

    myNewColorName: palette.magenta
  },
  // ...
})
```

### Adding a New Predefined Variant
A variant is a specific style for a component or type of component. These should be used wherever possible because they can best define the base style of a component. Below is an example of some text variants defined in the theme object 

```typescript
const theme = createTheme({
  textVariants: {
    header: {
      fontSize: 24,
      fontWeight: "bold",
      color: "primaryText",
    },
    body: {
      fontSize: 16,
      color: "primaryText",
    },
    link: {
      textDecorationLine: "underline",
      fontSize: 16,
      color: "primaryText",
    },
  },
  // ...
});

```

## Using Restyle in Components
Restyle should be applied to all components that directly render elements on the screen. It does not need to be applied to components like pages or containers that are just collections of rendered components (e.g. a button or text field).

### Creating a Restyle Component
In order to use the themes we defined above (see [Updating The Application Style](#Updating-The-Application-Style)) you need to use one of the `create` hooks provided by the restyle API. Below is an example of a restyle component definition within the application. 

```typescript
import { createText } from "@shopify/restyle";

import { Theme } from "../../theme";

const Text = createText<Theme>();

export default Text;
```

### Using Predefined Theme Values and Variants in Components
This is the final step when building a component with restyle, combining the component with the theme. Below is a simple example using the `Text` component from above and the `header` variant from the previous section.

```typescript
import Text from "../themed/Text";

const CreateAccountHeader = () => {
    return <Text variant="header">Create your account</Text>
}
```

# Component Structure
To keep the all code in the application easily maintainable all components should follow the same structure. In this structure there are 4 different sections, imports, prop definitions, style definitions and the functional component itself. Any code that doesn't fall into one of these sections most likely does not belong in component files. 

## Imports
For components this should be a relatively simple section. There are just a few rules to follow to keep things consistent. 
1. only import what you need
2. use named imports where possible (mainly for other project components and hooks

```typescript
// example import for component
import React from "react";
import { useTheme } from "@shopify/restyle";
import { Button } from "react-native-elements";
import { Theme } from "../../theme";

// other sections ... 
```

## Prop Definitions
This is one of the two optional sections. Prop definitions are only required for components that take in props. To help other developers prop definitions need to follow a strict structure and should always include documentation and types for each prop. For naming conventions the name of a components prop definition should be the name of the component followed by "Props". All prop definitions should be a `type`. 

```typescript
// imports ...

type ThemedButtonProps = {
  /**
   * @description the text to be displayed on the button
   */
  title: string;

  /**
   * @description callback function for when the button is pressed
   */
  onPress: () => void;
};

// other sections ...
```

## Style Definitions
If you need to define styles outside of the global style in `src\theme.tsx` it should be defined in the following way. NOTE: only styles that are related to very specific formatting or layouts should be defined locally. Everything else should be defined globally.

```typescript
// imports and prop definitions ...

// NOTE: no documentation is needed for local styles but may 
// be helpful if removing or modifying a style could break the 
// application.
const styles = StyleSheet.create({
  root: {
    flex: 1,
    flexDirection: "column",
    justifyContent: "center",
    alignItems: "center",
  },
});

// other sections
```

## Functional Component
This project uses react v16+ so all components should be functional. That meaning they are defined using the function syntax (see [here](https://www.robinwieruch.de/react-function-component)). At this point the component should only do what it is intended to do in as simply as possible. Documentation for each component is also required. 

```typescript
// imports, prop definitions, and style definitions ...

/**
 * @description a button using the primary global theme
 */
export default function ThemedButton({ onPress, title }: ThemedButtonProps) {
  const theme = useTheme<Theme>();
  return (
    <Button
      title={title}
      onPress={onPress}
      buttonStyle={{ backgroundColor: theme.colors.buttonPrimaryBackground }}
      titleStyle={{ color: theme.colors.buttonPrimaryText }}
    />
  );
}
```

## Full Component
Here is a full component using code from the previous sections
```typescript
import React from "react";
import { useTheme } from "@shopify/restyle";
import { Button } from "react-native-elements";
import { Theme } from "../../theme";

type ThemedButtonProps = {
  /**
   * @description the text to be displayed on the button
   */
  title: string;

  /**
   * @description callback function for when the button is pressed
   */
  onPress: () => void;
};

/**
 * @description a button using the primary global theme
 */
export default function ThemedButton({ onPress, title }: ThemedButtonProps) {
  const theme = useTheme<Theme>();
  return (
    <Button
      title={title}
      onPress={onPress}
      buttonStyle={{ backgroundColor: theme.colors.buttonPrimaryBackground }}
      titleStyle={{ color: theme.colors.buttonPrimaryText }}
    />
  );
}

// The component itself should be a default export from its definition file
export default ThemedButton;

// The component props should also be exported from its definition file as well 
export ThemedButtonProps;
```

# Exporting
Any component that is designed to be "public" or accessible throughout the application should be exported both from its definition file and from an `index.tsx` file in the same directory as the component file. Below is an example of a component being exported in an `index.tsx` file.

```typescript
export { default as ThemedButton } from "./ThemedButton";
// relative imports can be used here since this file and 
// ThemedButton are in the same directory 

export { ThemedButtonProps } from "./ThemedButton";
// The props should be exposed as well 

```
# Testing

All components should be tested manually to ensure functionality and UX quality 