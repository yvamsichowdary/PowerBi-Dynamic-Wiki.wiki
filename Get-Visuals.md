| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Get pages and visuals](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/get-visuals). |

To get a list of visuals in a specific page, use the getVisuals async method on Page object.

```javascript
page.getVisuals().then(function(visuals) {
  ...
});
```

Example: get a list of visuals on the first page:

```javascript
report.getPages()
  .then(function (pages) {
    // Retrieve first page.
    var firstPage = pages[0];
 
    firstPage.getVisuals()
      .then(function (visuals) {
        console.log(visuals);
      })
  })
```