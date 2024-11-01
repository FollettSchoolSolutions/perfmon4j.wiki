# MBeanSnapShotMonitor

**Version Introduced:** 2.1.1  
**Class Name:** org.perfmon4j.util.ActiveThreadMonitor

The MBeanSnapShotMonitor can be used to monitor attributes on any JMX registered object.  These monitors can be configured at runtime and do not require any code.

## Examples of monitors

### Configure monitoring on a single JMX Object

The following example demonstrates how to monitor the ClassLoadingMBean provided by the JVM. Details regarding the MBean interface for this object can be found [here.](https://docs.oracle.com/javase/8/docs/api/java/lang/management/ClassLoadingMXBean.htmlhttps://docs.oracle.com/javase/8/docs/api/java/lang/management/ClassLoadingMXBean.html)

The JMX Object name of this mBean is: `java.lang:type=ClassLoading`


|Attribute|Type|Description|
|---------|---------|------|
|LoadedClassCount|int|Number of active classes currently loaded within the JVM|
|TotalLoadedClassCount|long|Total number of classes loaded since the JVM was started|
|UnloadedClassCount|long|Total number of classes unloaded since the JVM was started|

To monitor this object add the following to your perfmonconfig.xml:
```
<mBeanSnapshotMonitor name='JVMThreading'
  jmxName='java.lang:type=ClassLoading'
  counters='TotalLoadedClassCount,UnloadedClassCount'
  gauges='LoadedClassCount'>
  <!-- Add one or more appenders for output of the measurements -->
</mBeanSnapShotMonitor> 
```




