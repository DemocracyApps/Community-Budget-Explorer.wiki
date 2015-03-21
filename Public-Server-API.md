# Overview
The public server API will be used both to deliver data to the front-end budget application and as a way to exchange data with other servers. 

Version 1 of the API is quite simple. There is no authentication and it only supports retrieving data (GET requests). There is also no paging, although that will probably need to be added soon.

The following routes are supported:

| **URL**           | **Response** |
|:------------- |:------------- |
| /api/v1/organizations            | List of organizations |
| /api/v1/organizations/_OrgId_    | Details of organization with id _OrgId_  |
| /api/v1/organizations/_OrgId_/accounts  | List of all accounts used by organization _OrgId_ |
| /api/v1/organizations/_OrgId_/accounts/_AcctId_  | Details of account _AcctId_ |
| /api/v1/organizations/_OrgId_/categories  | List of all account categories used by organization _OrgId_ |
| /api/v1/organizations/_OrgId_/categories/_CatId_  | Details of category _CatId_, including all values |
| /api/v1/organizations/_OrgId_/datasets  | List of all datasets available for organization _OrgId_ |
| /api/v1/organizations/_OrgId_/datasets/_SetId_  | Details of dataset _SetId_, including all line item entries |

All responses are JSON objects. All have "message" and a "status_code" members. If the request is successful it will also have a "data" member containing the result. If it is unsuccessful it will instead have an "error" member, which may contain additional detail (in fact it doesn't have more than the message and status code right now). 

Here is a successful return for /organizations/1:

     {
          "message": "Organization Asheville City Government",
          "status_code": 200,
          "data": {
               "id": 1,
               "name": "Asheville City Government",
               "description": null
          }
     }

And here is an error return for /organizations/2:

     {
          "message": "No such organization",

          "status_code": 404,
          "error": {
               "message": "No such organization",
               "status_code": 404
          },
          "data": null
     }

Simply trying each of the routes on a server that has been seeded will give you a sense of what the actual data is.

Datasets are a bit more complicated than the other information returned. Each line item in a dataset (potentially) 

