
# package.json dependency

### Production Dependencies

| **Dependency**   | **Use**                                              |
| ---------------- | ---------------------------------------------------- |
| bootstrap        | CSS Framework                                        |
| immer            | Helper for working with immutable data               |
| prop-types       | Declare types for props passed into React components |
| react            | React library                                        |
| react-dom        | React library for DOM rendering                      |
| react-redux      | Connects React components to Redux                   |
| react-router-dom | React library for routing                            |
| react-toastify   | Display messages to the user                         |
| redux            | Library for unidirectional data flows                |
| redux-thunk      | Async redux library                                  |
| reselect         | Memoize selectors for performance                    |

### Development Dependencies

| **Dependency**                  | **Use**                                                          |
| ------------------------------- | ---------------------------------------------------------------- |
| @babel/core                     | Transpiles modern JavaScript so it runs cross-browser            |
| babel-eslint                    | Lint modern JavaScript via ESLint                                |
| babel-loader                    | Add Babel support to Webpack                                     |
| babel-preset-react-app          | Babel preset for working in React. Used by create-react-app too. |
| css-loader                      | Read CSS files via Webpack                                       |
| cssnano                         | Minify CSS                                                       |
| enzyme                          | Simplified JavaScript Testing utilities for React                |
| enzyme-adapter-react-16         | Configure Enzyme to work with React 16                           |
| eslint                          | Lints JavaScript                                                 |
| eslint-loader                   | Run ESLint via Webpack                                           |
| eslint-plugin-import            | Advanced linting of ES6 imports                                  |
| eslint-plugin-react             | Adds additional React-related rules to ESLint                    |
| fetch-mock                      | Mock fetch calls                                                 |
| html-webpack-plugin             | Generate HTML file via webpack                                   |
| http-server                     | Lightweight HTTP server to serve the production build locally    |
| jest                            | Automated testing framework                                      |
| json-server                     | Quickly create mock API that simulates create, update, delete    |
| mini-css-extract-plugin         | Extract imported CSS to a separate file via Webpack              |
| node-fetch                      | Make HTTP calls via fetch using Node - Used by fetch-mock        |
| npm-run-all                     | Display results of multiple commands on single command line      |
| postcss-loader                  | Post-process CSS via Webpack                                     |
| react-test-renderer             | Render React components for testing                              |
| react-testing-library           | Test React components                                            |
| redux-immutable-state-invariant | Warn when Redux state is mutated                                 |
| redux-mock-store                | Mock Redux store for testing                                     |
| rimraf                          | Delete files and folders                                         |
| style-loader                    | Insert imported CSS into app via Webpack                         |
| webpack                         | Bundler with plugin ecosystem and integrated dev server          |
| webpack-bundle-analyzer         | Generate report of what's in the app's production bundle         |
| webpack-cli                     | Run Webpack via the command line                                 |
| webpack-dev-server              | Serve app via Webpack                                            |

# Babel
* Transpile modern JS(based on the browser name)
* JSX to JS conversion

* can be configured in .babelrc file or in package.json

# React VSCode extensions
* ES7 React/Redux/GraphQL/React-Native snippets by dsznajder
* Prettier by Prettier
* ESLint by Dirk Baeumer


# Hooks
## useState

## useReducer

## useEffects
* useEffect will use receive function as argument and run this function after rendering phase.
```
useEffect(fnToRunAfterRendering);
```
* By default "fnToRunAfterRendering" after every rendering and its behavior can be controlled via dependency array.
* Following is the generic signature
```
useEffect( () => {
                   fnToRunAfterRendering();
                   return () => fnToRunforCleanupAfterComponentLeavesScreen();
                 },
                 [dependency execution array],
        )

e.g-
useEffect(
  () => {
    const subscription = props.source.subscribe();
    return () => {
      subscription.unsubscribe();
    };
  },
  [props.source],
);
```

## userRef
* useRef is like a “box” that can hold a mutable value in its .current property.
* Common use case is to access child element-
```
function TextInputWithFocusButton() {
  const inputEl = useRef(null);
  const onButtonClick = () => {
    // `current` points to the mounted text input element
    inputEl.current.focus();
  };
  return (
    <>
      <input ref={inputEl} type="text" />
      <button onClick={onButtonClick}>Focus the input</button>
    </>
  );
}
```
* Mutating the .current property doesn’t cause a re-render.

## useCallback
* Used to return memoized version of callback that only changes if one of the dependency has changed.
* Following is the signature-
```
const memoizedCallbackFn = useCallback( function, [dependency array] )

e.g. - 
const memoizedCallback = useCallback(
  () => {
    doSomething(a, b);
  },
  [a, b],
);
```  
* This is useful when passing callbacks to optimize child components that rely on reference equality to avoid unwanted re-rendering. Keep in mind that functions are first class citizens in JS.
* Every value referenced inside the function should also appear in the dependencies array.

## useMemo
* Used to optimize heavy computation(performance optimization). Avoid heavy computation during re-rendering if dependencies are not changed
* Following is the signature-
```
const memoizedValue = useMemo( callback, [dependency array])

e.g.- const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
```
* Every value referenced inside the function should also appear in the dependencies array.
* If no array is provided, a new value will be computed on every render.
* As per the documentation, React may remove it in future by forgetting memoized values during re-rendering so use wisely!!

## Tricky/Interview Questions

### Difference between useRef and useState(from https://dmitripavlutin.com/react-useref-guide/ )-
1. Updating a reference doesn’t trigger re-rendering, while updating the state makes the component re-render
2. The reference update is synchronous (the updated reference value is available right away), while the state update is asynchronous (the state variable is updated after re-rendering).
### Challenge: write a custom hook useEffectSkipFirstRender() that works as useEffect(), only that it doesn’t invoke the callback after initial rendering (Hint: you need to use useRef())

### Difference between useMemo and useCallback
1. useCallback(fn, deps) is equivalent to useMemo(() => fn, deps).
2. const memoizedCallback = useMemo(() => callback, [prop]);

### What is Virtual DOM
* Its in memory representation of real DOM. 
* Representation of UI kept in memory and synced with real DOM and this happens between render function being called and the elements are displaying of elements on the screen.

### What is JSX
* Syntax extension to JS. 
* JSX is an XML-like syntax extension to ECMAScript without any defined semantics. It's NOT intended to be implemented by engines or browsers.
* User can place any valid java script expression inside {} in JSX
* JSX expressions become regular JavaScript function calls and evaluate to JavaScript objects.
* Since JSX is closer to JavaScript than to HTML, React DOM uses camelCase property naming convention instead of HTML attribute names.For example, class becomes className in JSX, and tabindex becomes tabIndex.

### What is HOC
* It is a technique to reuse code in different React components mainly to reuse code. 
* It does not modify or mutate components but it adds additional functionality in existing component and return new component.
* It takes another component as input and return new component which will showcase the original component with additional functionality 
```

import React from 'react';
// Take in a component as argument WrappedComponent
const higherOrderComponent = (WrappedComponent) => {
// And return another component
  class HOC extends React.Component {
    render() {
      return <WrappedComponent />;
    }
  }
  return HOC;
};
```

* Example is to show loader on pages-
```
import React from 'react';
function WithLoading(Component) {
  return function WithLoadingComponent({ isLoading, ...props }) {
    if (!isLoading) return <Component {...props} />;
    return <p>Hold on, fetching data might take some time.</p>;
  };
}
export default WithLoading;
```

### What is Typescript and how it is different than JS
* Strongly typed language based on JS and provide you better tooling at scale
* Add one which TS is adding in code-
```
Problematic code-
-----------------

// @ts-check
function compact(arr) {       ----------> Any type!!
  if (arrObj.length > 10)     ----------> Unknown variable
    return arr.slice(0, 10)   ----------> slice not available on any data type
  return arr
}

TS code-
--------
function compact(arr: string[]) {
  if (arr.length > 10)
    return arr.slice(0, 10)
  return arr
}
```
* current version is 4.5

### Class Component vs Function Component?
```
--------------------------------------------------------------------------------------------------------------
     Function Component                                     Class Component
--------------------------------------------------------------------------------------------------------------
Normal JS function that accepts  props as         |  Class components extends React.Component and hold state
argument and return React HTML element            |  and return React elements in render() method
--------------------------------------------------|------------------------------------------------------------
There is no render method                         | There is render method needed
--------------------------------------------------|------------------------------------------------------------
stateless component                               |  state-full component
--------------------------------------------------|------------------------------------------------------------
No lifecycle method are available                 |  Lifecycle methods are available
--------------------------------------------------|------------------------------------------------------------
No c'tor is needed                                | c'tor is needed to manage states
--------------------------------------------------|------------------------------------------------------------
"this" is not available                           | "this" is available  
--------------------------------------------------|------------------------------------------------------------
```

### React lifecycle methods

```
   Initialization            Mounting                              Updating                                  UnMounting 
_______________________________________________________________________________________________________________________________________    
         
                                                       For Props                  For States
               componentWillMount()              componentWillReceiveProps()       setState()      
                      |                                     |________________________|
                      |                                           True|                                  
                      |                                    shouldComponentUpdate()                    componentWillUnmount()
                      |                                               |                                  
                      |                                     componentWillUpdate()         
                      |                                               |
                  render()                                        render()        
                      |                                               |
                      |                                               |
            componentDidMount()                           componentDidUpdate()
_______________________________________________________________________________________________________________________________________    
          
```
### What is the difference between state and prop
* State and props both are plain JS objects
* States store internal data for components and can becomes props when passed to child component in render method
* Props are immutable

### What are fragments? Why fragments are better than container divs?
* It's common pattern in React which is used for a component to return multiple elements. Fragments let you group a list of children without adding extra nodes to the DOM.

### React Context API

### What is Redux?
* Redux is a predictable state container for JavaScript apps.

### What is the difference between React context and React Redux?
* You can use Context in your application directly and is going to be great for passing down data to deeply nested components which what it was designed for.
* Whereas Redux is much more powerful and provides a large number of features that the Context API doesn't provide. Also, React Redux uses context internally but it doesn't expose this fact in the public API.

### What is Pure Components
* Any component which extends React.PureComponent, it provides in some cases a performance boost if its render() function renders the same result given the same props and state.

# References and Reading
* https://dmitripavlutin.com/