# ExceptionTracker


**Version Introduced:** 1.6.0-SNAPSHOT  
**Class Name:** org.perfmon4j.influxdb.InfluxAppender

The ExceptionTracker provides monitoring of any Exception classes (actually any Class derived from java.lang.Throwable).  To implement this you must do the following steps:
1. Launch your java program with the perfmon4j agent.
2. Configure the agent to load a perfmonconfig.xml configuration file.
3. Include an ExceptionTracker configuration in the <boot> element of the XML file.

The InfluxAppender will write data from Perfmon4j Monitors and SnapShotMonitors to an InfluxDb instance.  For information on InfluxDb click [here](https://www.influxdata.com/time-series-platform/influxdb/)

Example configuration:
```XML
 <appender name='influxdb' className='org.perfmon4j.influxdb.InfluxAppender' interval='5 seconds'>
   <attribute name='baseURL'>http://myinfluxdb.my.org:8086</attribute>
   <attribute name='database'>perfmon4j</attribute>
</appender>
```