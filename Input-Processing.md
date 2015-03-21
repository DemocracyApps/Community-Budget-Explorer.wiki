# Overview
Converting the raw data provided by a government organization into a form that can be used in the GBE platform is the biggest challenge in making it easy to set up a budget site.

Our basic approach here is to design a set of "canonical" CSV formats that we can import into the platform and then to build tools to convert raw files into those canonical formats. 

# The Tool
We have implemented our data conversion utilities by adding a _gb:process_ command to Laravel's artisan command-line tool. The _gb:process_ command takes an input file, an output file and a JSON instruction file. Examples of both the data files and the instruction files can be found in the [sample_data directory](https://github.com/DemocracyApps/GBE/tree/master/sample_data/AVL2014) in the repository.

The instruction file consists of a header-specification (the exact header line to be written out to the final output file) and an array of "commands" that are applied to the input file. The commands form a pipeline, i.e., the output of one command becomes the input of the next. 

All of the commands are line-oriented, filtering or transforming the incoming lines to a set of output lines (although certain commands are able to operate on multiple lines at once).

s the input file to the output file. The commands 
# The Canonical Formats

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

