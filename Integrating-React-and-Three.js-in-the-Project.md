# Integrating React and Three.js in the Project

This project utilizes React and Three.js together to create an interactive 3D application. React is a library for building user interfaces, while Three.js is a library for creating 3D graphics using WebGL.

## Working Model with React and Three.js

Since React and Three.js manage the DOM in different ways, rather than trying to force Three.js to work within the React model, we let Three.js handle its own area in the DOM that React will not directly touch.

## How We Do It

1. **Creating a React reference**: In our component's `render()` method, we return an unadorned div and attach a reference (or "ref") to this div, which we store in `this.mount`. In React, a "ref" is a way to directly access a DOM element.

```jsx
render() {
    return (
        <div ref={ref => (this.mount = ref)} />
    );
}
```

2. **Using Three.js to manipulate the DOM**: In the `componentDidMount()` method, we use that reference to tell Three.js where to put its canvas element. This creates a section of the DOM that Three.js can manipulate without interfering with React.

```jsx
this.renderer.setSize(window.innerWidth, window.innerHeight);
this.mount.appendChild(this.renderer.domElement);
```

This allows us to use React for handling the user interface and application logic, while Three.js takes care of the 3D rendering.
