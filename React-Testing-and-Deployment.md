### React Testing
* Snapshots - make assertions on the exact rendered markup at any state of the app
* Rendering Tests - allows jQuery-like inspection of the virtual DOM tree
* Shallow Testing - executes and renders the called component, but does not compose children
* Mounting - executes the full component and children 

### Deployment 
**Deploying to GitHub Pages**
1. Enable GitHub Pages on your domain, using the gh-pages branch
2. Create a Personal Access Token in your GitHub account
3. Add this token as a “Secret” called PERSONAL_TOKEN in the repository housing your react app
4. Add the react workflow .yml file to your repository (in .github/workflows)

**Deploying to AWS Amplify**
1. Create a new Amplify Workflow
2. Point the workflow at your GitHub repository (master branch)
3. Merge your code to master on GitHub
4. That’s it … Amplify will monitor your repository for changes, pull, build, and deploy your React app automatically
5. Eventually, there’s a usage charge for the service, depending on your traffic level