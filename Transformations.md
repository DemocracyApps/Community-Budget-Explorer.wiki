In general, the accounts and categories that are used operationally are not ideal for presenting budget information. For example, the City of Asheville presents its budget via _service areas_ rather than funds. 

This requires the ability for the user to create a mapping between the existing classification and a new one. Most such mapping are likely to be fairly simple - a rearrangement of high-level categories, some renaming. However, media and citizens could potentially come up with more complicated ones.

One of the challenges here is that, at least judging from the Asheville data, we are not necessarily given an explicit hierarchy. Asheville gives us a set of files defining various categories, but not the associations between them. Those must be inferred from the actual data. There may be other cases, however, where we do get that information explicitly.

Here's how I think the process of building a transformation should happen. It starts when a user (site owner) indicates that they want to build a transformation:

1. User indicates whether they are building from the original data or a previous transformation
2. If original data, we determine whether an association map is available for that government (later there may be multiple dataset types, but leave that for now). If not:
3. Give the user the button to build the association map - perhaps later we'll allow them to exclude datasets or do something else, but at this point I just want to indicate
4. If there is an association map, tell them we found one and use it.
5. Use jsTree as the selection side of things. Give them a hierarchy - their job is to move 100% of the items to the right. Not sure what to use on the right. Something selectable that indicates the target position. Give them the following commands: Move into (takes indicated node and moves it over, preserving hierarchy below it), Merge into (move all children into the selected node, dropping the indicated node itself), Move into and rename (same)
6. Let them do any renaming they want on the right side.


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
