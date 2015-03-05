# Overview
The front end needs to be able to offer a few basic types of information and capability:

* Data visualizations (treemaps, pie charts, bar charts, tables)
* Story presentation (such as the slides used in the What's New section of the avlbudget.org site)
* Resource highlights and links (such as the resources table on the Asheville site).
* FAQ
* Questions & feedback
* Comparison with other communities

We are thinking of all of these as components that can be placed on pages - initially we'll have a limited set of possibilities (perhaps one), but later we want it to be easy to offer different layouts of the various pieces to different types/levels of user.

The data visualizations are conceptually straightforward. We want to place a component on the page that presents a (possibly interactive) pie chart, line graph, treemap or bar chart. Most should be interactive and it would be great to include capabilities like search (for filtering results presented), URL-encoded configuration parameters (to allow a slide or card highlighting some aspect to link to a targeted visualization). At minimum it will need to have an API call configured to deliver the right data. We're thinking of doing something along the lines of D3+React.js for these.

For story presentations and resource highlights, we're thinking of having a small set of presentation widgets that can be used for either of these purposes, including:
* A slide show
* A grid of cards
* A single panel

The backing data for all of these would be the same - a data structure consisting of:
* Title
* Tags
* Image
* Text
* Links

How the information is used depends on the presentation widget. It would be nice to provide a WYSIWYG editor for the text, but we may just go with Markdown.

The FAQ is straightforward, but we could allow the organization to create categories, tags, etc. That's mostly a matter of how much time we have to put into developing these features, but they're all straightforward.

Regarding questions & feedback, we can obviously go the simple route of letting them put a link to their own forum or Google form or whatever. However, it may be worth building a simple system that allows them to better manage (sorting and filtering based on what's answered and what's not, time, topic, etc., routing to emails by topic, alerts, ability to suppress questions without answering them, etc.).

On comparisons with other communities, at first this will be nothing more than a set of links to other, similar budget sites. However, we are designing the public server API to enable sharing between servers.


