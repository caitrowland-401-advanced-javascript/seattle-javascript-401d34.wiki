### Redux Toolkit
**Framework for making stores**
* Specifies a few different means of building a reducer and action set that work well together and are easier to understand and integrate 

To install: npm install @reduxjs/toolkit

### Something included in Redux Toolkit 
* **configureStore()** wraps createStore to provide a simplified config option and good defaults 
* **createReducer()** lets you supply a lookup table fo action types to case reducer functions 
* **createAction()** generates an action creator function for the given action type string
* **createSlice()** accepts an object of reducer functions, a slice name, and an initial state value and automatically generates a slice reducer with corresponding action creators and action types 
* **createAsyncThunk** accepts an action type string and a function that returns a promise and generates a thunk that dispatches 
* **createEntityAdapter** generates a set of reusable reducers and selectors to manage normalized data in the store
* **createSelector** utility from Reselect library, re exported fro the ease of use