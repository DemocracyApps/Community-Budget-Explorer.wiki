# Overview
The challenge of the front end is that we are building infrastructure to enable many individual sites that need at least some ability to customize and differentiate while still offering the ability to get a great budget presentation site with minimal effort (this is true whether they are being hosted on SaaS platform or using a standalone copy of the platform on their own server). While we don't need to solve the whole problem right away, we do want to make sure that we're setting out on a path that will actually get us there.

I think the goal here is:
* Good, simple result out of the box with nothing more than data
* Easy way to add some basic story
* Possibility of more extensive customization with effort

The elements that we would like to include are:

* Data visualizations (treemaps, pie charts, bar charts, tables)
* Story presentation (such as the slides used in the What's New section of the avlbudget.org site)
* Resource highlights and links (such as the resources table on the Asheville site).
* FAQ
* Questions & feedback
* Comparison with other communities (could be as simple as a set of links this year)

The basic approach is to have a flexible, but simple way of dividing the site up into pages, sections, and elements (see Site Structure below) and a simple way to assign discrete chunks of content (see next section) to these. 

# Site Content
The content chunks will be of two types: _widgets_ (associated with budget data) and _cards_ (associated with other types of content). 

## Data Widgets
Data widgets will usually be some sort of visualization or table - their purpose is data presentation. They will work off the API as defined (here)[Public-Server-API]. In principle, however, a widget might work off of other kinds of data (card data as below, or even data that is not part of the site). The main point is that it does something fancier than lay out standard card data and should be simple to include within a container on the site.

## Cards 
Cards represent the "story" parts of the site. A card is a unit of information consisting at least of:

* Type (for example, 'resource' might be the type for cards used in the resources table, 'faq' for FAQ questions)
* Ordinal (this allows users to control the order in which content appears when auto-filled in a grid)
* Title
* Body (between 1 and a few paragraphs of text, possibly with a defined break point for a 'see more' link)
* Image
* Link
* Tags

There may be a few others that we should add, but I'd recommend that we plan to store most of them in a name-value store associated with the card (I have a standard class that includes this as "properties", along with the necessary encode/decode functionality required to retrieve and store in the DB).

The presentation of a card can take many different forms: an actual card, a slide in a slide show, a block in a table, even a full page. We should develop classes and CSS to support a reasonable set of these, but also give people a way to add their own. The API will be extended to allow card data to be queried, but mostly cards would be explicitly assigned to pages and cells via the admin interface. 

Cards would be used for things like the resource page elements and an FAQ (in principle an FAQ could be a single card or a sequence of cards).

# Site Structure
I propose the following as a basic framework: users can create sites, sites have a set of pages, pages have blocks and blocks take an array of data to be presented. 

### Site
A site consists of some number of pages (described below) plus information to fill in a header, a footer, and menus (which give access to most of the pages). Note that, in addition to pages accessible via menus, we may want to allow the user to define other (probably single-cell) pages as "drilldowns" from cards or visualizations. 

### Page
A page is a unit of content that corresponds to a single URL route, although of course it is limited to the content section of the page template for the site. A page has some number of blocks assigned to it (minimum 1) with a defined order.

### Blocks
A block is simply an element of page structure that always occupies the full width of the page content container (in other words, blocks always stack vertically). 

A block is assigned an array of objects (cards or widgets) that are to be displayed within it, each enclosed by a div element. The block can also be assigned a class that determines how it arranges the objects (by default it will stack them vertically using whatever default display they each have). At the least, we'll want to have the following:

#### None
The content is simply included in the block.

#### Grid
The grid has a parameter specifying how many cells wide it is (we should allow this to be device-resolution dependent based on the standard Bootstrap size transitions). Content div elements are automatically assigned to cells. Cells are laid out in rows left-to-right, with new rows created as each row is filled.

#### Slide Show
This is basically the flexslider carousel that we used last year on the What's New page.

#### Tabs
This is straightforward, though we may want to allow users to define short names for use as tab headers.

#### Custom
Here we would give users a way to write their own HTML. TBD.

### Styling
Obviously we'll want some standard 

## Available Site Structures
The task of creating a budget site is now the relatively straightforward one of creating the basic structure and then assigning content elements to the cells within that structure. We'll have 1 or 2 standard structures and assignment sets, given a set of data. For these cases, users do nothing but create the data. They don't have to get into an admin interface until they do something fancier (say next year).



#Older Content - Will later be integrated above or discarded.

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


