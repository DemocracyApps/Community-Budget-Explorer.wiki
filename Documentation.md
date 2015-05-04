The current documentation is targeted at developers who will set up their own GBE server or work with DemocracyApps to set up a site on gbe.democracyapps.org. If you are interested in getting help to add your own community to the platform, please email Eric Jackson (eric.jackson@democracyapps.us).

Note that all references to development directories are with respect to the top-level cloned directory. For example, if you clone this repository to /home/GBE, then _.env_ refers to /home/GBE/.env and _gbe/resources/js/app.js_ refers to /home/GBE/gbe/resources/js/app.js.

## Initial installation
If you follow the installation instructions in the main README, you will have a server set up with an administrative superuser (username admin@democracyapps.us, password _democracy01_), the Asheville government organization and sample data, and a sample media organization (Asheville Citizen-Times).

If you want to enable new users to be invited, you will need to set up outgoing email in the gbe/config/mail.php and .env files. If you want to allow login via Facebook, you must register a Facebook app and record the information in the .env file.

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
    * [Creating New Layouts](Layouts)
    * [Creating a New Site Presentation Component](Components-Development)

## Organizations
There are two types of organizations in the GBE: governments and media organizations. 

Both allow users to be associated with them and assigned permission levels. Currently both are set up with 10 permission levels, but only 0 (no privileges) and 9 (admin user) are actually used. 

Both types of organization have the ability to create sites. A media organization can associate a site with any government. A government can only associate a site with its own data.

Only government organizations can import budget datasets.
    * [Creating & Administering a Government Site](Government-Organizations)
    * [Creating & Administering a Media Organization Site](Media-Organizations)

## Data
    * [Overview](Data-Overview)
    * [Core Data Objects] (Core-Data-Objects)
    * [Data Transformations] (Transformations)
    * [Input Data Processing](Input-Processing)
    * [Public Data API](Public-Server-API)




  * [Public Pages](Public-Pages)
  * [Administration](Administration)


