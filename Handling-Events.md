| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [How to handle events](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/handle-events). |

An embedded component will emit events after a command invoked on it has been executed and the operation has completed.  These commands could be sent programmatically through the SDK or from the user directly interacting with the report.

For example, a user can manually change pages by using the built-in page navigation and clicking on the buttons, or you can programmatically change the page by sending the correct postMessage.  In both cases a `pageChanged` event will occur.  The events are simulated and emitted from the containing DOM element so you can use the framework of your choice to bind to these.

### Full list of events and their response values

All Embeds

```
error
	This is the structure of the error object:

        interface IError {
           message: string; // A general message that describes the operation that failed (example: "Could not set page")
           detailedMessage?: string; // Detailed message that describes the error
           errorCode?: string;  //  Short message that describes the error
           level?: TraceType; // The level of the error (example: 'Fatal')
           technicalDetails?: ITechnicalDetails;
        }

        interface ITechnicalDetails {
           requestId?: string; // Id for debugging - should be provided when reporting a bug
        }
       
        Note, that only "message" property is required, other properties may be undefined.

```

Reports

```
loaded
	configuration
rendered
	Called when a report is fully rendered. For example, if all visuals are rendered on loading report or after user interaction.

pageChanged
	newPage: Page

dataSelected
	report: Report
	page: Page
	visual: IVisual
	filters: IFilter[]
	dataPoints: (Array of data points)
		each point has:
		1) **identity** array
		2) **values** array

commandTriggered
       Raised when end user clicks on extension command.
       [Menu Commands Extension](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Menu-Commands-Extension)

buttonClicked
       Raised when a user clicks on a Report button
       Contains:
         id: string
         title?: string
         type?: string (type of button)
         bookmark?: string

visualRendered
       Raised when a visual is rendered (requires setting visualRenderedEvents to true in the settings object)
       Contains:
         name: string
```

Dashboards

```
tileClicked
       Raised when end user clicks a tile. tileClicked event is not raised for pinned live pages.
       Event properties are:
           tileId: id of clicked tile.
           reportEmbedUrl: Embed Url of the original report the tile created from (if any)
           pageName: name of the page the tile created from (if any)
           navigationUrl: Url which will be opened in powerbi.com if user clicks a tile.
```

### Example
You must wait for the report to be fully loaded before you can send commands to it.  This is very similar to waiting for the DOM to be ready before attempting to take action on the elements. In order to do this you must listen for the loaded event and then issue new commands:

```typescript
report.on('loaded', function(event)
{
	report.getPages().then(function(pages)
	{
		this.reportPages = pages;
	});
});
```