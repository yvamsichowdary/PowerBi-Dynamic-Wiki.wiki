| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Use phased embedding](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/phased-embedding). |

## Background

Usally the loading of an embedded artifact is done using `powerbi.embed`. 

```javascript
var config = {
    type: 'report',
    tokenType: TokenType.Embed ,// or TokenType.Aad
    accessToken: ...,
    embedUrl: ...,
    id: ...,
    ...
};
 
// Get a reference to the embedded report HTML element
var embedContainer = $('#embedContainer')[0];
 
// Embed the report and display it within the div container.
var report = powerbi.embed(embedContainer, config);
```

Once called, the embedded object is loaded in front of the end-user, and any interaction with the object is done while shown to the end-user.

To improve the end-user experience and provide more flexibility for developers, we have extended this flow with API calls that adds phases to the embedding process for report embed.

## Load
`powerbi.load(...)` allows you to stop the report from rendering, and to interact with the report before the end-user can see the results. 

For example, you can use it to get pages and then decide which page to show the end-user.

This function requires an `HTML element` and an `IEmbedConfiguration` object (See [Embedding Configuration](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Embed-Configuration-Details)) similar to `powerbi.embed(...)`.

```javascript
// Building the config object
var config = {
    type: 'report',
    tokenType: TokenType.Embed,
    accessToken: ...,
    embedUrl: ...,
    id: ...,
    ...
};
 
// Get a reference to the embedded report HTML element
var embedContainer = $('#embedContainer')[0];
 
// Embed the report and display it within the div container.
var report = powerbi.load(embedContainer, config);

...
report.on("loaded", function() {
    var pages = report.getPages();
    ...
}
```

Once the load is completed, a ```'loaded'``` event will be fired (see [Handling Events](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Handling-Events#full-list-of-events-and-their-response-values)). 

## Render
Finally, in case you used ```powerbi.load()```, you will need to use ```report.render()``` to continue the report rendering.

A ```'rendered'``` event will be fired once the render is completed (see [Handling Events](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Handling-Events#full-list-of-events-and-their-response-values)).


```javascript
report.on('loaded', function() {
   // Now we can call render()
   report.render();
});

report.on('rendered', () => {
   // rendered handler
});
```

## Phased embedding example

```javascript
const config = {
...
};

var report = powerbi.load(config);

report.on('loaded',async () => {
    await report.setFilters(fitlers);
    report.render();
});
```

## Supported APIs:

* [Visuals](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Get-Visuals) - Get page visuals.
* [Themes](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Apply-Report-Themes) - Apply report theme.
* [Filters](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Filters) - Set, get and reset for all level filters (report, page and visual). 
* [Slicers](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Slicers) - Set and get slicers state.
* [Page navigation](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Page-Navigation) - Report set page and page set active and report get pages.
* [Update settings](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Update-Settings)
* [Bookmarks](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Bookmarks) - Get and apply bookmark (capture bookmarks is not supported).
