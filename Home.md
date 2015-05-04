## Welcome to the GBE wiki!
This project is in active development. If you are interested in helping or just following what's going on, head over to [Open Budgets Project Discussion List](https://groups.google.com/forum/?hl=en#!forum/open-budgets-project) or join the budget discussion on the Code for Asheville budget Slack channel (join [here](http://www.codeforasheville.org/slack/).

### Wiki Organization
* [Purpose](https://github.com/DemocracyApps/GBE/wiki#purpose)
* [Work To Be Done](https://github.com/DemocracyApps/GBE/wiki#work-to-be-done)
* [Documentation](Documentation)

## Purpose

Build on the 2014 success of the [Asheville Budget Site](http://www.avlbudget.org) to offer a low-cost software-as-a-service version available not only to larger cities, but also to smaller municipalities and counties that have neither the IT staff nor the local developer community to pull it off by themselves. A second goal is to make the platform more usable by partners like local media or civic organizations.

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

More on this in the section on [Administration](Administration).

### Client-Server API

A basic API has been implemented and has been documented in the [Public Server API](Public-Server-API) section. This API serves a double purpose. It will be the primary method for getting data between the front-end and the server, which makes it easier to develop and test the server and client sides of the application independently. 

It is also intended to allow data to be shared between different servers. In fact, our hope is to collaborate with other organizations on the API specification so that data can be shared for inter-municipal and inter-regional comparison, even if the data resides on different instances of this platform or on similar platforms developed by others (we have started a collaboration with one other organization at [Open Community Finance Collaborative](http://www.opencfc.org)).

### Budget Application Public Pages
We are only beginning to think this through, but the hope is that the bulk of the front-end functionality be delivered through relatively independent components that can be placed on pages presented to the user. The goal here is (a) to make it easier for components to be developed independently of the rest of the platform, (b) make it easier for different projects to create at least somewhat different presentations of the underlying data, and (c) make the platform easier to extend.

More on this in the [Public Pages](Public-Pages) section.





