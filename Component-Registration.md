## Server-Side Display Component Definition
A display component definition consists of two parts: a server definition and the actual JSX/Javascript code that implements the component on the client. This section focuses on the server-side definition.

On the server, a component definition consists of a simple JSON configuration file (see examples in the [definitions directory](https://github.com/DemocracyApps/GBE/tree/master/gbe/resources/definitions/components)). The configuration object contains 3 items:
* name - the name that will display for selection on a page.
* description - a description that will be displayed during configuration of the component.
* data - an array of data definitions, as described below.
* props - an array of property definitions, described below.
* state - an array of state variables, for future use.

Each data definition item consists of a tag, a name, a description, and a type. The name and description are used on the configuration page of a component. The type is the type of data that is being described: card, cardset, dataset or multidataset. The tag is used within the React component implementation to access the data (obviously different data definitions must have distinct tags).

This definition is used on the site administration pages to determine what information the user must configure for the component. It is also used to determine what data to transmit to the the front-end app and how to organize it.

The following is the component definition for the BarchartExplorer that is included out of the box. It is a generalization of the interactive barchart on the 2014 avlbudget.org.

```json
{
  "name":"BarchartExplorer",
  "description": "Interactive barchart for exploring hierarchical datasets. Takes a single dataset or multiple datasets plus a function reduce them to a single set.",
  "data": [
    {
      "tag":"mydatasets",
      "name":"Datasets for the BarchartExplorer",
      "description":"Add datasets in any order - sequencing is handled automatically.",
      "type":"multidataset"
    }
  ],
  "props": {
    "max_items": {
      "value": 10,
      "configurable": false
    },
    "reduce": {
      "value": "absolute_change",
      "configurable": true,
      "label": "Select reduction method",
      "type":"select",
      "options": [
        {
          "name": "None",
          "value": "none",
          "description": "No reduction, using a single dataset."
        },
        {
          "name": "Absolute Change",
          "value": "absolute_change",
          "description": "Value difference between a later and earlier period. Max of 2 datasets."
        },
        {
          "name": "Percent Change",
          "value": "percent_change",
          "description": "Percentage difference between a later and earlier period. Max of 2 datasets."
        },
        {
          "name": "Average",
          "value": "average",
          "description": "Average of arbitrary number of datasets"
        }
      ]
    }
  },
  "state": {

  }
}```
The props array is particularly useful for creating properties that the user can configure for a particular use of the component. If ``configurable`` is set to true, the configuration page for the component will automatically generate a dialog for the property. Right now only the select type is supported.

New components may be registered on the server in the _Components_ tab of the system administration section (i.e., you must be a superuser). In addition, you may place the definition JSON file in gbe/resources/definitions/components and the component will be automatically registered during server initialization (in the [system seeder](https://github.com/DemocracyApps/GBE/blob/master/gbe/database/seeds/SystemSeeder.php)). During development on your own instance of a server, re-initializing the system is straightforward. From the gbe subdirectory on the server, run:

     ./artisan migrate:rollback
     ./artisan migrate --seed


