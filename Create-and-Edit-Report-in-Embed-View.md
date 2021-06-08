| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Create, edit, and save an embedded report](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/create-edit-report-embed-view?tabs=embed-for-your-customers). |

Power BI Embedded reports can now be created from a dataset in your own application.

## Embed Token

Relevant access token needed to create new report.

Token should have the following scopes: "Dataset.Read Workspace.Report.Create".

Find full article in [Microsoft Docs](https://docs.microsoft.com/en-us/azure/power-bi-embedded/power-bi-embedded-create-report-from-dataset)

## JavaScript to create a new blank report

```javascript
var embedCreateConfiguration = {
    accessToken: 'eyJ0eXAiO...Qron7qYpY9MI',
    embedUrl: 'https://embedded.powerbi.com/ReportEmbed',
    datasetId: '5dac7a4a-4452-46b3-99f6-a25915e0fe55',
};

// Grab the reference to the div HTML element that will host the report
var reportContainer = $('#reportContainer')[0];

// Create report
var report = powerbi.createReport(reportContainer, embedCreateConfiguration);
```

## Save new reports

The report will not actually be created until you call the save as operation. This can be done from file menu or from JavaScript.

```javascript
var saveAsParameters = {
    name: "newReport"
};

// SaveAs report
report.saveAs(saveAsParameters);
```

### Important

A new report is created only after save as is called. After you save, the canvas will still show the dataset in edit mode and not the report. You will need to reload the new report like you would any other report.

### Load the new report

In order to interact with the new report you need to embed it in the same way the application embeds a regular report, meaning, a new token must be issued specifically for the new report and then call the embed method.

```javascript
var embedConfiguration = {
    accessToken: 'eyJ0eXAiO...Qron7qYpY9MJ',
    embedUrl: 'https://embedded.powerbi.com/ReportEmbed',
    reportId: '5dac7a4a-4452-46b3-99f6-a25915e0fe54',
    viewMode: 'edit'
};

// Grab the reference to the div HTML element that will host the report
var reportContainer = $('#reportContainer')[0];

// Embed report
var report = powerbi.embed(reportContainer, embedConfiguration);
```

## Automate save and load of a new report using the "saved" event

Find full article in [Microsoft Docs](https://docs.microsoft.com/en-us/azure/power-bi-embedded/power-bi-embedded-create-report-from-dataset)

## Save report

call report.save to save user changes.
Works if you 

```javascript
await report.save();
```

## Check if the report is saved

Call report.isSaved to check if the report is saved.
Using this method can help customers to avoid losing unsaved changes.

```javascript
bool isSaved = await report.isSaved();
```
