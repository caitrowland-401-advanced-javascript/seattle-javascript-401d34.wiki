### Hooks

**React hooks allow to to easily create and manage state in a functional component**

* Hooks must be named with a use prefix (useState) 
* Only call hooks at the top level 
* Only call hooks from React function components 

**Built In Hooks**
useState() returns the stateVariable and setterFunction for you to use to manage state in a functional component

ex: 
```
const [clicks, setClicks) = useState(0)

<button type="button" onClick={() => setClicks(clicks+1)}> Update Count </button>
```
* clicks is the state variable which will store the number of clicks 
* setClicks is a function that is called to change the value of the clicks 
* useState takes a single param which is the initial value assigned to the state 

