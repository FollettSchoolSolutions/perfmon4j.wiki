**Version Introduced:** 1.6.0-RC-2  
**Class Name:** org.perfmon4j.SubCategorySplitter

The SubCategorySplitter provides an option to group several interval categories into a single category by defining a SubCategory. This feature is currently supported in the org.perfmon4j.influxdb.InfluxAppender and org.perfmon4j.azure.LogAnalyticsAppender.

To configure you must add a regular expression that is used to: 1) Match Interval or Snapshot categories that should be modified; and 2) Define the subcategory.


## Configure subCategorySplitter in an InfluxAppender
Below is an partial example configuration file that shows how to apply the sub category splitter.
```XML
<Perfmon4JConfig enabled='true'>
   <appender name='influxdb' className='org.perfmon4j.influxdb.InfluxAppender' interval='5 seconds'>
      <attribute name='baseURL'>http://myinfluxdb.my.org:8086</attribute>
      <attribute name='database'>perfmon4j</attribute>
      <attribute name='subCategorySplitter'>DistrictResource\.(.*)</attribute>
   </appender>

   <monitor name='DistrictResource'>
     <attribute name='influxdb' pattern='/*'>
   </monitor>
</Perfmon4JConfig>
```

## Notes
1. If the pattern used includes multiple group definitions the last definition will be used to define the sub category.
2. Perfmon4j automatically prepends "Interval." or "Snapshot." to each category.  This does not need to be included in the regular expression.
3) If the regular expression can not successfully be parsed a warning will be written to the log and the regex will be ignored.