**Component based UI Systems**
* React
* Angular
* Vue

* The app is a composition of components that work together 
* Pay attention to the state and react as it changes 

### React 
* JSX looks like markup, but is actually javascript 
* React DOM uses camelCase
* React elements are immutable. Once you create an element, you can’t change its children or attributes. An element is like a single frame in a movie: it represents the UI at a certain point in time.
* create a new element, and pass it to `ReactDOM.render()`.
* You can use an ES6 class to define a component 
```
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}
```