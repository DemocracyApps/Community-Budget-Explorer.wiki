# Overview
The public server API will be used both to deliver data to the front-end budget application and as a way to exchange data with other servers. 

Version 1 of the API is quite simple. There is no authentication and it only supports retrieving data (GET requests). The following routes are supported:

     | URL           | Response |
     | ------------- | ------------- |
     | /organizations            | List of organizations |
     | /organizations/{OrgId}    | Details of organization with id {OrgId}  |
     | /organizations/{OrgId}/accounts  | List of all accounts used by organization {OrgId} |
     | /organizations/{OrgId}/accounts/{AcctId}  | Details of account {AcctId} |
     | /organizations/{OrgId}/categories  | List of all account categories used by organization {OrgId} |
     | /organizations/{OrgId}/categories/{CatId}  | Details of category {CatId}, including all values |
     | /organizations/{OrgId}/datasets  | List of all datasets available for organization {OrgId} |
     | /organizations/{OrgId}/datasets/{SetId}  | Details of dataset {SetId}, including all line item entries |

Without getting into much detail right now, the API will be able to operate in both authenticated and non-authenticated modes, although the latter will probably have some throttling and some operations may not be available (certainly not any operations pertaining to account administration). Ideally we'll use some sort of OAUTH authentication over SSL, but initially we may just use basic authentication over SSL.

Routes for the api will be of the form *Server URL/api/Version Number/Resource Name*, with the standard combination of URL conventions and HTTP verbs to offer *index, create, store, show, edit, update and destroy* functions. This is very simple to implement in Laravel and I have a pretty decent set of helper functions already done [here](https://github.com/DemocracyApps/CNP/blob/master/app/Http/Controllers/APIController.php), which I'll pull over soon.

At the very least we will offer these for all the data objects defined in [Core Data Objects](Core-Data-Objects). We need to come up with a simple syntax as well for at least the following:
* Get datasets for a range of periods (e.g., 2012-2015)
* Force aggregation of all but a subset of categories (including the ability to suppress account-level details).


