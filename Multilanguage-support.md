The modules have been localized to:
* English
* Spanish
* German
 
While the module UI is one part of the localization, the other part is localizing the report and dashboards names and its contents. Since Power BI actually lacks of multilanguage support when authoring reports, this has been accomplished by:

1. On PowerBI.com, author or publish a report, and change the report name to "XXX_[ISO Language Code]" i.e. `MyReport_en-US`
2. This report will be only rendered on the list view control if the current locale is "en-US"
3. Copy the report on PowerBI.com with a name with another ISO language code in the name, i.e. `MyReport_es-ES`, and change the labels on the report to Spanish. This report will only be shown on the list view control when the current locale is "es-ES"

Notes:
* The "_[ISO Language Code]" will be automatically removed from the name of the report when showing it on the list view control
* The reports with different "_[ISO language Code]" than the current locale of the user browsing the site will not be shown in the list view control