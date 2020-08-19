# Azure LogAnalyticsAppender


**Version Introduced:** 1.5.1-SNAPSHOT  
**Class Name:** org.perfmon4j.azure.LogAnalyticsAppender

The LogAnalyticsAppender will write data from Perfmon4j Monitors and SnapShotMonitors to a Log Analytics workspace in Azure Monitor. For information on the Microsoft REST API used by this appender click [here](https://docs.microsoft.com/en-us/azure/azure-monitor/platform/data-collector-api)

Example configuration:
```XML
 <appender name='loganalytics' className='org.perfmon4j.azure.LogAnalyticsAppender' interval='1 minute'>
   <attribute name='customerID'>1c4c1516-d3c2-4889-bg16-6eedd52e6702</attribute>
   <attribute name='sharedKey'>LKgjl2YjpzKsX8H+vlVB2jPKOoRN6lvCol6TNxcu5dH9OUQgNbQxGORbvtV53PplS9eue0NcRxSGybT8+In+Yw==</attribute>
</appender>
```
## Common Attributes
| Attribute  | Description | Required | Notes
| --- | --- | --- | --- |
| customerID  | The url of the InfluxDb server including protocol. domain and port | Yes | Example: http://172.28.2.112:8086 |
| groups* | Stored as a key attribute pair with associated with each data element | No | The group specified will be recorded as a key value pair along with each measurement (i.e "group=my group name") |
| database | The Influx database name | Yes | |
| retentionPolicy| The Influx data retention policy | No | |
| connectTimeoutMillis | The connection timeout used on the post request | No| Default value: 2500 |
| userName | The InfluxDb user account  | _**Yes_ |  |
| password | The InfluxDb user account password  | _**Yes_ |  |

\* Influx Appender only supports a single group value. If multiple groups are specified (comma separated) only the first group is used.

\** Only required if your InfluxDb is account/password protected_
	
