UI in React Unity is developed in Javascript, like how a React or React Native application is developed. The UI part is a Node.js project that builds a single Javascript file for C# part to render. 

The recommended project structure is having a `react` folder next to your `Assets` folder

```
/[Unity_Project_Root]
  ...
  /Assets
  /ProjectSettings
  /react
    ...
    /package.json
    /index.tsx
```

For best development experience, using Typescript and Visual Studio Code is strongly recommended. This package has Typescript types built-in and Intellisense will help you greatly when writing code.

## Technical details

- For technical reasons the output file must be a single file that bundles all dependencies.
- You can add npm packages to your project. However, packages depending on DOM or other platform-specific APIs will not work. For example, you can use `react-motion` but you cannot use `react-spring` because it depends on DOM.