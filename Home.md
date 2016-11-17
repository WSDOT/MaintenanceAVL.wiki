# Welcome to the Maintenance AVL wiki!<br>
This wiki is meant for tech support and dev team only.

## Location Technologies Points of Contact (LTI)
* Eric Cowger (Purchasing/Major concerns/MDC)  816-741-3169 x100 - ecowger@loctech.com
* Chris Cowger (Database) 816-741-3169 - ccowger@loctech.com
* Mike Cowger (Purchasing) 816-741-3169 - mcowger@loctech.com
* <b>Glenn Courtney (General tech support/electronics/MDC/LT6) 816-741-3169 x111 - gcourtney@loctech.com
* Jenny Kimbrell (Database/Reports) 816-741-3169 x116 - jkimbrell@loctech.com
* Tess Bell (Finance Dept) 816-741-3169 x100 - tbell@loctech.com
* Fern Tsukada (Database/web services) 816-741-3169 - ftsukada@loctech.com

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
* LocTech Location Processor runs shortly after

##LT6 Modem
* Sprint cellular M2M data plan ~5mb per month per truck / Web and Data fees = $12.30 per month per truck
* 

## Basic Troubleshooting
### Truck Labels
Truck Labels under "Modems" need to exactly match "Vendor ID" in AVL internal site
### Antenna Fault
Under current antenna faults occur in two situations.

One is when the GPS antenna is disconnected and there is no current flowing into the low noise amplifier of the GPS antenna.

The second is when the unit is turned on inside of a building or other structure that blocks the GPS signal. This condition must exist for greater than 4 minutes for an error to occur.

We see this commonly when a truck is being worked on in the maintenance area where they key is turned on for extended periods of time.
If you plot the path of the vehicle around this time it becomes clear that it drives into the shed, then send the fault and the comes out of the shed at a later time.
So this is a soft fault, not a hard fault.
So customers usually don't trigger any action directly upon this fault, but instead look at the circumstances and 95% of the time recognize it is a result of the environment and not a real equipment issue.

Monitored Conditions:
IRL Trucks

Type	        Title	        Indicator	Enabled
Single Event	Start/Stop	MSG72 (Stop and Start Message)	1
Single Event	Modem Login	MSG69 Modem Login	1
Single Event	Fault	MSG5A Fault	1
Single Event	Inactivity	No Activity Alert/Clear No Activity Alert	1
Single Event	Engine	Engine On/Off	1
Single Event	Geofence	GeoFence, Map-based	1
Single Event	LT Firmware Version	Type51, 5B, 6B, 6C Type Status Message	1
Single Event	LT Serial Number	Type51, 5B, 6B, 6C Type Status Message	1
Single Event	Operator	Type51, 5B, 6B, 6C Type Status Message	1
Boolean	Digital Input 7	Digital	0
Value	Air Temp	MSG76 Air Temp	1
Value	Road Temp	MSG76 Road Temp	1