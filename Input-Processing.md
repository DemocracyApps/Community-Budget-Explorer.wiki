TBD

###Canonical CSV Format For Datasets
The canonical CSV format for a set of data items consists of a (required) header row, optional parameter rows (any row after the header can contain a new set of parameters, but especially the second row to set parameters for the rest of the file), and an arbitrary number of data rows.

The numbers of categories, data items and additional properties are variable and must be set either in the code that processes a data file or on one of the parameter rows

The columns are as follows:
* Account Code
* _nCategories_ Category Code columns (column labels specify category type) 
* _nPeriods_ Data item columns (column labels specify period)
* Arbitrary number of additional-properties columns that will be stored as name:value pairs, with the name given by the column header.

Parameter rows have 2 columns. The first contains the string "#GBE#", the second contains a JSON string with name:value pairs setting various parameters used in processing the file. For now the main parameters are _nCategories_ and _nPeriods_. Later we'll probably have things like whether accounts or categories should be created when unknown or ignored, or should cause an error. If no parameter row is set (and it's not set as part of the processing code, then the assumption is that both _nCategories_ and _nPeriods_ are 1.

A parameter row may be occur on any row and will change settings for all subsequent rows.

