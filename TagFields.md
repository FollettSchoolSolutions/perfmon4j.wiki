# Tag Fields
### Available in Perfmon4j v2.0.0 and greater.

When storing and querying time series data, some repositories differentiate between fields and tags.  InfluxDB is an example of a provider that does this. You can read a little about how InfluxDB receives these attributes in the definition of their [Line Protocol](https://docs.influxdata.com/influxdb/v1.3/write_protocols/line_protocol_tutorial/).

Data elements are roughly divided into two categories: Tags and Fields.
Tags are used to group and select measurements that will be included in output, while tags are the measurements themselves.

Typically when perfmon4j sends data to InfluxDB the category, subCategory, system name, and group are considered tags, and all of the other elements are considered Fields.

To indicate a specific field should be treated as a Tag, rather than a field, you can use the TagFields attribute on the 




