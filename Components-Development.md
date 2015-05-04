## Server-Side Display Component Definition
A display component definition consists of two parts: a server definition and the actual JSX/Javascript code that implements the component on the client. This section focuses on the server-side definition.

Right now, display components definitions are initialized during server initialization (in the [system seeder](https://github.com/DemocracyApps/GBE/blob/master/gbe/database/seeds/SystemSeeder.php)), so creating a new one requires re-initializing the system. This is straightforward; from the gbe subdirectory on the server, run:

     ./artisan migrate:rollback
     ./artisan migrate --seed

However, I expect to soon add the ability to upload new component definitions via the administrative interface.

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
## Front-End Framework
GBE public sites are implemented using a [ReactJS](https://facebook.github.io/react/docs/getting-started.html)/[Flux](https://facebook.github.io/flux/docs/overview.html#content)-based framework that delivers the site as a single-page app (SPA). The framework takes care of laying out all elements of the page, including display components, and also provides an interface for accessing data associated with a component without the need to work directly with server APIs. 

The code for the framework (as well as for built-in components) is located in the [gbe/resources/js directory](https://github.com/DemocracyApps/GBE/tree/master/gbe/resources/js), starting with ``app.js``, which creates the top-level ``Site`` React component.

### High-Level Overview
The framework tries to follow a fairly pure (perhaps extreme) version of the React/Flux philosophy briefly described [here](http://fastfedora.com/presentations/intro-to-react/#1). In particular:

1. All state changes are initiated by components (never by stores)
2. All state changes pass through the dispatcher and are stored in a state store outside the components
3. Re-rendering is controlled by a single component at the top and the entire app is re-rendered on any state change (although components may optimize performance through judicious use of ``shouldComponentUpdate``). 

An advantage of the last item is that components need not register for change events from any of the stores - only the ``Site`` component at the top of the hierarchy registers. 

The framework also makes use of another idea alluded to in the presentation linked above, but not detailed. Components do not work directly with datasets downloaded from the server. Rather they work with a derived structure called a ``DataModel`` that transforms the dataset into a form more usable directly by components. The ``DataModel`` also takes care of caching "assets" to avoid expensive recomputation whenever possible, as well as managing the process of integrating multiple datasets into a single array as they arrive asynchronously from the server. 
 
### Component Hierarchy
The component hierarchy is straightforward. The ``Site`` component is currently very bare bones - it includes a simple navigation menu with all the published pages of the site and a ``BootstrapLayout`` component.

The [``BootstrapLayout``](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/components/BootstrapLayout.js) component uses the [layout definition](Layouts) for the current page to create a Bootstrap-based grid, then creates and includes the React components associated with the presentation components assigned to each of the grid cells.

### Stores
Before instantiating the ``Site``, ``app.js`` also sets up 5 stores that the React components can use (following the Flux paradigm):

* [``ConfigStore``](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/ConfigStore.js) - A read-only store containing any configuration information for the Site or its presentation components
* [``StateStore``](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/StateStore.js) - A store for component state information - see below
* [``CardStore``](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/CardStore.js) - A store for card data - see below for details on how components can access it.
* [``DatasetStore``](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/DataSetStore.js) - A read-only store for budget datasets. Components do not interact directly with this, rather they access datasets through the next store.
* [``DataModelStore``](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/DataModelStore.js) - A store for ``DataModel``s, which provide a representation of datasets and sets of datasets that are more easily consumable by components.

## Client-Side Display Component Definition
We'll use some simple, but concrete component examples to document how display components are to be implemented.

### SimpleCard

The ``SimpleCard`` component is extremely simple. It takes a single card and displays its title and body.

Here is the code for ``SimpleCard`` in full:

```jsx
import React from 'react';
var cardStore = require('../stores/CardStore');

var SimpleCard = React.createClass({

    propTypes: {
        key: React.PropTypes.number.isRequired,
        data: React.PropTypes.object.isRequired,
        stateId: React.PropTypes.number.isRequired
    },

    render: function() {
        var card = cardStore.getCard(this.props.data['mycard'].ids[0]);
        if (card == undefined) {
            return <div key={this.props.key}>SimpleCard loading ...</div>
        }
        else {
            return (
                <div key={this.props.key}>
                    <h1> {card.title} </h1>

                    <p> {card.body} </p>
                </div>
            );
        }
    }
});

export default SimpleCard;
```
The ``propTypes`` property is standard for every GBE display component. It contains three items: ``key``, ``data`` and ``stateId``. Since ``SimpleCard`` doesn't actually make use of ``stateId``, we'll leave discussion of it for later. 

The ``key`` property is always provided to the component by ``BootstrapLayout`` - it should be assigned to a ``key`` property in the top-level element rendered by the component. This is used by React - failing to provide it will cause warnings when the code is run.

The ``data`` property is a hash (by the tag specified in the component definition JSON file) containing information the component needs to access the data elements it will use (cards, cardsets, datasets and multidatasets). In the case of a card or cardset, ``this.props.data['tag'].ids`` is an array of IDs of the cards it needs. If the component has requested a cardset, the array will be in the order set on the server. 

Cards are accessed from the ``CardStore``, as shown in the code. At this point, all cards are downloaded at the same time as the page itself, so ``cardStore.getCard()`` should not actually return ``undefined``, but this may change in the future. It is important that the React component always have a reasonable behavior for the render method when no data is available. 

### SlideShow

The ``SlideShow`` component is very similar to ``SimpleCard``. It receives a card set, rather than a single card, but this doesn't actually change the interface to the data. 

The ``SlideShow`` component is, however, a useful example of a React component built on top of functionality provided by an outside library (here a jQuery plugin called _FlexSlider_). 

### MultiYearTable

The ``MultiYearTable`` component illustrates two important aspects of the front-end framework: the ``DataModel`` interface and our method for handling interactivity that requires state. The code can be viewed [here](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/components/MultiYearTable.js).


