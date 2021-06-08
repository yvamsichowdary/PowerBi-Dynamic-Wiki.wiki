| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Add or delete a report page](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/page-operations). |

With page operations API you can add and delete pages from a report during an embed session.
## Add Page
Add a new page to the report.
#### Definition

```JavaScript
/**
* @param displayName - set the display name for the new page.
*                      If not specified the display name would be Page#<NUM>
* @returns {Promise<Page>}
*/
addPage(displayName?: string): Promise<Page>;
```
The function returns a Page instance of the created page.

#### Code samples
```JavaScript
report.addPage("Sales").then((newPage) => {
    ...
});
```
## Delete Page
Delete a page from the report
#### Definition
Using a report instance:

```JavaScript
/**
* @param pageName - pageName is a unique identifier that's different
*                   from the display name and can be acquired from the getPages API
* @returns {Promise<void>}
*/
deletePage(pageName: string): Promise<void>;
```
Using a page instance:

```JavaScript
/**
* @returns {Promise<void>}
*/
delete(): Promise<void>;
```

The returned value is resolved after the page is deleted.
#### Code samples
Using a report instance:
```JavaScript
report.deletePage("ReportSection42a34dd163bc0cd05980").then(() => {
    // "ReportSection42a34dd163bc0cd05980" is an example for a pageName taken from the getPages API
    ...
});
```
Using a page instance:
```JavaScript
newPage.delete();
```

## Limitations
Page operations will work only after the report is loaded.
