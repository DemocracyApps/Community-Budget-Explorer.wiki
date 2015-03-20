TBD

###Canonical CSV Format For Datasets
For now we will keep the canonical format very simple. It will consist of a header row (which is ignored) followed by an arbitrary number of data rows. Each data row consists of:

* Account Code
* Amount
* One or more category code columns, in the order established by the dataset definition

#### Possible Future Format

The canonical CSV format for a set of data items consists of a (required) header row, optional parameter rows (any row after the header can contain a new set of parameters, but especially the second row to set parameters for the rest of the file if other than the default), and an arbitrary number of data rows.

No parameter row is required. If not set, then the default format above is assumed. If a parameter row exists, then the following more general format is allowed:

* Account Code
* _nPeriods_ Data item columns (column labels specify period)
* _nCategories_ Category Code columns (column labels specify category type) 
* Arbitrary number of additional-properties columns that will be stored as name:value pairs, with the name given by the column header.

Parameter rows have 2 columns. The first contains the string "#GBE#", the second contains a JSON string with name:value pairs setting various parameters used in processing the file. For now the main parameters are _nCategories_ and _nPeriods_. Later we'll probably have things like whether accounts or categories should be created when unknown or ignored, or should cause an error. 

A parameter row may be occur on any row and will change settings for all subsequent rows.

