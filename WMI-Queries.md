# WMI Queries
## Overview
WMI Queries are written in WQL - a cut-down version of the standard SQL language specifically for reading information about the system through WMI (Windows Management Instrumentation). You can find the [WQL (SQL for WMI) Language Reference](https://msdn.microsoft.com/en-us/library/aa394606(v=vs.85).aspx) at Microsoft's MSDN site.

WPInfo does not support the full WQL language.

However, if what you want to display on the desktop is a value you get from WMI, WPInfo should be able to display it.
## Creating a Query
You can get to the WMI Query Editor in multiple ways - either from the Custom Data menu or by clicking the WMI Data item in the list of Data elements.

[[/images/WMIQueryEditor.png|WMI Query Editor]]

Click New to create a new WMI Query, and you can define the query. You'll set three pieces of information:
* Query Name - this is for you to identify the query later
* WMI Namespace - this is the (rather arbitrary) name of the collection of objects in which you want to run your query. Usually this is root\cimV2, so this is the default. Don't forget to change this if it's wrong.
* The WQL query - this should be a SELECT query, retrieving the data you want to display. A very common example might be "SELECT SerialNumber FROM Win32_Baseboard".

[[/images/WMIQueryEditor-New+Edit.png|WMI Query Editor - New or Edit Item]]

If your query is valid, the information will be retrieved and displayed as part of your text information.