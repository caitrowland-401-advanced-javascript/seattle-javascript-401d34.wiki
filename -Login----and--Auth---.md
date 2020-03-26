### Authentication + Role Based Authorization 

**What problems do we need to solve for?**
* Is this a valid user? 
* What re the authorized to do and how is this determined? 
* How do we make it easy to use 

### Proposal
**<Auth />**
* Based on your permissions & login status it will either show or hide it
* Must not use Redux

Example: 
```
<Auth capability="read">
<div />
</Auth>
```