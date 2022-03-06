
When using My SQL Workbench 8.0.28 winx64, note the following:
* When importing csv data, use cp1250 instead of utf-8. The import in Workbench seems to silently bomb when using utf-8. 