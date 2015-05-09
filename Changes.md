### May 9, 2015 -[Eric Jackson](https://github.com/ejaxon)

I'll update this entry when done, but I'm working on a modification to component definitions that will let you specify (in the JSON registration file) properties and state variables that the component will use along with default values. 

This won't prevent you from registering state variables from inside the component, either 100% internal or via the state store, however, specifying them in the definition file registered on the server has two advantages:

1. For properties (and perhaps for state), we can create an interface for overriding default property values as part of configuring the component for a page (although I'll make sure there's a way to indicate whether you want to allow this for any particular value).

2. With the server expecting to pass in initial state, this is part of the infrastructure to support encoding state in URLs, which lets users share not just a page with default state, but the particular view that they have found.

