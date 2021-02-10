The list view module (named "Power BI Embedded Content View" on the add module window), shows the list of items that the current user can see. If the user can access more than one workspace, the list is headed by a dropdown allowing to select the workspace.

The control renders a list of items linking to the "Content Page URL" specified on the [workspace registration settings](Register-the-workspace-on-DNN.md), passing the report/dashboard ID in the query string. 

![List view items](images/ListViewItems.png)

You can change the default selected workspace by accessing the advanced control settings.

![Advanced control settings](images/ListViewSettings.png)

## Modifying the look and feel of the control
To modify the look & feel of the control, you can specify the list view CSS styles on the skin files. 

The following HTML fragment can be used as reference:
```html
<div class="powerbiListView">
    <div class="dashboardsSection">
        <h4>Dashboards</h4>
        <ul>
            <li class="normal"><a href="reports?dashboardId=xxx">Regional Sales</a></li>
        </ul>
    </div>
    <div class="reportsSection">
        <h4>Reports</h4>
        <ul>
            <li class="normal"><a href="reports?reportId=yyy">US Sales Analysis</a></li>
        </ul>
    </div>
</div>
```

With some modifications, you can mimic the list of contents shown on the PowerBI.com portal as shown below.

![List view theming](images/ListViewTheming.png)

# Next steps
For other controls see:
* [Content view module](Content-view-module.md)
* [Datasource scheduler module](Datasource-scheduler-module.md)
* [Refresh history module](Refresh-history-module.md)