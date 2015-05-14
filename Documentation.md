## Documentation Table of Contents

* [Introduction](Documentation#introduction)
* [Initial Installation](Documentation#initial-installation)
* [GBE Server-Side Infrastructure](Documentation#gbe-server-side-infrastructure)
* [Users & Accounts](Documentation#users--accounts)
* [Sites](Documentation#sites)
  * [Creating & Administering Sites](Sites-Administration)  
     - [Creating a New Site](Sites-Administration#creating-a-new-site)  
     - [Main Site Administration Tabs](Sites-Administration#main-site-administration-tabs)  
     - [Page Administration](Sites-Administration#page-administration)  
  * [Mapping a Site to a Separate URL](Site-Mapping)
  * [Creating a New Layout](Layouts)
  * [Creating a New Site Presentation Component](Components-Development)
    - [Front-End Framework Overview](Components-Development#front-end-framework-overview)
    - [Server-Side Component Registration](Component-Registration)
    - [Client-Side Component Implementation](Component-Implementation)
    - [Important Design Considerations](Component-Design-Considerations)
* [Organizations](Documentation#organizations)
  * [Creating & Administering a Government Organization](Government-Organizations)
  * [Creating & Administering a Media Organization](Media-Organizations)
* [Data](Documentation#data)
  * [Introduction](Documentation#data)
  * [Core Data Objects]()
  * [Input Data Processing]()
  * [Public Data API]()
  * [Asheville Dataset](Asheville-Dataset)
* [Learning Resources](Learning-Resources)

## Introduction
The current documentation is targeted at developers who will set up their own GBE server or work with DemocracyApps to set up a site on a server we manage. If you are interested in getting help to add your own community to the platform, please email Eric Jackson (eric.jackson@democracyapps.us).

This documentation is a work in progress. Please contact me when you find something confusing, incomplete or incorrect and I will fix it as quickly as I can.

The code too is very much a work in progress and you will undoubtedly find not only bugs, but gaps in implementation. For example, you may infer from the existence of a _Delete_ button that it will delete something. If you find that it does not, please let me know. It may be a bug, but it may also be that i just haven't gotten around to implementing it. In most cases, I can turn it around in a very short time if I know someone needs it. Similarly for any functionality that is necessary for you to make your contribution. 

Note that all references to development directories are with respect to the top-level cloned directory. For example, if you clone this repository to /home/GBE, then _.env_ refers to /home/GBE/.env and _gbe/resources/js/app.js_ refers to /home/GBE/gbe/resources/js/app.js.

If you are primarily interested in contributing to front-end development (e.g., visualizations), most of the information you'll want is the **Sites** section below.

## Initial installation
If you follow the installation instructions in the main README, you will have a server set up with an administrative superuser (username admin@democracyapps.us, password _democracy01_), the Asheville government organization and sample data, and a sample media organization (Asheville Citizen-Times).

If you want to enable new users to be invited, you will need to set up outgoing email in the gbe/config/mail.php and .env files. If you want to allow login via Facebook, you must register a Facebook app and record the information in the .env file.

## GBE Server-Side Infrastructure
The server-side infrastructure is implemented using the [Laravel](http://laravel.com/) framework. If anyone is interested in going deeper into this part of the platform, let me know where your interests lie and I can start to document the appropriate portions of the platform. My focus initially has been enabling contributions to the front-end code.

## Users & Accounts

Any visitor can create an account by registering with an email and password or via Facebook (assuming that a Facebook app has been registered). At present, however, users not associated with an organization can't really do anything on the platform.

Users can be added to an organization (government or media company) by the superuser or by any administrative user of that organization. If the user is already registered on the platform, they will simply be enabled. If not, an email will be generated to invite them to confirm their account.

If a user has administrative rights for the system or for an organization, links to the appropriate administrative pages will appear in their Admin menu. Note that if someone has rights to multiple organizations of the same type, e.g., two governments, only one will appear, but they will still have access to the other directly via the URL (later we can add a personal "Organizations" page if this is becomes an issue).

## Sites
Creating websites that make municipal or county budgets accessible and useful for citizens, media organizations and civic organizations is the primary purpose of the GBE. 

A site consists of a set of pages. Each page is assigned a layout that has some number of cells and these cells can then be populated with _presentation components_. The components may be visualizations, static text or images, tables of resources, slideshows of budget highlights, story sequences, etc. We will have a small set of initial components available, but we hope that others will contribute new ones over time, either as part of the core platform or as independent plugins.

A site is tied to budget data for one government entity, but there can be many different sites associated with the same data. Currently only government and media organization users can create sites, but it's straightforward to extend the ability to other organizations or even individual users.

* [Creating and Administering Sites](Sites-Administration)
* [Mapping a Site to a Separate URL](Site-Mapping)
* [Creating a New Layout](Layouts)
* [Creating a New Site Presentation Component](Components-Development)

## Organizations
There are two types of organizations in the GBE: governments and media organizations. 

Both allow users to be associated with them and assigned permission levels. Currently both are set up with 10 permission levels, but only 0 (no privileges) and 9 (admin user) are actually used. 

Both types of organization have the ability to create sites. A media organization can associate a site with any government. A government can only associate a site with its own data.

Only government organizations can import budget datasets.

* [Creating & Administering a Government Organization](Government-Organizations)
* [Creating & Administering a Media Organization](Media-Organizations)

## Data

### Introduction
There are two types of data used in the GBE platform: _datasets_ and _cards_.

A _dataset_ contains spending and/or revenue data for a specific time period (typically a year), with line items generally associated with a set of categories. These can be accessed independently via the [API](Public-Server-API) for use in applications outside the GBE. Within the GBE they can be associated with presentation components, in which case the front-end infrastructure takes care of requesting and preparing datasets for use by the component code. Datasets are associated with government organizations. Information on the Asheville dataset can be found [here](Asheville-Dataset).

A _card_ (and sets of cards) are used for static content like text, images, etc. At this point, a card consists only of a title, body, image, and link. Cards are created as part of a site and are organized in _card sets_. They may be used in a variety of ways. In the 2014-15 avlbudget.org site, for example, cards could be used to implement the front-page navigation panels, the What's New slideshow, the table of resources, etc. As with datasets, cards can be associated on the site with specific presentation components and the front-end infrastructure will take care of making them available for use by the component code.

The links below dive deeper into the creation and structure of datasets. Cards are further documented in the section on [creating and administering sites](Sites-Administration).

* [Core Data Objects] (Core-Data-Objects)
* [Input Data Processing](Input-Processing)
* [Public Data API](Public-Server-API)
* [Asheville Sample Dataset](Asheville-Dataset)

The following section documents functionality that still needs to be implemented:

* [Data Transformations] (Transformations)

