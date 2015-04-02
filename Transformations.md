In general, the accounts and categories that are used operationally are not ideal for presenting budget information. For example, the City of Asheville presents its budget via _service areas_ rather than funds. 

I think the general approach needs to be to look at the transformation as a sequence of commands that:
1. Match some portion of the hierarchy and 
2. Move it under some node of the destination hierarchy and optionally
3. Rename it

Note that renaming can happen at any level

So maybe the interface is broken into two parts: a restructuring of the hierarchy and a renaming.

Maybe present a jsTree, select sections and move them. Then allow renaming.

One tricky bit here is that the transformation needs to be applied to actual hierarchy. But we don't know the actual hierarchy in the AVL case from the chart of accounts. We can only infer it from the datasets.

When a set of data is uploaded, it is tightly coupled to a specific chart of accounts. However, two circumstances may demand that we be able to map that data to a different set of accounts and categories. One is simply the fact that the chart of accounts can change over time and it may be desireable to remap certain accounts or category values to current ones. The second is that accounting categories are rarely an intuitive way to present financial data to non-accounting professionals, especially the public. Most organizations will want to map the underlying data to, for example, a service area perspective, or one oriented around initiatives. It may even be used by third parties such as media organizations.

The chart transformation services that purpose. It uses 2 data objects:

### Chart Transformation
This is just the container object for the set of transformations with the following simple fields:
* Name
* Properties

### Account Transformation
These are the instructions that actually define the mapping, with the following fields
* Chart Transformation ID
* From ID - the ID of the account that we are mapping from. If blank, this instruction gives the default account to map to (subject to the type constraint below).
* To ID - the ID of the account that we are mapping to.
* Percent - an integer representing the percentage split into the To account from the From account. The sum of all percentages for this From ID must be no greater than 100 (if less, the remainder maps to the default To account)
* Type - if the From ID is blank, this instruction is applied only to From accounts with this type.
