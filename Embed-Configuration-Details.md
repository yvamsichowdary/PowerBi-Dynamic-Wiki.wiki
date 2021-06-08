
| :information_source:  This wiki has been deprecated
|:-----------------------------------------|
All our Client APIs documentation and references can be found in the new [Power BI embedded analytics Client APIs](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/) documentation set.<br>For the content of this article see [Configure report settings](https://docs.microsoft.com/en-us/javascript/api/overview/powerbi/configure-report-settings). |

The embed configuration is an object that describes what and how to embed.
```
export interface IReportLoadConfiguration {
  accessToken: string;
  id: string;
  groupId?: string;
  settings?: ISettings;
  pageName?: string;
  filters?: ReportLevelFilters[];
  slicers?: ISlicer[];
  permissions?: Permissions;
  viewMode?: ViewMode;
  tokenType?: TokenType;
  bookmark?: IApplyBookmarkRequest;
  theme?: IReportTheme;
  contrastMode?:  ContrastMode;
}

export interface IReportCreateConfiguration {
  accessToken: string;
  datasetId: string;
  settings?: ISettings;
  tokenType?: TokenType;
}

export interface IDashboardLoadConfiguration {
  accessToken: string;
  id: string;
  pageView?: PageView;
  tokenType?: TokenType;
}

export interface ITileLoadConfiguration {
  accessToken: string;
  id: string;
  dashboardId: string;
  tokenType?: TokenType;
  width?: number;
  height?: number;
}
```
This object is used when calling `powerbi.embed(element, embedConfiguration)`. The type is needed to know what type of embed to instantiate and the embedUrl is needed to set the source of the iframe.

When embedding, the minimum requirements are to have a type, embedUrl, accessToken and id.  These can be specified in the embed configuration object as shown above or as attributes on the element which is why these properties are optional here.
Read more about AccessToken and TokenType in [Embedding Basics](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Embedding-Basics) section.

There are additional properties `settings`, `pageName`, and `filters`.

### Settings

1. **Panes**

    All of the panes in Power BI reports can be controlled with a single object:

    ```javascript
	var embedConfig = {
		...
		settings: {
			panes:{
				bookmarks: {
					visible: true
				},
				fields: {
					expanded: false
				},
				filters: {
					expanded: false,
					visible: true
				},
				pageNavigation: {
					visible: false
				},
				selection: {
					visible: true
				},
				syncSlicers: {
					visible: true
				},
				visualizations: {
					expanded: false
				}
			}
		}
	};
    ```
    Supported values:

    |                |     Visible     |     Expanded      | 
    |----------------|:---: |:---: |
    | bookmarks      |   ✔️       |      ❌     |  
    | fields         |    ✔️       |   ✔️        |  
    | filters        |   ✔️       |      ✔️     | 
    | pageNavigation |      ✔️    |    ❌       | 
    | selection      |    ✔️      |     ❌      |
    | syncSlicers    |     ✔️     |      ❌     |
    | visualizations |       ✔️   |     ✔️      |
    > Note: To show personal bookmarks under bookmarks pane, see [here](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Personal-Bookmarks).

2. **Bars**

    The visibility of the action bar can be controlled with the bars object.

    ```javascript
	var embedConfig = {
		...
		settings: {
			bars:{
				actionBar: {
					visible: true
				}
			}
		}
	};
    ```

    Alternatively, in view mode, it is also possible to use the actionBarEnabled url parameter:

    ```javascript
	var embedConfig = {
		...
            embedUrl: embedUrl + "&actionBarEnabled=true"
	};
    ```
    > Note: In view mode the action bar is only supported for "Embed for your organization".
    > 
    > For action bar in view mode it’s recommended to enable `UserStateReadWriteAll` permissions to your Azure AD application. 
    > This permission is required to allow end users to favorite the report and in order to enable [personal bookmarks](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Personal-Bookmarks) and [persistent filters](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Persistent-Filters).

3. **Filter Pane**

	FilterPane is enabled/visible by default but can be disabled/hidden by adding the attribute on the element or specifying the setting in the embed configuration:

	```html
	<div ... powerbi-settings-filter-pane-enabled="false"></div>
	```

	```javascript
	var embedConfig = {
		...
		settings: {
			filterPaneEnabled: false
		}
	};
	```
    > Note: filterPaneEnabled will be replaced by the new panes object, please avoid using them together.


4. **Page Navigation**

	Page navigation is enabled/visible by default but can be disabled/hidden by adding the attribute on the element or specifying the setting in the embed configuration:

	```html
	<div ... powerbi-settings-nav-content-pane-enabled="false"></div>
	```

	```javascript
	var embedConfig = {
		...
		settings: {
			navContentPaneEnabled: false
		}
	};
	```    
    > Note: navContentPaneEnabled will be replaced by the new panes object, please avoid using them together.

5. **Locale Settings**

	Locale settings are used to define the language and the formatting of the embedded report/dashboard. 
**language** defines the language that powerBI uses for localization.
**formatLocale** defines the text formatting that powerBI uses for dates, currency etc.

	```javascript
	var embedConfig = {
		...
		settings: {
			localeSettings: {
				language: "en",
				formatLocale: "es"
			}
		}
	};
	```

6. **Apply Bookmark on load**
Using bookmark on load feature you can apply a bookmark by name or by bookmark state.
Applying a bookmark by name assumes you have a bookmark with the given name saved in your report.
bookmark parameter is of type IApplyBookmarkRequest, which is defined as follows:

	```javascript
	type IApplyBookmarkRequest = IApplyBookmarkStateRequest | IApplyBookmarkByNameRequest;

	interface IApplyBookmarkStateRequest {
	    state: string;
	}

	interface IApplyBookmarkByNameRequest {
	    name: string;
	}
	```
	
	Examples

	```javascript
	let embedConfig = {
	    ...
	    bookmark: {
		name: "Bookmark4f76333c3ea205286501"
	    }
	};
	```
	
	```javascript
	let embedConfig = {
	    ...
	    bookmark: {
		state: bookmarkState
	    }
	};
	```

7. **Transparent Background**
By default, report background is white with gray margins.
If default background does not look good into your application, use transparent background settings as follows:

	```javascript
	let embedConfig = {
	    ...
	    settings: {
		background: models.BackgroundType.Transparent
	    }
	};
	```
	
	This way, You can give any style you want to the container div element, the report background will be transparent and the container div element will appear.

### Options

1. **Default Page**
By default the report will load the last modified page (i.e. the active page during the last save); however, this can be overwritten by specifying a specific page name.

	```javascript
	var embedConfig = {
	  ...
	  pageName: 'ReportSection3'
	};
	```

2. **Pre-applied Filters**
By default the report will load with the filters that are saved to the report; however, you can programmatically apply additional filters by setting the filters property.
For more information about filters visit https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Filters.

	```javascript
	var embedConfig = {
	  ...
	  filters: [...]
	};
	```
3. **Themes and High Contrast Mode**

	By default the report will load with the default theme, without contrast.
	You can choose to apply a theme or a contrast mode.

	```javascript
	var embedConfig = {
	  ...
	  theme: {themeJson: ...}
	};
	```
	You can learn more about themes by visiting  [Apply Report Themes section](https://github.com/yvamsichowdary/PowerBi-Dynamic-Wiki/wiki/Apply-Report-Themes#1-apply-theme-on-load).
	
	The contrast modes available are:
	```javascript
	export declare enum ContrastMode { 
		None = 0, 
		HighContrast1 = 1, 
		HighContrast2 = 2, 
		HighContrastBlack = 3, 
		HighContrastWhite = 4 
	}
	```
	The default is *None* but you can change it.
	
	```javascript
	var embedConfig = {
	  ...
	  contrastMode: models.contrastMode.HighContrast1
	};
	```
	> Note: if you supply both a theme and a contrast mode, only the contrast will be applied as they cannot be applied at the same time.

4. **Opening in Edit mode**
By default the report will loaded in View mode. To open a report in Edit mode, pass viewMode parameter as Edit and give relevant permissions.

	```javascript
	var embedConfig = {
	  ...
	  permissions: models.Permissions.All
	  viewMode: models.ViewMode.Edit
	```
	
	#### viewMode possible values

	View - Opens report in View mode.

	Edit - Opens report in Edit mode.

	#### permissions possible values

	Read - Allows view report only.

	ReadWrite - Allows view, Edit and Save report.

	Copy - Allows Save a copy of a report using Save As.

	Create - Allows creating a new report.

	All - Allows everything.

	> Note: permission passed in Load configuration works only if Embed Token acquired with relevant privileges.


	### Switching between View and Edit mode

	You can use the following JavaScript to switch into view mode, if you are in edit mode
	```javascript
	// Switch to view mode.
	report.switchMode("view");
	```
	
	You can use the following JavaScript to switch into edit mode, if you are in view mode
	```javascript
	// Switch to edit mode.
	report.switchMode("edit")
	```