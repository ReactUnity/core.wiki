Most of the time, you don't need to create custom primitive components. You can create your own React components on React side using [composition](https://reactjs.org/docs/composition-vs-inheritance.html). However, creating custom Unity side components is a valid use case for advanced users. 

To do this, you can assign delegates to `ReactUnityAPI.ComponentCreators` dictionary. In fact, all primitive components are created using this dictionary, so you can also override how existing components are created.

An example of creating custom components and overriding existing ones can be seen [here](https://github.com/KurtGokhan/react-unity-full-sample/blob/master/Assets/Scripts/ExampleCustomComponent/CustomComponentInitializer.cs#L11). You can download the [full sample](https://github.com/KurtGokhan/react-unity-full-sample) and navigate to `Scenes/CustomComponent` scene to see this in action.

![custom](images/custom/custom.png)

Note: The example is a very basic use case and it can be done without using custom components. React composition should be  used instead. But for the sake of example we are using custom components.

### Typescript definitions

To use the custom component in React without errors and provide strong typing, you can define `IntrinsicElements` like in the [example script](https://github.com/KurtGokhan/react-unity-full-sample/blob/master/react/src/custom-component/index.tsx#L6). An alternative way is to use value-based elements but that is not recommended as it does not provide strong typing, which can also be seen in the [example script](https://github.com/KurtGokhan/react-unity-full-sample/blob/master/react/src/custom-component/index.tsx#L36). You can read more about this in [Typescript guide on JSX](https://www.typescriptlang.org/docs/handbook/jsx.html#intrinsic-elements).