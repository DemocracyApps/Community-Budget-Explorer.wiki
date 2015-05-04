
## Implementing Client-Side Display Components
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

The ``SlideShow`` component is very similar to ``SimpleCard``. It receives a card set, rather than a single card, but this doesn't actually change the interface to the data (view the source code [here](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/components/SlideShow.js)).

The ``SlideShow`` component is, however, a useful example of a React component built on top of functionality provided by an outside library (here a jQuery plugin called _FlexSlider_). Note the need to call ``flexslider()`` on the component both on initial mount and after every update.

### MultiYearTable

The ``MultiYearTable`` component illustrates two more advanced key aspects of the front-end framework: the ``DataModel`` interface and our method for handling interactivity that requires state. The code can be viewed [here](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/components/MultiYearTable.js).

``MultiYearTable`` creates a simple table with all the rows of data associated with a multi-year dataset. It specifies a sub-set of categories that are to be maintained. The data is aggregated over all other categories (except 'Account' - see note at the end of this page). It also restricts to just Expense and Revenue accounts and shows only one or the other at a time. In addition to the table, the component presents the user with a drop-down to toggle between revenue and expense data.

#### Properties
Properties here fall into two groups: the ones that are standard for all display components (``key``, ``data``, and ``stateId``) and those that are specific to this component, which are set locally.

_IMPORTANT NOTE_: There will obviously be cases where component-specific properties will need to be set on the server. I have not yet implemented this within the administrative interface, but I expect to pass down through something like a ``componentProps`` property, just as the component data is passed in. This is relatively easy, but I want to have a specific requirement for this before doing it. Let [me](https://github.com/ejaxon) know if you have need of this.


#### DataModel Interface

The DataModel interface 
