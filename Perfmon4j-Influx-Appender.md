# InfluxAppender


**Version Introduced:** 1.3.5-SNAPSHOT  
**Class Name:** org.perfmon4j.influxdb.InfluxAppender

The InfluxAppender will write data from Perfmon4j Monitors and SnapShotMonitors to an InfluxDb instance.  For information on InfluxDb click [here](https://www.influxdata.com/time-series-platform/influxdb/)

Example configuration:
```XML
 <appender name='influxdb' className='org.perfmon4j.influxdb.InfluxAppender' interval='5 seconds'>
   <attribute name='baseURL'>http://myinfluxdb.my.org:8086</attribute>
   <attribute name='database'>perfmon4j</attribute>
</appender>
```
## Common Attributes
| Attribute  | Description | Required | Notes
| --- | --- | --- | --- |
| baseURL  | The url of the InfluxDb server including protocol. domain and port | Yes | Example: http://172.28.2.112:8086 |
| groups* | Stored as a key attribute pair with associated with each data element | No | The group specified will be recorded as a key value pair along with each measurement (i.e "group=my group name") |
| database | The Influx database name | Yes | |
| retentionPolicy| The Influx data retention policy | No | |
| connectTimeoutMillis | The connection timeout used on the post request | No| Default value: 2500 |
| userName | The InfluxDb user account  | _**Yes_ |  |
| password | The InfluxDb user account password  | _**Yes_ |  |
| subCategorySplitter | Define a regular expression to break output into category/sub-category.  See: [Sub-Category-Splitter](https://github.com/FollettSchoolSolutions/perfmon4j/wiki/Sub-Category-Splitter)  | _No_ |  |

\* Influx Appender only supports a single group value. If multiple groups are specified (comma separated) only the first group is used.

\** Only required if your InfluxDb is account/password protected_
	
