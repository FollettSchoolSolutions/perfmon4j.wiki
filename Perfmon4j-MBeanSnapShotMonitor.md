# MBeanSnapShotMonitor

**Version Introduced:** 2.1.1  
**Class Name:** org.perfmon4j.util.ActiveThreadMonitor

The MBeanSnapShotMonitor can be used to monitor attributes on any JMX Registered object.  These monitors can be configured at runtime and do not require any code.

## Examples of monitors

### Configure monitoring on a single JMX Object

Given the following JMXObject:
|JMX Object Name: | java.lang:type=ClassLoading |
|Attribute|Type|
|---------|---------|
|LoadedClassCount|int|
|TotalLoadedClassCount|long|
|UnloadedClassCount|long|





