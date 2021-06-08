| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Sort a visual by a target data field](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/sort-visuals-by). |

Use sortBy API to sort the target visual by one of its data fields

By using sort visual by API you can sort a single visual by one of its data fields, and control the direction of the sort.
The data fields that the visual can be sorted by, can be found in the visual’s option menu under sort by menu command.

![Sort_visual_by](https://user-images.githubusercontent.com/53305548/64335380-5a3d3f80-cfe3-11e9-804b-792916f26323.png)
## Definitions

```javascript
export enum SortDirection {
  Ascending = 1,
  Descending = 2,
}
```
SortDirection enum defines the sort direction - ascending/descending.

```javascript
export interface ISortByVisualRequest {
  orderBy: ITarget;
  direction: SortDirection;
}
```
ISortByVisualRequest interface defines a sort request for the target visual.
* orderBy: the target data field of the sort, [learn more about constructing data fields](https://github.com/microsoft/powerbi-report-authoring/wiki/Data-binding#constructing-data-fields). 
* direction: the direction of the sort ascending/descending.

## Functionality
Sort a visual by request which includes target data field and direction.
```javascript
visual.sortBy(request).catch(errors => {
    ...
});
```

### Code sample
```javascript
report.getPages()
  .then(function (pages) {

      // Retrieve active page.
      var activePage = pages.find(function (page) {
          return page.isActive
      });

      activePage.getVisuals()
        .then(function (visuals) {

            // Retrieve the target visual. (replace "VisualContainer1" with the requested visual name)
            var visual = visuals.find(function (visual) {
                return visual.name == "VisualContainer1";
            });

            const request = {
                // The target data field of the sort
                orderBy: {
                    table: "SalesFact",
                    measure: "Total Category Volume"
                },
                // Sort direction
                direction: 2 // models.SortDirection.Descending
            };

            visual.sortBy(request)
                .catch(errors => {
                    // Handle error
                    console.log(errors);
                });
        });
  });
```