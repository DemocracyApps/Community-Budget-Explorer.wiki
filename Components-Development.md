## Front-End Framework Overview
GBE public sites are implemented using a ReactJS/Flux-based framework that delivers the site as a single-page app (SPA). The framework takes care of all standard components of the page, including layout of components on the page, as well as providing an interface for accessing any data associated with a component without any need for the component developer to work directly with the server APIs. 

The code for the framework (as well as for built-in components) is located in the [gbe/resources/js directory](https://github.com/DemocracyApps/GBE/tree/master/gbe/resources/js) (which is transpiled via gulp into bundle.js in the public js directory), starting with app.js, which creates the top-level _Site_ React component.

The component hierarchy is straightforward. The _Site_ component is currently very bare bones - it has a simple navigation menu with all the published pages of the site and a _BootstrapLayout_ component.

The [_BootstrapLayout_](https://github.com/DemocracyApps/GBE/blob/master/gbe/resources/js/components/BootstrapLayout.js) component uses the [layout definition](Layouts) for the current page to create a Bootstrap-based grid, then creates and includes the React components associated with the presentation components assigned to each of the grid cells.