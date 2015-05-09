### May 9, 2015 by [ejaxon](https://github.com/ejaxon)
You can now add properties to the component definition file registered on the server and allow users to configure them. At the moment, the only allowed configuration type is a select, but I can add more if anyone needs them. See commit messages or notes in my [change notes file](https://github.com/DemocracyApps/GBE/blob/master/change_notes/ejaxon.md).

This doesn't prevent you from registering properties from inside the component, however, specifying them in the definition file registered on the server has the obvious advantage of letting the user change them. In addition, however, with the server expecting to pass in initial properties, this is part of the infrastructure to support encoding state in URLs, which lets users share not just a page with default state, but the particular view that they have found. Will do something similar with state for this reason as well, but it's not there yet.

There are a couple more changes, but the main one that might impact other developers is that the standard component property ``stateId`` is now called ``storeId`` and now works in the config store as well (though not doing anything with this yet).

Also now working on a new component called BarchartExplorer that will be a generalization of the interactive bar chart on last year's avlbudget.org.
