
### May 14, 2015 by [ejaxon](https://github.com/ejaxon)
* Fixed a bug in one of the data processing scripts. All historical AVL data was wrong (the 2014 was OK since it used a different script). Also reprocessed all the sample data so that you'll get the correct version when seeding.
* Documentation! [Andrew Swerlick](https://github.com/AndrewSwerlick) has added documentation on the front-end testing framework [here](https://github.com/DemocracyApps/GBE/wiki/Component-Implementation#testing-components)

### May 13, 2015 by [ejaxon](https://github.com/ejaxon)
* Finished up a revamp of DataModel.js, including pulling out some pieces to DatasetUtilities.js
* Merged additional changes from [Andrew Swerlick](https://github.com/AndrewSwerlick)

### May 12, 2015 by [ejaxon](https://github.com/ejaxon)
* Continuing to work on DataModel.js. I've checked in some changes, but not done yet.
* Merged [Andrew Swerlick's](https://github.com/AndrewSwerlick) Javascript testing framework for the front-end.

### May 11, 2015 by [ejaxon](https://github.com/ejaxon)
* An update to Elixir (part of Laravel) that just came out changes the default expected location of css and js files from gbe/resources to gbe/resources/assets. Moved them in the project to stay in line with standard locations.

### May 10, 2015 by [ejaxon](https://github.com/ejaxon)
Making some changes to [DataModel.js](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/data/DataModel.js). Rather than returning the rows of data, it returns an object (which was the obvious thing to do in the first place). The object has 3 members for now:

* categories: the list of category names that remain in the dataset
* dataHeaders: the list of headers for each of the included datasets
* data: the rows of data.

I'll also be adding a ``reduce`` command to the commands that can be passed to ``getData``, with options for the reduce function of ``difference``, ``percent_difference``, and ``average``.

Note that ``DataModel`` is likely to evolve significantly. I'd like to be able to specify a transformation pipeline on the data, for example. For now, though, it's just a quick and dirty implementation of what's required for the May release. With the switch to an object return, we shouldn't have to change the interface as much as we go.

I am working on the BarchartExplorer component. Since this is the first "real" component, it's likely to drive further changes in the framework, though hopefully minimal.

### May 9, 2015 by [ejaxon](https://github.com/ejaxon)
You can now add properties to the component definition file registered on the server and allow users to configure them. At the moment, the only allowed configuration type is a select, but I can add more if anyone needs them. See commit messages or notes in my [change notes file](https://github.com/DemocracyApps/GBE/blob/master/change_notes/ejaxon.md).

This doesn't prevent you from registering properties from inside the component, however, specifying them in the definition file registered on the server has the obvious advantage of letting the user change them. In addition, however, with the server expecting to pass in initial properties, this is part of the infrastructure to support encoding state in URLs, which lets users share not just a page with default state, but the particular view that they have found. Will do something similar with state for this reason as well, but it's not there yet.

There are a couple more changes, but the main one that might impact other developers is that the standard component property ``stateId`` is now called ``storeId`` and now works in the config store as well (though not doing anything with this yet).

Also now working on a new component called BarchartExplorer that will be a generalization of the interactive bar chart on last year's avlbudget.org.
