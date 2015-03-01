The architecture of the application reflects the flow of data to create and present data for a specific municipality. This is an active work in progress as of February 26, 2015.

The server part of the application is built on Laravel and consists of four major pieces: data import (mostly command-line artisan commands), organization/project administration (a fairly simple traditional web interface), the front-end page server (probably mostly pretty simple templates with most of the interesting functionality built via Javascript), and an API used by the client to get the data.

The client side is still mostly TBD, but I've outlined some thoughts below.

##Import
The first step is to import the data. The approach here is simple: design a set of "canonical" CSV formats for data to be imported and then build tools to convert arbitrary input data formats to that canonical one. To the extent possible, these tools will be built as commands in the Laravel command-line _artisan_ tool. Doing it this way ensures that integrating any of these data import tools later into the web interface is simply a question of wiring them up on the appropriate pages.

More [here](https://github.com/DemocracyApps/GBE/wiki/Data-&-Import).

##Data Cache/Repository (Server-Side)
The strategy on the front-end of the application is to simply download all relevant data and to work with it via Javascript in the browser rather than constantly going back to the server. If the underlying dataset is large (e.g., transaction-level data), then the client needs to be able to specify and the server needs to be able to produce a properly aggregated result set. Rather than build this directly into queries from the API, we'll route these through a server-side "cache" or repository (we probably won't actually cache anything initially). This repository will house the logic required to create aggregated datasets and deliver them to the API.

Some aggregations will be required frequently and so it makes sense to perform the aggregation in advance and hold it ready (either in the cache or as a new derived dataset within the database). An obvious example would be annual or monthly aggregations from transaction data.

More [here](https://github.com/DemocracyApps/GBE/wiki/Data-Repository).

## Public API
The API is the way the client-side application will pull down data to be presented, but it may also be used for different GBE servers (or other servers compatible with them) to exchange data, e.g., for inter-municipal comparisons.

The initial focus of the API is read-only access.

The API must support querying both chart-of-account information (accounts, categories, etc.) and actual data with the ability to request date ranges and category aggregations.

More [here](https://github.com/DemocracyApps/GBE/wiki/Public-Server-API).

## Front End

I have not thought this through as much, but I see it consisting of a few pieces.

### Data Layer
This is the part that communicates with the server API and responds to component requests for data. For example, the data layer in the client should do all the work around slicing and viewing data in different ways, doing any of the transpositions and aggregations required.

### Data Transformations
In general the actual data is typically stored on the server in terms of accounting categories, which are not necessarily a good way to present the data, which may be more around service areas or initiatives. Data transformations are mappings that may be applied on the client side to map one set of accounts and categories to a different set. While they will often be created by the governmental organization presenting the data, we want to be able to open up the ability to map the underlying data to different presentations to others (media, citizen groups, individuals).

### Data Presentation Components
I think we want to separate page layout and content from pieces of application that actually present the data (treemaps, bar charts, pie charts, data tables, etc.). These should all be componentized so that we can place them in the appropriate divs on a given page.

I'm thinking react.js for the components at least. Here are some helpful links:
* [React integration with Laravel via Elixir](https://www.npmjs.com/package/laravel-elixir-react)
* [PHP React integration with Laravel](https://github.com/Cohros/laravel-reactjs)
* Some React+D3 links: 
  * http://stackoverflow.com/questions/22053669/reactjs-with-d3js-treemap
  * http://10consulting.com/2014/02/19/d3-plus-reactjs-for-charting/

### Other Presentation Components
A bit fuzzy right now, but we want to be able to present, e.g., budget highlights, links into details, etc. Will work this out later.



