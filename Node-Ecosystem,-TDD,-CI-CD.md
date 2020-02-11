### File naming rules
* Case matters 
* Be consistent 
Use lower case, kabobs, capitalize for importance 

### Node.js
* Open source framework 
* Only two required feels - name and version 
* Often we use npm init or npm init -y to automate the create of this file 
* Dependancies are listed in dependencies and devDependencies which should include external packages 

### Semantic Versioning 
MAJOR.MINOR.PATCH
ex. 1.3.6
* Major - when you make incompatible API changes
* Minor - when you add functionality in a backwards capable manner
* patch - bug fixes 

### TDD 
Test Driven Development
Short development cycle 
Helps create small testable features 
3 steps - red, green, refactor 
Make a plan for code that needs to be written 
**Red**
If test fails 
**Green**
If test passes
**refactor**
Refactor your code for speed, memory optimization, and most importantly readability. Your tests should still pass after this step

### Continuous Integration 
CI is the process of regularly merging individually developed features of code into a share repo - aka merge core to master branch frequently 

More advanced - automated static analysis (lining) - unning unit and integration tests, testing platform support, enforcing code reviews, and much more.

### Continuous Delivery 
CD is the process of deploying software in shrot cycles to be sure it can deploy at all times 

### Github Actions 
Github will automatically run your tests on every push and/or pull request. It can (and will) prevent you from merging to a branch (such as master) and hence do a deployment to a production server when your tests are not passing
