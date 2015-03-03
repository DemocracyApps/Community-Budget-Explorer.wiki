## Welcome to the GBE wiki!
This project is in active development. If you are interested in helping or just following what's going on, head over to [Open Budgets Project Discussion List](https://groups.google.com/forum/?hl=en#!forum/open-budgets-project).

## Purpose

Build on the 2014 success of the [Asheville Budget Site](http://www.avlbudget.org) to offer a low-cost software-as-a-service version available not only to larger cities, but also to smaller municipalities and counties that have neither the IT staff nor the local developer community to pull it off by themselves.

## Work to be done

The problem breaks down into four basic pieces:

1. Processing the raw data & importing into the platform
2. Project setup and administration (per government organization)
3. Delivering data from the server to the front-end application (the client-server API)
4. The front-end budget application itself

We'll outline the problem and approach for each of these briefly below and link to the corresponding detailed section.

### Processing Raw Data
This is what makes providing this service expensive, so it's vital that we develop good tools for working with the raw spreadsheets, APIs, etc. in order to minimize the human time required to process things into the system.

Our basic approach here is to design a set of "canonical" CSV formats that we can import and then build tools to convert raw files into those canonical formats. The initial focus is on CSV input files.

See sections on [core data objects](Core-Data-Objects) and on [input processing](Input-Processing)

### Project Setup & Administration
There needs to be a fairly simple administrative interface that allows users to create an organization (e.g., a municipal government), configure/import chart-of-accounts information, configure presentation options and import data. 

More on this 

### Client-Server API
xx
Note that we could have encapsulated 3 and 4 into a single "budget application" piece. Breaking them up is deliberate, for reasons discussed below.

### Budget Application Front End
xx




