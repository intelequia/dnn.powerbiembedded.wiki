The content view module has been designed to cover two different scenarios:

* Using it as a generic control to show the item ID passed as parameter in the query string of the page hosting the control
* Using it to show a specific report item on a page

## Generic content scenario
When using the [list view control](List-view-module), the links rendered on the items link to the "Content Page URL" specified on the [workspace registration settings](Register-the-workspace-on-DNN). To achieve the behavior of showing the content of selected link, just [drop a content view control](Deploying-components-to-the-portal) on that page. No other action is needed, because the control will render the report contents that the list view control specified in the query string. 

![Content view control](images/Screenshot1.png)

## Specific report scenario
If you are authoring a custom page and you want to embed a report in a specific placeholder, [drop a content view control](Deploying-components-to-the-portal) on it and open the advanced settings of the control to:

1. Select the **PowerBI Embedded Content View Settings** tab
2. On the Workspace settings section, select the Workspace containing the desired report
3. On the Content item dropdown, select the report

The rendered report will be the one selected on these settings, independently of the query string passed to the page. The user browsing the page will need access to the report to be able to see it, so for example, if you want to embed the report on a public page for unathenticated users, you need to specify the view permission to the "All Users" role through the [permissions management](Add-access-permissions-to-a-workspace-and-elements). 

![Content view workspace settings](images/ContentViewWorkspaceSettings.png)


## Content view advanced settings
On the control advanced settings, you can find these other settings:

### Behavior settings
* **Height**: allows to fix the height of the control in pixels
* **Filter pane visible**: shows/hides the filter pane, independently of the settings specified when authoring the report
* **Nav pane visible**: shows/hides the nav pane
* **Override visual header**: allows to override the visual header visibility specified when authoring the report
* **Visual header visible**: shows/hides the visual headers if the override visual header is checked
* **Hide Visualizers and Data when editing**: shows/hides the visualizers and data panes when editing the report
* **Toolbar visible**: shows/hides the toolbar with the refresh visual icon
* **Print visible**: shows/hides the print icon on the toolbar
* **Fullscreen visible**: show/hides the fullscreen icon on the toolbar
* **Reset to defaults visible**: show/hides the reset to default icon on the toolbar

### Row level security (RLS)
You can pass a value to the report by selecting one of the following values from the dropdown, so report authors can use the same report and deliver the [Row Level Security feature](https://docs.microsoft.com/en-us/power-bi/admin/service-admin-rls) by filtering the data with this parameter with the `username()` DAX function. 

The options are:
* **Username**: the current logged in username will be passed as identity to the report
* **Custom**: in combination with the "Custom user property" textbox, you can specify a pattern by using an expression. To include a user profile property on the pattern, use [PROFILE:PROPERTYNAME]. Combination of tokens are supported. Example: `[PROFILE:LOYALTYCARDID]@mydomain.com`



# Next steps
For more details on the controls, see:
* [List view module](List-view-module)
* [Content view module](Content-view-module)
* [Datasource scheduler module](Datasource-scheduler-module)
* [Refresh history module](Refresh-history-module)