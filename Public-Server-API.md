# Overview
The public server API will be used both to deliver data to the front-end budget application and as a way to exchange data with other servers. 

Without getting into much detail right now, the API will be able to operate in both authenticated and non-authenticated modes, although the latter will probably have some throttling and some operations may not be available (certainly not any operations pertaining to account administration). Ideally we'll use some sort of OAUTH authentication over SSL, but initially we may just use basic authentication over SSL.

Routes for the api will be of the form *<u>servername</u>/api/v1/<u>resource name</u>*
