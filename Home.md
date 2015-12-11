# Welcome to the Maintenance AVL wiki!<br>
This wiki is meant for tech support and dev team only.

## Links
[AVL Site (Internal)](http://webapps.wsdot.loc/Maintenance/management/WinterOperations/Map.aspx)<br>
[AVL QA Site (Internal)](http://webapps.wsdot.loc/Maintenance/management/WinterOperations/Map.aspx)<br>
[LTI API](http://wsdot.loctech.com/LTIWebService/Query.asmx)<br>
[LTI Reports](http://wsdot.loctech.com/NavigoReports/login.aspx?ReturnUrl=%2fNavigoReports%2fdefault.aspx)<br>
[LTI Web Map](http://wsdot.loctech.com/navigoexplorer/default.htm)<br>
[LTI Admin Tools](http://wsdot.loctech.com/admintools/login.aspx)<br>
[LTI FTP Site - Requires Creds](ftp://ftp.loctech.com/Applications/)<br>

## AVL/GPS Data
* Delta position data is acquired every 15 seconds by LT6
* This includes the basic string of information such as date/time/location
* Data is sent to LocTech every 2 minutes and processed
* LocTech Record Puller runs every 2 minutes internally, grabs records and compares, inserts any deltas
* LocTech Location Processor runs following

## Basic Troubleshooting
### Truck Labels
Truck Labels under "Modems" need to exactly match "Vendor ID" in AVL internal site
### 
