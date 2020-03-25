### Context 
* Context provides means of passing state down the the component tree through a provider/consumer relationship 
   * provider can make its state available along with methods
* At the lower level any component can opt in and become a consumer to receive this.state from context
* In a class style component you can attach context by
  * wrapping your component with, and use a function to 'get the context object itself, which is this.state from the provider component
  * or statically declare a connection to the context provider and then use the this. context to connect to state from the context provider 
* In a function component you can useContext() hook to tap right in 