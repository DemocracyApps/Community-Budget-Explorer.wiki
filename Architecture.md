The architecture of the application reflects the way a project for a specific municipality is likely to unfold.

##Import
The first step is to import the data. The approach here is simple: design a set of "canonical" CSV formats for data to be imported and then build tools to convert arbitrary input data formats to that canonical one. To the extent possible, these tools will be built as commands in the Laravel command-line _artisan_ tool. Doing it this way ensures that integrating any of these data import tools later into the web interface is simply a question of wiring them up on the appropriate pages.

More [here](https://github.com/DemocracyApps/GBE/wiki/Data-&-Import).

##Data Cache/Repository (Server-Side)
The strategy on the front-end of the application is to simply download all relevant and to work with it via Javascript in the browser rather than constantly going back to the server. If the underlying dataset is large (e.g., transaction-level data), then the client needs to be able to specify and the server needs to be able to produce a properly aggregated result set. Rather than build this directly into queries from the API, we'll route these through a server-side "cache" or repository (we probably won't actually cache anything initially). This repository will house the logic required to create aggregated datasets and deliver them to the API.

Some aggregations will be required frequently and so it makes sense to perform the aggregation in advance and hold it ready (either in the cache or as a new derived dataset within the database). An obvious example would be annual or monthly aggregations from transaction data.

More [here](https://github.com/DemocracyApps/GBE/wiki/Data-Repository).

## Public API
The API is the way the client-side application will pull down data to be presented, but it may also be used for different GBE servers (or other servers compatible with them) to exchange data, e.g., for inter-municipal comparisons.

The initial focus of the API is read-only access.

The API must support querying both chart-of-account information (accounts, categories, etc.) and actual data with the ability to request date ranges and category aggregations.

More [here](https://github.com/DemocracyApps/GBE/wiki/Public-Server-API).


