## Server-Side Display Component Definition
A display component definition consists of two parts: a server definition and the actual JSX/Javascript code that implements the component on the client. This section focuses on the server-side definition.

On the server, a component definition consists of a simple JSON configuration file (see examples in the [definitions directory](https://github.com/DemocracyApps/GBE/tree/master/gbe/resources/definitions/components)). The configuration object contains 3 items:
* name - the name that will display for selection on a page.
* description - a description that will be displayed during configuration of the component.
* data - an array of data definitions, as described below.

Each data definition item consists of a tag, a name, a description, and a type. The name and description are used on the configuration page of a component. The type is the type of data that is being described: card, cardset, dataset or multidataset. The tag is used within the React component implementation to access the data (obviously different data definitions must have distinct tags).

This definition is used on the site administration pages to determine what information the user must configure for the component. It is also used to determine what data to transmit to the the front-end app and how to organize it.

The following is the component definition for the Multi-Year Table that is included out of the box. It is used to create a configuration form that lets the user select multiple datasets.

```json
{
  "name":"MultiYearTable",
  "description": "A table of budget items over multiple years.",
  "data": [
    {
      "tag":"alldata",
      "name":"Datasets for the MultiYearTable Show Card Set",
      "description":"Add datasets in any order - sequencing is handled by the front-end component.",
      "type":"multidataset"
    }
  ]
}
```

New components may be registered on the server in the _Components_ tab of the system administration section (i.e., you must be a superuser). In addition, you may place the definition JSON file in gbe/resources/definitions/components and the component will be automatically registered during server initialization (in the [system seeder](https://github.com/DemocracyApps/GBE/blob/master/gbe/database/seeds/SystemSeeder.php)). During development on your own instance of a server, re-initializing the system is straightforward. From the gbe subdirectory on the server, run:

     ./artisan migrate:rollback
     ./artisan migrate --seed


