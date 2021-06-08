| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Embedding a Power BI report with mobile layout](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/mobile). |

If you are interested on integrating Power BI Embedded in a mobile application, you can use the following capabilities to enhance your project.

# Embed a report in mobile layout 
First you will need to [create a report with mobile layout using Power BI desktop](https://docs.microsoft.com/en-us/power-bi/desktop-create-phone-report).
After you created the report you can embed it using JavaScript SDK.
In order to decide in which layout to embed, use the layoutType property of settings in embed configuration.

**There are two layout types dedicated to mobile devices:**
1. MobilePortrait - Optimized for portrait view (This is the mobile layout you created on Power BI desktop)
2. MobileLandscape - Optimized for landscape view. This layout looks like the regular report layout.

***The layout will be determined by this property regardless of the device actual orientation**

### Load a report in mobile layout Example:
```javascript
// Get models. models contains enums that can be used.
var models = window['powerbi-client'].models;

var embedConfiguration = {
	type: 'report',
	id: '5dac7a4a-4452-46b3-99f6-a25915e0fe55',
	embedUrl: 'https://app.powerbi.com/reportEmbed',
	tokenType: models.TokenType.Embed,
	accessToken: 'h4...rf',
	settings: {
            layoutType: models.LayoutType.MobilePortrait
        }
};
```

You can also change the layout type after loading a report using updateSettings
### Change layout example:
```javascript
const newSettings = {
    layoutType: models.LayoutType.MobileLandscape
};

report.updateSettings(newSettings);
```

**Note**  
After the report initial load, changing to report mobile layout is supported only if mobile layout (portrait/landscape) has been set into the initial embedding configuration object. Otherwise, you must call `powerbi.reset(HTMLElement)` to remove the iframe, and then call `powerbi.embed(...)` using the same container and having this time the mobile layout setting defined on the embedded configuration object.

You can check if a page has a specific layout using the hasLayout method
### Using hasLayout example:
```javascript
report.getPages().then(function (pages) {
    pages[0].hasLayout(models.LayoutType.MobilePortrait).then(function (hasLayout) {
        Log.log(hasLayout);
    })
});
```

HasLayout returns a boolean.

### Swipe events
When embedding a report in mobile layout you can listen on swipe events and trigger custom behavior.
There are two swipe events, 'swipeStart' & 'swipeEnd' both implement the ISwipeEvent interface:

```javascript
interface ISwipeEvent {
  currentPosition: IPosition;
  startPosition: IPosition;
}

interface IPosition {
  x: number;
  y: number;
}
```
Example of using swipe events:

```javascript
report.on("swipeEnd", function(event) {
    const swipeEndEvent = event.detail.swipeEvent;
    if (swipeEndEvent.currentPosition.x < swipeEndEvent.startPosition.x) {
        Log.logText("Swipe left detected");
    }
});
```

**Notes**
* You can use [phased loading](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Phased-Embedding-API) in order to use hasLayout before loading the report.
* If you try to embed a report page with MobilePortrait layout and the page does not have a mobile layout, the page will be loaded with MobileLandscape layout.
* if you want to change page while on mobile layouts it is recommended that you use report.setPage.

# Embed report with custom layout
You can harness the power of [report embed custom layout](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Custom-Layout) to create customized layouts that are optimized for mobile display. 

# Embed dashboard in one column view
The recommended way to embed dashboard in a mobile device is by using "one column" view. This embeds the dashboard tiles in one single column which best fits mobile display.

### Embedding dashboard in one column example:
```javascript
// Get models. models contains enums that can be used.
var models = window['powerbi-client'].models;

var embedConfiguration = {
	type: 'dashboard',
	id: '5dac7a4a-4452-46b3-99f6-a25915e0fe54',
	embedUrl: 'https://app.powerbi.com/dashboardEmbed',
	tokenType: models.TokenType.Embed,
	accessToken: 'h4...rf',
        pageView: "oneColumn"
};

var $dashboardContainer = $('#dashboardContainer');
var dashboard = powerbi.embed($dashboardContainer.get(0), embedConfiguration);
```