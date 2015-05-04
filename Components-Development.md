## Front-End Framework Overview
GBE public sites are implemented using a [ReactJS](https://facebook.github.io/react/docs/getting-started.html)/[Flux](https://facebook.github.io/flux/docs/overview.html#content)-based framework that delivers the site as a single-page app (SPA). The framework takes care of laying out all elements of the page, including display components, and also provides an interface for accessing data associated with a component without the need for the display component developer to work directly with server APIs. 

The code for the framework (as well as for built-in components) is located in the [gbe/resources/js directory](https://github.com/DemocracyApps/GBE/tree/master/gbe/resources/js), starting with app.js, which creates the top-level _Site_ React component.

The component hierarchy is straightforward. The _Site_ component is currently very bare bones - it includes a simple navigation menu with all the published pages of the site and a _BootstrapLayout_ component.

The [_BootstrapLayout_](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/components/BootstrapLayout.js) component uses the [layout definition](Layouts) for the current page to create a Bootstrap-based grid, then creates and includes the React components associated with the presentation components assigned to each of the grid cells.

Before instantiating the _Site_, app.js also sets up 5 stores that the React components can use (following the Flux paradigm):

* [ConfigStore](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/ConfigStore.js) - A read-only store containing any configuration information for the Site or its presentation components
* [StateStore](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/StateStore.js) - A store for component state information - see below
* [CardStore](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/CardStore.js) - A store for card data - see below for details on how components can access it.
* [DatasetStore](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/DataSetStore.js) - A read-only store for budget datasets. Components do not interact directly with this, rather they access datasets through the next store.
[DataModelStore](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/stores/DataModelStore.js) - A store for DataModels, which provide a representation of datasets and sets of datasets that are more easily consumable by components.

Rather than give an in-depth explanation of the React/Flux philosophy in general or the particular design decisions made here, I'll use some simple, but concrete component examples to document how the system works.

## SimpleCard

The SimpleCard component is extremely simple. It takes a single card and displays its title and body.

Here is the code for SimpleCard in full:

```jsx
import React from 'react';

var cardStore = require('../stores/CardStore');

var SimpleCard = React.createClass({

    propTypes: {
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
