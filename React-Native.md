### React Native 

* State and components, but no HTML or CSS. 
   * You still style things using the framework guidelines 

**Expo**

* Dev environment
* Snack is an online sandbox
* Running locally you can use your own device or simulators 

Example: 
```
import React from 'react';
import { Text, View } from 'react-native';

export default function HelloWorldApp() {
  return (
    <View style={{
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center'
      }}>
      <Text>Hello, world!</Text>
    </View>
  );
}
```
