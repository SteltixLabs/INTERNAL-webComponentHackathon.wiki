**JET Component File Structure**

- loader.js A RequireJS module defining the composite dependencies for its metadata, View, ViewModel, and CSS. The CSS is loaded via a RequireJS CSS plugin which allows CSS files to be loaded with the 'css!'' prefix. Ensure that the plugin path mapping is defined in your RequireJS config in order to use this prefix. This file also registers the composite tagName. See the packaging and registration section of the API doc for more info on defining a composite module.

`define(['ojs/ojcore', 'text!./overview-card.html', './overview-card', 'text!./overview-card.json', 'css!./overview-card.css', 'ojs/ojcomposite'], function (oj, view, viewModel, metadata) {`
        `oj.Composite.register('overview-card', {`
            `view: {inline: view},`
            `viewModel: {inline: viewModel},`
            `metadata: {inline: JSON.parse(metadata)}`
        `});`
    `}   `
`);`


- component.json The composite metadata file defining its available properties and methods. This sample does not include any public methods. See the Nested composite demo for an example of metadata defining methods. This sample includes metadata for demo purposes that is not required at run time. See the metadata section of the API doc for the minimal set of fields needed by the composite at run time.

`{`
    `"name": "overview-card",`
    `"description": "Overview card",`
    `"version": "1.0.0",`
    `"properties":  {`
        `"name": {`
            `"type": "string"`
        `},`
        `"maincolor": {`
            `"type": "string"`
        `},`
        `"highlight": {`
            `"type": "string"`
        `},`
        `"observables": {`
            `"type": "object"`
        `},`
        `"clicked": {`
            `"type": "function"`
        `},`
        `"icon": {`
            `"type": "string"`
        `}`
    `}`
`}`

- view.html The View for the composite. This is html with ko and custom components.

`<div class="overview-card  oj-flex" data-bind="style: {'background-color': maincolor}, click: clicked">`
  `<div class="overview-card-count oj-flex-item oj-md-5 oj-sm-12">`
      `<h3 data-bind="text: count"></h3>`
  `</div>`
  `<div class="overview-card-icon oj-flex-item oj-md-2 oj-sm-12">`
    `<h3 class="fa" data-bind="css: icon" aria-hidden="true"></h3>`
  `</div>`
  `<div data-bind="style: {'background-color': highlight}, text: name" class="small-box-footer oj-flex-item oj-sm-12"></div>`
`</div>`


- viewModel.js The ViewModel for the composite where methods publicly available on the composite DOM element and previously defined in the composite metadata are defined. Custom events would also be fired here. See the Nested composite demo for an example of these two features. The ViewModel is also where callback methods called at various stages of the composite component's lifecycle can be defined and custom events can be fired.

`define(['knockout'], `
    `function(ko) {`
        `function model(context) {`
            `var self = this;`
            
            `self.maincolor = "black";`
            `self.highlight = "#00ADD7";`
            `self.name = "Default";`
            `self.icon = "";`
            
            `self.count = ko.observable(0);`
            
            `self.clicked = function() {`
                `console.error("No route set");`
            `}`
            
            `context.props.then(function(properties) {`
                `if (properties.maincolor) `
                    `self.maincolor = properties.maincolor;`
                `if (properties.highlight) `
                    `self.highlight = properties.highlight;`
                `if (properties.name)`
                    `self.name = properties.name;`
                `if (properties.observables) `
                    `self.count = properties.observables.count;`
                `if (properties.clicked)`
                    `self.clicked = properties.clicked;`
                `if (properties.icon)`
                    `self.icon = properties.icon;`
            `});`
        `}`
        `return model;`
    `}`
`);`


- styles.css The custom styling for this composite. Note that CSS will not be scoped to the composite component and selectors will need to be appropriately selective.


`.overview-card {`
    `padding: 0px;`
    `font-family: 'Source Sans Pro',sans-serif;`
    `color: white;`
    `cursor: pointer;`
`}`

`.overview-card-count, .overview-card-icon {`
    `padding-left: 10px;    `
    `padding-right: 10px;    `
`}`

`.overview-card h3 {`
    `font-size: 28px;`
    `font-weight: 700;`
    `box-sizing: border-box;`
    `color: inherit;`
`}`

`.overview-card .small-box-footer {`
    `display: block;`
    `padding: 3px 0px 3px 0px;`
    `text-align: center;`
    `font-weight: 400;`
    `font-size: 14px;`
    `cursor: pointer;`
`}`

`overview-card {`
    `margin: 10px;`
`}`
