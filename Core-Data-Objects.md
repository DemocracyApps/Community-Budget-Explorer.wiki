# Overview
This page describes the key data structures that underlie the GBE. The goal here is a set of structures that are general enough that they can describe budget and other financial data from a wide range of government organizations while remaining simple enough to work with easily.

Obviously, in addition to the data structures below, there are structures related to individual users and accounts. These are treated separately. The data structures here are the ones most likely to be exposed publicly (and to the front-end interface) via an API.

### Common Fields
All of the data structures below include an ID and most of them also include timestamps that track when an object was created or updated. These will not be indicated below.

Many of the data structures below also include a field called 'Properties'. This is just a store (persisted as a JSON string) containing name:value pairs. Where included these will be listed below.

# Organizations
At the root of a site on the GBE platform is an organization for which we are presenting financial information, generally a municipal or county government. The information here is simple:

* Name
* Description
* Properties

# Accounts and Categories
As in any accounting system, we want to separate information about the structure of the data from the data itself. This is accomplished by tying individual data items into a chart of accounts.

## Chart of Accounts

* Organization ID
* Properties

For now there is a single chart of accounts per organization.

## Account

* Chart ID
* Account Code
* Account Name
* Account Type
* Properties

The account type is an integer code for the standard account type categories (revenue, expense, asset, liability, equity, contra-account). 

A data item may only have one account code.

## Account Category
* Name
* Chart ID
* Description
* Properties

## Account Category Value
* Name
* Code
* Account Category ID
* Properties

A data item can have values for multiple categories. As an example, a line item might have an account of office supplies along with categories for fund, department, division, project, etc.

# Data Sets
In order to present budget data for the public to view and interact with, we must be able to import a set of data provided by a government. This may range from a large collection of individual transactions to a very high-level summary by category of government spending or revenues. We will use 2 structures to describe everything in this range.

## DataItem
This is an individual record, e.g., an actual or budget amount for a specific account or even an individual transaction. 
* Amount
* Year
* Month
* Day
* Account ID
* Category IDs (see below)
* Dataset ID
* Properties

Most datasets tag data items with multiple categories so that the Category IDs above actually involve an array. There are various ways to handle this - in the current implementation we plan to store the first 3 as individual columns (to facilitate queries) and the remainder in a spill column with a JSON array string. The category types being referred to can be looked up via the category ID, but, as described below, the DataSet will establish the order to be used for the array.

###Canonical CSV Format
The canonical CSV format for a set of data items consists of a (required) header row, optional parameter rows (any row after the header can contain a new set of parameters, but especially the second row to set parameters for the rest of the file), and an arbitrary number of data rows.

The numbers of categories, data items and additional properties are variable and must be set either in the code that processes a data file or on one of the parameter rows

The columns are as follows:
* Account Code
* _nCategories_ Category Code columns (column labels specify category type) 
* _nPeriods_ Data item columns (column labels specify period)
* Arbitrary number of additional-properties columns that will be stored as name:value pairs, with the name given by the column header.

Parameter rows have 2 columns. The first contains the string "#GBE#", the second contains a JSON string with name:value pairs setting various parameters used in processing the file. For now the main parameters are _nCategories_ and _nPeriods_. Later we'll probably have things like whether accounts or categories should be created when unknown or ignored, or should cause an error. If no parameter row is set (and it's not set as part of the processing code, then the assumption is that both _nCategories_ and _nPeriods_ are 1.

A parameter row may be occur on any row and will change settings for all subsequent rows.

## DataSet
A DataSet connects all the items associated with a single uploaded dataset, tying them into a specific chart of accounts and organization, and making it easy to replace with updated data. The DataSet structure contains at least the following fields:

* Organization ID
* Chart of Accounts ID
* Granularity (Annual, Monthly, or Daily - of course daily data may contain multiple transactions, but we don't track by time)
* Earliest Date
* Latest Date
* Description
* Created at date/time
* Modified date/time
* Properties
* Category Order (an array of category type IDs in the order categories appear in the dataset).

The category order field is a compromise between the amount of information required for individual data items and over-rigidity if we were to specify order at the chart of accounts level (which would make it very hard to change the default order of categories). In the vast majority of cases a dataset will be replaced rather than updated and so there's no need to worry about how to change the order of categories.


