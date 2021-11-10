# ExceptionTracker


**Version Introduced:** 1.6.0-SNAPSHOT  
**Class Name:** org.perfmon4j.ExceptionTracker

The ExceptionTracker provides monitoring of any Exception classes (actually any Class derived from java.lang.Throwable).  To implement this you must do the following steps:
1. Launch your java program with the perfmon4j agent.
2. Configure the agent to load a perfmonconfig.xml configuration file.
3. Include an ExceptionTracker configuration in the <boot> element of the XML file.
4. Configure a SnapShot monitor to output the Exception Tracker data using your choice of Perfmon4j appender(s).

## Configure the ExceptionTracker in perfmonconfig.xml
Below is an example configuration file that will output exception counts to a TextAppender
```XML
<Perfmon4JConfig enabled='true'>
	<boot>
		<exceptionTracker>
			<exception displayName='NullPointerEx' className='java.lang.NullPointerException'/>
		</exceptionTracker>
	</boot>
	<appender name='text-appender' className='org.perfmon4j.TextAppender' interval='100 millis'/>
	<snapShotMonitor name='ExceptionTracker' className='org.perfmon4j.ExceptionTracker' usePriorityTimer='true'>
		<appender name='text-appender'/>
	</snapShotMonitor>
</Perfmon4JConfig>
```