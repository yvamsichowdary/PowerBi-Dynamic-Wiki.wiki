| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [updateSettings(ISettings)](https://docs.microsoft.com/en-us/javascript/api/powerbi/powerbi-client/report.report#updateSettings_ISettings_). |

As you may have read from the [Embed Configuration Details](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Embed-Configuration-Details) page, there are report-specific settings such as `filterPaneEnabled` and `navContentPaneEnabled` that can be set at load time. They can also be changed dynamically, as in the following example:

```javascript
const newSettings = {
  panes: {
    filters :{
      visible: false
    },
    pageNavigation:{
      visible: true
    }
  }
};

report.updateSettings(newSettings)
  .catch(error => { ... });
```